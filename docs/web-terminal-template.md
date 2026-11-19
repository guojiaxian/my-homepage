# Web 终端开发参照模板

> 用途：在自建 Web 管理后台中快速落地一个可用的 Web SSH / Web Shell 终端。
> 来源：`my-homepage` 监控中心的实际实现（xterm.js + ssh2 + ws + nginx），已长期在线使用。
> 读法：第 1～3 章是设计与契约，第 4～5 章是可照抄的实现骨架，第 6～8 章是安全与部署，第 9 章是踩过的坑（最省时间），第 10 章是新项目落地清单。

---

## 0. 一页速览

| 能力 | 本模板给出的做法 |
|---|---|
| 终端渲染 | `@xterm/xterm` + `@xterm/addon-fit`，动态 import 分包 |
| 传输 | WebSocket，二进制帧 = 终端字节流，文本 JSON 帧 = 控制指令 |
| 后端 | Node.js + `ws` + `ssh2`，`wss.handleUpgrade` 手动升级 |
| 远程连接 | ssh2 `shell({ term: 'xterm-256color', cols, rows })` pty |
| 鉴权 | 登录会话 Cookie（HttpOnly + SameSite=Strict），WS 升级时校验 |
| 多会话 | 最多 6 窗格，同主机可多开，3 列排布、第 4 格起换行 |
| 会话保活 | 抽屉隐藏不销毁；点遮罩退出保留 shell；只有显式「关闭并清空」才断开 |
| 多端输入 | 一个窗格键入，同步广播到其余窗格（可选开关） |
| 批量终端 | 一条命令栏广播到最多 6 台；点窗格进入单机输入 |
| 安全 | 网关仅监听 127.0.0.1；Origin 同源校验；凭据加密/密钥只存路径；审计；空闲/时长/并发上限 |
| 部署 | systemd 常驻 + nginx 反代 WS（Upgrade 头 + 长 read_timeout） |

**最小可用路径**（只做单窗格）：第 3 章协议 → 4.2～4.5 → 5.1～5.3 → 7.2 nginx。其余章节是生产加固与多窗格体验。

---

## 1. 技术选型与能力边界

| 方案 | 集成度 | 鉴权/审计 | 可改造性 | 结论 |
|---|---|---|---|---|
| **xterm.js + ssh2 自建网关** | 组件级，嵌进自己的页面 | 全自有，可与站点同一套会话 | 高 | **推荐** |
| ttyd | iframe 嵌 `ttyd ssh ...` | 自带 Basic Auth，与站点割裂 | 低（C 单二进制） | 只适合临时演示 |
| Wetty | iframe / 独立端口 | 自带 auth，割裂 | 中低 | 维护节奏慢 |
| GateOne | iframe | 自有 | 高但栈陈旧 | 已停维护，不用 |

选型要点：

- 需要「和站点共用登录态、能审计、能限并发/超时」时，必须有一个**中间层**，ttyd/Wetty 的 pty 直通架构在这几项上是空白。
- 前端只要 xterm.js 是事实标准（VS Code 同源），渲染质量与兼容性不需要自己造。
- 后端用 ssh2 而不是 `node-pty` + 本机 shell：前者天然支持远程主机、密钥/密码、指纹校验；本机终端也可以走 `ssh root@127.0.0.1`，一套代码覆盖本机与远程。

**诚实边界**：全交互 PTY 做不了可靠命令白名单（`vim:!`、反引号、粘贴脚本都能绕过）。真正的约束应放在目标机侧（专用账号 + sudo 白名单 / rbash / 网络限制）。不要在宣传上声称「命令白名单」。

---

## 2. 架构与数据流

```
浏览器（xterm.js）
   │  ws(s)://<host>/api/terminal?host=<id>&cols=<n>&rows=<n>
   ▼
nginx（TLS 终止 / 反向代理）
   │  Upgrade: websocket
   ▼
终端网关（Node，127.0.0.1:8301）
   │  会话校验 → 取凭据 → ssh2 connect
   ▼
目标机 sshd（pty shell）
```

一次会话的时序：

```
前端 new WebSocket(...)
  → nginx 透传 Upgrade
  → 网关校验 Cookie + Origin（失败直接 401，不升级）
  → 校验 host 是否存在、并发是否超限
  → 建立 SSH 连接（密钥/密码 + 主机指纹校验）
  → conn.shell({ term:'xterm-256color', cols, rows })
  → 双向桥接：WS 二进制 ↔ shell 字节流
  → 审计 session_open / 命令 / session_close
  → 关闭原因：客户端关闭 / SSH 断开 / 空闲超时 / 时长上限 / 并发拒绝
```

关键设计：**一条 WS 同时承载数据与控制**。终端字节流是二进制帧，resize 等控制指令是 JSON 文本帧。不要为控制指令另开 HTTP 接口——时序会乱。

---

## 3. 通信协议（前端与网关的契约）

### 3.1 端点

```
WS /api/terminal?host=<hostId>&cols=<initialCols>&rows=<initialRows>
```

- `host`：后端已登记的主机 id，**不接受**前端直接传 IP/用户名/密码。
- `cols/rows`：首屏尺寸。前端 `fit()` 后拿到的值；服务端用它创建 pty，之后靠 resize 帧校正。

### 3.2 帧类型

| 方向 | 类型 | 内容 | 说明 |
|---|---|---|---|
| 服务端 → 前端 | 二进制 | 终端输出字节 | 直接 `term.write(new Uint8Array(buf))` |
| 前端 → 服务端 | 二进制 | 键盘输入字节 | 直接 `shellStream.write(buf)` |
| 前端 → 服务端 | 文本 JSON | `{"type":"resize","cols":120,"rows":30}` | 只调整 pty 尺寸，**不是输入** |
| 服务端 → 前端 | 文本 JSON | `{"type":"error","message":"..."}` | 连接/SSH 错误，前端展示在状态栏 |

### 3.3 关闭码约定

| code | 含义 | 前端行为 |
|---|---|---|
| 4000 | SSH 通道关闭 | 显示断开，提供「重连」 |
| 4001 | 空闲超时 | 显示断开 |
| 4002 | 会话达到时长上限 | 显示断开 |
| 4004 | 主机不存在 | 显示错误 |
| 4029 | 该主机并发会话已达上限 | **自动延时重试**（不销毁窗格） |
| 4500 | SSH 连接/鉴权失败 | 显示错误 |
| 1006 | 代理/网络异常断开 | 显示断开 |

### 3.4 控制帧识别的注意点

服务端判断「是否控制帧」的简单做法是看首字节是否为 `{`，再 `JSON.parse`，失败则当普通输入。这能工作，但有边界：用户粘贴的内容如果恰好是合法 JSON，会被误判为控制帧。

新项目建议直接升级协议：控制帧加固定前缀（如 `\x00{...}`）或使用 WebSocket 子协议分离，彻底消除歧义。

---

## 4. 后端实现（Node.js + ws + ssh2）

### 4.1 依赖

```bash
npm i ws ssh2
```

零框架即可：`http` + `ws` + `ssh2` 全部是 Node 生态成熟库。

### 4.2 升级鉴权：先校验，再升级

```js
import { WebSocketServer } from 'ws';

const wss = new WebSocketServer({ noServer: true });

function originOk(req) {
  const origin = req.headers.origin;
  if (!origin) return true; // 非浏览器客户端也要有会话 Cookie
  try { return new URL(origin).host === req.headers.host; } catch { return false; }
}

server.on('upgrade', (req, socket, head) => {
  const pathname = new URL(req.url, 'http://x').pathname;
  if (pathname !== '/api/terminal') return socket.destroy();

  const session = getSession(req); // 解析 HttpOnly Cookie
  if (!session || !originOk(req)) {
    socket.write('HTTP/1.1 401 Unauthorized\r\nConnection: close\r\n\r\n');
    return socket.destroy();
  }
  wss.handleUpgrade(req, socket, head, (ws) => setupTerminal(ws, req));
});
```

要点：

- 用 `noServer: true` + 手动 `handleUpgrade`，才能在升级前做鉴权。
- 401 必须写完整 HTTP 响应再 `destroy()`，否则浏览器只能看到 1006。
- `Origin` 同源校验防跨站 WS 劫持；会话 Cookie 用 `SameSite=Strict` 再加一层。

### 4.3 会话建立骨架

```js
function setupTerminal(ws, req) {
  const q = new URL(req.url, 'http://x').searchParams;
  const hostId = q.get('host') || '';
  const host = config.hosts.find((h) => h.id === hostId);
  if (!host) return ws.close(4004, '主机不存在');

  // 并发上限（注意这是近似值，见踩坑 9）
  if ((sessionCount.get(hostId) || 0) >= cfg.maxSessionsPerHost) {
    audit('terminal_denied', { host: hostId, reason: 'concurrency' });
    return ws.close(4029, '该主机并发会话已达上限');
  }

  const sessId = crypto.randomBytes(8).toString('hex');
  const openedAt = Date.now();
  let shellStream = null;
  const pendingInput = [];     // shell 就绪前的键盘输入
  let pendingResize = null;    // shell 就绪前只保留最新尺寸
  let closed = false;

  const conn = new SSHClient();
  conn.on('error', (e) => {
    if (closed) return;
    safeSend(ws, JSON.stringify({ type: 'error', message: e.message }));
    ws.close(4500, 'SSH 错误');
  });

  conn.on('ready', () => {
    conn.shell({
      term: 'xterm-256color',
      cols: +q.get('cols') || 120,
      rows: +q.get('rows') || 30,
    }, (err, stream) => {
      if (err) { ws.close(4500, '无法打开 shell'); return cleanup('shell_fail'); }
      shellStream = stream;
      sessionCount.set(hostId, (sessionCount.get(hostId) || 0) + 1);

      // 先应用尺寸，再回放输入（顺序不能反）
      if (pendingResize) {
        stream.setWindow(pendingResize.rows, pendingResize.cols, 0, 0);
        pendingResize = null;
      }
      while (pendingInput.length) stream.write(pendingInput.shift());

      stream.on('data', (d) => { if (ws.readyState === 1) ws.send(d); });
      stream.on('close', () => { ws.close(4000, 'ssh_channel_closed'); cleanup('ssh_close'); });
      audit('session_open', { sessId, host: hostId, user: creds.username });
    });
  });

  ws.on('message', (data) => {
    ws.idleTs = Date.now();
    const buf = Buffer.from(data);

    // shell 未就绪：先分拣控制帧，再缓冲输入
    if (!shellStream) {
      if (buf[0] === 0x7b) {
        try {
          const m = JSON.parse(buf.toString('utf8'));
          if (m && m.type === 'resize') {
            pendingResize = { rows: +m.rows || 30, cols: +m.cols || 120 };
            return;
          }
        } catch { /* 普通输入以 { 开头 */ }
      }
      if (pendingInput.length < 64 && pendingBytes < 8192) pendingInput.push(buf);
      return;
    }

    // 已就绪：控制帧 → setWindow；其余 → 写 shell
    if (buf[0] === 0x7b) {
      try {
        const m = JSON.parse(buf.toString('utf8'));
        if (m.type === 'resize') {
          shellStream.setWindow(+m.rows || 30, +m.cols || 120, 0, 0);
          return;
        }
      } catch { /* 普通输入 */ }
    }
    shellStream.write(buf);
  });

  ws.on('close', () => cleanup('client_close'));
  ws.on('error', () => cleanup('ws_error'));

  connectSSH(getConnCreds(host)).catch((e) => {
    safeSend(ws, JSON.stringify({ type: 'error', message: e.message }));
    ws.close(4500, 'SSH 连接失败');
    cleanup('ssh_connect_fail');
  });
}
```

### 4.4 凭据与主机指纹

```js
const opt = {
  host, port, username,
  readyTimeout: 15_000,
  keepaliveInterval: 15_000,
  privateKey: fs.readFileSync(keyPath), // 或 password
  hostVerifier: (key) => {
    const fp = crypto.createHash('sha256').update(key).digest('base64');
    const rec = credentials[hostId] || (credentials[hostId] = {});
    if (!rec.hostFp) { rec.hostFp = fp; saveCredentials(); return true; } // TOFU
    if (rec.hostFp !== fp) throw new Error('主机指纹变化，已拒绝连接');
    return true;
  },
};
```

原则：

- 前端永远不接触凭据；主机 id 在服务端映射到密钥路径或加密密码。
- 私钥只存路径（0600），不复制内容进配置库。
- 密码类凭据用 AES-256-GCM 加密落盘，主密钥单独文件（0600），不写日志。
- 首次连接记录指纹（TOFU），变化即拒绝并提示人工确认。

### 4.5 超时、心跳、清理

```js
// 空闲：只由真实用户输入/输出刷新
const idleTimer = setInterval(() => {
  if (Date.now() - ws.idleTs > idleTimeoutMin * 60_000) ws.close(4001, '空闲超时');
}, 30_000);

// 硬顶
const maxTimer = setTimeout(() => ws.close(4002, '会话时长达到上限'), maxSessionMin * 60_000);

// WS 心跳：必须用协议层 ping，不能用 JSON 消息
const pingTimer = setInterval(() => {
  if (ws.readyState === 1) ws.ping();
}, 300_000);

function cleanup(reason) {
  if (closed) return;
  closed = true;
  clearInterval(idleTimer); clearTimeout(maxTimer); clearInterval(pingTimer);
  try { conn.end(); } catch {}
  audit('session_close', { sessId, durationSec: Math.round((Date.now() - openedAt) / 1000), reason });
}
```

**三层超时必须对齐**（最容易踩的坑）：

| 层 | 典型值 | 谁先断 |
|---|---|---|
| 浏览器/网络 | 无主动超时 | — |
| nginx `proxy_read_timeout` | 3600s（默认 60s） | **没有心跳时最先断** |
| 网关空闲阈值 | 480min（8h） | 其次 |
| 网关硬顶 | 720min（12h） | 最后 |

网关必须定期发 WS ping，让隧道持续有帧流动；否则空闲约 1 小时就会被 nginx 掐断，8h 配置形同虚设。pong 是协议层自动应答，不会触发 `message`，也不会刷新空闲时间——这是正确行为。

### 4.6 审计（可选但强烈建议）

```js
audit.jsonl 事件：
  session_open    {sid, host, user, ip, ts}
  session_close   {sid, host, user, ip, durationSec, reason, commands?}
  terminal_denied {host, reason: auth|origin|concurrency}
  host_key_accept {host, fp}
```

命令捕获的正确姿势：

- 只记录客户端 → 服务端的字节流，按 `\r` / `\n` 切行；
- 去掉 ANSI 转义与非打印字符，保留可读命令行，单条截断 200 字符；
- **不要记录全键盘流**（否则会记录 sudo 密码、私钥口令等敏感输入）；
- 明确它是 best-effort「执行过什么」的近似，不是完整录屏。

---

## 5. 前端实现（xterm.js）

### 5.1 初始化

```js
const [{ Terminal }, { FitAddon }] = await Promise.all([
  import('@xterm/xterm'),
  import('@xterm/addon-fit'),
]);
await import('@xterm/xterm/css/xterm.css');

const term = new Terminal({
  fontFamily: "'Cascadia Code', Menlo, Consolas, monospace",
  fontSize: 13,
  cursorBlink: !matchMedia('(prefers-reduced-motion: reduce)').matches,
  scrollback: 3000,
  theme: {
    background: '#0d1117',
    foreground: '#e6edf3',
    cursor: '#4d9fff',
    selectionBackground: '#264f78',
  },
});
const fit = new FitAddon();
term.loadAddon(fit);
term.open(container);
fit.fit();
```

动态 import 的价值：xterm 约 70KB gz，独立 chunk，不拖慢首屏。多窗格/批量终端共享同一份库，不要每个组件打包一次。

### 5.2 连接

```js
const proto = location.protocol === 'https:' ? 'wss' : 'ws';
const ws = new WebSocket(
  `${proto}://${location.host}/api/terminal?host=${encodeURIComponent(hostId)}&cols=${term.cols}&rows=${term.rows}`,
);
ws.binaryType = 'arraybuffer';

ws.onmessage = (ev) => {
  if (ev.data instanceof ArrayBuffer) {
    term.write(new Uint8Array(ev.data));
    return;
  }
  try {
    const msg = JSON.parse(ev.data);
    if (msg.type === 'error') showStatus('错误：' + msg.message);
  } catch { /* 非控制帧 */ }
};

term.onData((d) => { if (ws.readyState === 1) ws.send(d); });
term.onResize(({ cols, rows }) => {
  if (ws.readyState === 1) ws.send(JSON.stringify({ type: 'resize', cols, rows }));
});
```

要点：

- `binaryType = 'arraybuffer'`，否则浏览器给 Blob，`term.write` 需要额外异步转换。
- 不要在 `onData` 里做本地回显；xterm 显示的是服务端回显。
- `term.onResize` 要绑定 fit 结果；不绑定会出现「画面宽度变了但 pty 还是旧列数」，长命令行折行错乱。

### 5.3 尺寸自适应（最容易写错）

```js
let ro = null, raf = 0;
const observer = new ResizeObserver(() => {
  if (raf) return;
  raf = requestAnimationFrame(() => { raf = 0; if (visible) refit(); });
});
observer.observe(container);

function refit() {
  try { fit.fit(); } catch { /* 容器不可见时可能为 0 */ }
}
```

规则：

1. **容器必须可见时才能 fit**。`display:none` / 抽屉未打开时尺寸为 0，fit 会把终端压成 0 列；打开时先 `nextTick` + `requestAnimationFrame`，必要时再补一次 80ms 延迟的 fit。
2. 抽屉从隐藏到显示只做 refit + focus，**不重连**。
3. ResizeObserver + rAF 节流，避免抽屉宽度过渡动画期间 fit 风暴。
4. 全屏切换后同样要 refit 全部窗格（一次立即 + 一次 80ms 后）。

### 5.4 多窗格布局

本项目的定稿规则（来自用户明确要求）：

| 窗格数 | 抽屉宽度 | 网格 |
|---|---|---|
| 1 | 约 1/3 视口（clamp 420–720px） | 1 列 |
| 2 | 约 2/3 视口 | 2 列 |
| ≥3 | 近全宽（左侧留 56px 退出空白） | 3 列 |
| 4–6 | 同上 | 2 行 × 3 列 |

落位顺序：1/2/3 在第一行从左到右；4/5/6 在第二行**从右到左**（4 号在第 3 列下方）。同一主机可多开，窗格标题带 `#2` 序号。

```js
const rows = Math.max(1, Math.ceil(panes.length / 3));
const cols = panes.length === 2 ? 2 : Math.min(3, Math.max(1, panes.length));
const gridStyle = {
  gridTemplateColumns: `repeat(${cols}, minmax(0, 1fr))`,
  gridTemplateRows: `repeat(${rows}, minmax(0, 1fr))`,
};
function panePos(i) {
  if (i < 3) return { gridRow: '1', gridColumn: String(i + 1) };
  return { gridRow: '2', gridColumn: String(3 - (i - 3)) };
}
```

上限 6 个窗格。超过时不要静默失败，弹居中提示「最多同时打开 6 个终端窗格」。

**FLIP 动画**（增删窗格时平滑过渡）：变更前记录每个窗格 `getBoundingClientRect()` → 更新 DOM → 立即给旧位置 transform → 下一帧清空 transform 并加 300ms 过渡。新窗格按落位方向从右/下方滑入。

### 5.5 会话生命周期（用户最在意的点）

| 操作 | 行为 |
|---|---|
| 点遮罩 / 点「收起」 | 抽屉 `v-show=false`，**组件不销毁、WS 不断、shell 现场保留** |
| 重新打开 | 只 refit + focus，**不重连、不丢历史输出** |
| 点主机卡「终端」且已有该主机窗格 | 聚焦已有窗格，不新建 |
| 抽屉顶部主机名 chip | 总是新增窗格（同主机可多开） |
| 窗格「✕」 | 只结束该窗格（关闭 WS） |
| 抽屉「✕ 关闭」 | 二次确认后清空全部窗格并隐藏 |
| 「弹出」 | 释放当前窗格，`window.open('/monitor/terminal.html?host=...')` 新窗口独立会话 |

实现要点：把「隐藏」和「销毁」分开。Vue 用 `v-show`（不是 `v-if`）承载抽屉；窗格用 `v-for` 常驻，只有显式清空才改数组。React 同理：CSS 隐藏而不是卸载。

### 5.6 交互细节（不做会被用户投诉）

- **ESC 必须原样发给终端**。不要监听全局 `Escape` 关抽屉/弹窗——vim、less、mc 等依赖 ESC，拦截后用户无法退出编辑模式。抽屉退出只走遮罩点击；全屏退出只走「还原窗口」按钮；确认框也不能用 ESC 关。
- **滚轮滚动链**：终端滚到历史边界后，浏览器会把滚动传给背后页面。修复双保险：
  1. 覆盖层（抽屉、遮罩、批量层、独立页）挂**非被动** `wheel` 监听 `preventDefault()`；冒泡阶段晚于 xterm 内部监听，xterm 自身回滚不受影响；
  2. 每个 `.xterm-viewport` 加 `overscroll-behavior: contain`。
- **可见滚动条**：xterm 默认 overlay 滚动条宽度为 0、不可拖。需要自定义 `.xterm-viewport` 的 `scrollbar-width: thin` 与 `::-webkit-scrollbar` 宽度（约 9px），并设置 `scrollbar-gutter: stable` 避免内容左右跳。
- **底部安全边距**：终端容器底部留 16px padding，否则最后一行命令会被浏览器/窗口底边遮住。
- **PageUp/PageDown**：普通缓冲区下用于翻终端历史（`term.scrollPages(±1)`），返回 `false` 阻止发给 shell；备用屏（vim/less）交回应用处理。

### 5.7 多端输入与批量终端

- 多端输入：窗格 `onData` 时除发送本窗格外，若开关开启则 `emit` 给父级，父级遍历其他窗格 `send(d)`。只广播键盘输入，不广播 resize。
- 批量终端：一条命令栏，回车把 `text + '\r'` 发给所有就绪窗格；点击某个窗格进入单机模式（密码提示、交互式程序只在那一台执行），命令栏只发给该窗格；「返回广播」恢复。
- 批量层与多窗格抽屉共用同一套 WS 协议与连接代码，不要复制出第三份实现。

### 5.8 断线与重连

- 普通断开：状态变红，提供「重连」按钮，不自动重连（避免反复打目标机）。
- 并发受限（4029）：**自动延时重试**，例如 20 秒一次、最多 30 次；期间窗格与历史输出保留，状态栏显示第几次重试。这是多窗格场景下最常见的情况，用户不希望窗格消失。
- 重连前递增一个 `generation` 计数器，异步拿到库/创建 socket 后校验是否已被更新的一次连接取代，避免快速点击产生多条连接。

---

## 6. 安全设计

| 项 | 做法 |
|---|---|
| 登录 | 独立密码，`scrypt` 哈希（随机盐）落 0600 文件；首次启动生成随机初始密码 |
| 会话 | 32B 随机 token，HttpOnly + SameSite=Strict + Path=/；服务端可持久化，重启不掉线 |
| WS 鉴权 | 升级时校验会话 Cookie；失败返回 401，不升级 |
| CSRF | 写接口要求 `X-Requested-With` 头 + JSON Content-Type；WS 另加 Origin 同源校验 |
| 登录限速 | 5 次/分钟/IP → 429 |
| 网络边界 | 网关只绑 `127.0.0.1`，对外一律经 nginx |
| 传输 | 内网 HTTP 可接受；公网必须 HTTPS/WSS，Cookie 加 `Secure`。注意：SSH 只加密网关↔目标机段，浏览器↔nginx 段是明文 WS |
| 凭据 | 私钥只存路径 0600；密码 AES-256-GCM 加密；主密钥单独文件；日志不落明文 |
| 主机指纹 | 首次记录（TOFU），变更拒绝，需人工确认后重置 |
| 审计 | 会话开/关、命令近似、登录失败、配置变更；不记录全键盘流 |
| 命令白名单 | 全交互 PTY 不可靠；约束放目标机侧（专用账号 / sudo 白名单 / rbash） |

---

## 7. 部署

### 7.1 systemd（网关常驻）

```ini
[Unit]
Description=web terminal gateway
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/your-app
ExecStart=/usr/bin/node /opt/your-app/server/terminal-gateway.mjs
Restart=always
RestartSec=3
User=root

[Install]
WantedBy=multi-user.target
```

网关监听 `127.0.0.1:8301`。改代码后 `systemctl restart`；WS 会话会断开，前端显示重连即可。

### 7.2 nginx（两处 server 块都要加）

```nginx
location /api/terminal {
    proxy_pass http://127.0.0.1:8301;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

- `proxy_read_timeout` 默认 60s，不改会在 1 分钟无输出时断连（比如 `tail -f` 静止、长编译无输出）。
- 即使改成 3600s，空闲终端仍会被「1 小时无帧」掐断，所以网关必须发 WS ping。
- 若站点有多个 server 块（80/443、内网/公网），**每一处都要加**，否则某个入口的终端永远连不上。
- 放在 `location /` 的 SPA 回退之前匹配；路径不要被前端路由吞掉。

### 7.3 发布顺序

1. 先部署后端网关，确认 `curl http://127.0.0.1:8301/healthz` 或直接 `nc -z` 通过。
2. 再改 nginx，`nginx -t` 后 reload。
3. 最后构建前端；动态 import 的 xterm chunk 需要真实静态服务可访问。
4. 验证：登录 → 打开终端 → `echo ok` → 断开重连。

---

## 8. 测试与验收

### 8.1 最小自检

```bash
# 1) 未登录升级必须 401（用 Node，curl 不能方便地测 WS）
node -e "
const ws=new WebSocket('ws://127.0.0.1/api/terminal?host=local');
ws.onerror=()=>{console.log('EXPECTED_401');process.exit(0)};
ws.onopen=()=>{console.log('UNEXPECTED_OPEN');process.exit(1)};
"

# 2) 登录后端到端：执行 echo 并校验输出（脚本内注入会话 Cookie）
node .verify/term-test.mjs
```

### 8.2 验收矩阵

| 场景 | 期望 |
|---|---|
| 单窗格打开 | 连接成功，`echo ok` 回显 |
| 抽屉点遮罩退出再打开 | 输出历史仍在；服务端审计没有新的 `session_open` |
| 2/3/4 窗格 | 布局符合 3 列规则；第 4 格在第三列下方 |
| 多端输入 | 一个窗格键入，其他窗格同步执行 |
| 全屏 / 还原 | 铺满视口，全部窗格重排且 pty 列数同步 |
| `vim` 按 ESC | 正常退出插入模式，抽屉不关闭 |
| 终端内滚轮 | 终端回滚正常，背后页面 `scrollY` 不变 |
| 空闲超过 nginx 读超时 | 会话仍存活（有心跳） |
| 并发超过上限 | 新窗格收到 4029，20 秒后自动重试 |
| 关闭并清空 | 全部 WS 关闭，重开为全新 1 窗格 |
| 远程慢主机打开 | 不出现 `{"type":"resize"...}` 被当命令执行 |

### 8.3 建议自动化断言

- 页面无 `pageerror`；
- `.xterm-rows` 内出现测试命令输出；
- 窗格数量与网格列数符合预期；
- 关闭抽屉再打开后，历史文本长度不减少；
- 滚轮操作后 `window.scrollY === 0`；
- 远程窗格打开 3 秒内，终端内容不包含 `resize` 字样。

---

## 9. 踩坑清单（按出现频率排序）

| # | 症状 | 根因 | 修复 |
|---|---|---|---|
| 1 | 远程主机终端一打开就刷屏 `{"type":"resize",...}`、bash 报 command not found | shell 未就绪时的输入缓冲把 resize JSON 也当键盘输入回放了 | 缓冲前先分拣控制帧：resize 只记最新尺寸，就绪后先 `setWindow` 再回放输入 |
| 2 | 空闲终端约 1 小时被断开，8h 配置无效 | nginx `proxy_read_timeout` 按上游无字节掐断；网关无心跳 | 网关每 300s 发 WS `ping`；不要用 JSON 心跳消息（会刷新活动时间） |
| 3 | vim 里 ESC 关掉了终端抽屉 | 全局 keydown 拦截了 Escape | ESC 只给 xterm；退出走遮罩/按钮 |
| 4 | 终端滚轮带着背后页面一起滚 | 滚动链：xterm 滚到边界后事件冒泡给文档 | 覆盖层非被动 wheel `preventDefault` + `.xterm-viewport { overscroll-behavior: contain }` |
| 5 | 抽屉打开时终端列数很少/内容挤压 | 隐藏容器尺寸为 0 时执行了 fit | 只在可见时 fit；打开后 nextTick + rAF + 80ms 补一次 |
| 6 | 终端右侧没有可拖动的滚动条 | xterm 默认 overlay 滚动条宽度为 0 | 自定义 `.xterm-viewport` 滚动条样式（约 9px） |
| 7 | 最后一行命令被窗口底边遮住 | 容器没有底部安全边距 | 终端容器底部 padding 16px |
| 8 | 粘贴内容以 `{` 开头时被当控制帧 | 用首字节 `{` + JSON.parse 判别 | 新协议加控制帧前缀或子协议；旧实现至少 try/catch 回退 |
| 9 | 并发上限偶发被突破 | 检查与自增之间的 TOCTOU 窗口 | 后果通常轻微（空闲超时可回收）；要求严格时在自增处用锁/原子计数 |
| 10 | 快速点「重连」产生多条 WS | 异步加载 xterm / 创建 socket 期间又发起新连接 | generation 计数器，异步返回后校验是否仍为最新一次 |
| 11 | 审计里出现 sudo 密码 | 记录了全键盘流 | 只按行记录客户端输入，且不记录无回显场景的输入 |
| 12 | 改了 nginx 一个 server 块，另一个入口终端连不上 | 多 server 块只改了一处 | 所有入口同步加 location（80/443、内网/公网） |
| 13 | 远程主机指纹变化后无法连接 | TOFU 校验拒绝 | 人工确认后删除该主机 `hostFp` 重新信任 |
| 14 | 前端用 `Blob` 写终端，输出延迟/乱序 | 未设 `binaryType='arraybuffer'` | 设置 arraybuffer，按二进制写入 |
| 15 | 抽屉隐藏期间定时器/监控轮询仍在跑 | 只做了视觉隐藏 | `visibilitychange` 或 `active` 状态里暂停非必要轮询；终端本身保留 |
| 16 | 多个前端端点各复制一份终端代码，修一个漏三个 | 静态页/SPA/主题页各有一份 | 抽共享模块；至少在改动清单里列出所有副本 |

---

## 10. 新项目落地清单

### 10.1 后端

- [ ] 选定会话方案：复用站点登录 Cookie，或独立密码 + scrypt
- [ ] 主机登记表：`id / name / address / port / username / authType / keyPath|passwordRef`
- [ ] WS 升级：路径校验 → 会话校验 → Origin 校验 → 401 或 `handleUpgrade`
- [ ] ssh2 连接：密钥/密码、`readyTimeout`、`keepaliveInterval`、主机指纹 TOFU
- [ ] `conn.shell({ term:'xterm-256color', cols, rows })`
- [ ] 双向桥接：二进制透传；JSON resize；错误帧
- [ ] shell 就绪前缓冲：控制帧分拣、输入上限 8KB
- [ ] 空闲超时、硬顶、并发上限、WS ping
- [ ] 关闭码约定与前端一致
- [ ] 审计：session_open/close、命令近似、拒绝原因
- [ ] 凭据加密/权限（0600）、日志脱敏

### 10.2 前端

- [ ] 动态 import xterm + fit，独立 chunk
- [ ] `binaryType='arraybuffer'`；二进制写、JSON 控制帧
- [ ] `onData` 发送输入；`onResize` 发送 resize
- [ ] 可见时才 fit；ResizeObserver + rAF 节流；打开/全屏后补 fit
- [ ] 抽屉隐藏不销毁；显式关闭才清空
- [ ] 多窗格布局、上限提示、FLIP 动画
- [ ] ESC 不拦截；退出只走遮罩/按钮
- [ ] 滚轮守卫 + 可见滚动条 + 底部留白
- [ ] 4029 自动重试、普通断开手动重连
- [ ] 多端输入 / 批量命令栏（可选）
- [ ] 独立弹窗页复用同一协议（可选）

### 10.3 部署与验收

- [ ] 网关只绑 127.0.0.1，systemd `Restart=always`
- [ ] nginx 所有 server 块加 Upgrade + `proxy_read_timeout`
- [ ] 公网启用 HTTPS/WSS + Secure Cookie
- [ ] 跑通第 8 章验收矩阵
- [ ] 用真实远程慢主机验证「resize 不泄漏」与「空闲不断线」

---

## 11. 参考实现索引（本项目）

| 文件 | 内容 |
|---|---|
| `scripts/monitor-server.mjs` | 网关：WS 升级鉴权、ssh2 会话、缓冲/重放、超时/心跳、审计 |
| `src/components/MonitorTerm.vue` | 单窗格：xterm 初始化、连接、fit、多端输入上抛、重连 |
| `src/components/MonitorView.vue` | 抽屉：多窗格状态、布局/FLIP、全屏、ESC/滚轮策略、关闭确认 |
| `src/components/MonitorBatchTerm.vue` | 批量终端：6 台并排、广播命令栏、单机模式、全屏 |
| `monitor/terminal.html` + `monitor/assets/terminal.js` | 独立弹窗页：同一 WS 协议的零构建实现 |
| `docs/monitor-terminal-blueprint.md` | 选型对比、总体架构、安全设计 |
| `docs/monitor-ops.md` | 部署、配置、排障手册 |

依赖版本参考：`@xterm/xterm ^5.5`、`@xterm/addon-fit ^0.10`、`ws ^8`、`ssh2 ^1.17`。
