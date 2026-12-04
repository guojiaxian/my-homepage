<script setup>
import { computed, ref, watch, onBeforeUnmount } from 'vue'
import { monApi } from '../lib/monitor-api.js'

/* 单主机编辑弹窗，两处复用：
   · MonitorSettings（草稿模式）：直接改传入的响应式对象，由面板底部「保存配置」统一提交；
   · MonitorView 直连模式（详情页 ⚙ 进入）：direct=true，底部「保存」触发父级 PUT 全量配置。 */
const props = defineProps({
  open: { type: Boolean, default: false },
  host: { type: Object, required: true },
  direct: { type: Boolean, default: false }, // true = 弹窗内直接保存；false = 草稿（返回面板再保存）
  isNew: { type: Boolean, default: false }, // 新增主机允许编辑 id；已存在主机 id 只读
  deletable: { type: Boolean, default: false },
  saving: { type: Boolean, default: false },
  err: { type: String, default: '' },
  validate: { type: Function, default: null },
})
const emit = defineEmits(['close', 'save', 'del', 'saved', 'done', 'provisioned'])

/* ---------- 自动配置：任务化，点「完成」后才开始 ---------- */
const provPw = ref('')
const provTip = ref('')
const provTipCls = ref('bad')
const jobOpen = ref(false)
const jobId = ref('')
const jobStatus = ref('') // running / done / warning / error
const jobSteps = ref([])
const jobCurrent = ref('')
const jobError = ref('')
const jobWarning = ref('')
const jobHost = ref(null)
let pollTimer = null

function clearPoll() {
  if (pollTimer) { clearTimeout(pollTimer); pollTimer = null }
}
onBeforeUnmount(clearPoll)

function basicValidate(h) {
  if (!String(h?.id || '').trim()) return '请填写主机标识 id'
  if (!String(h?.name || '').trim()) return '请填写主机名称'
  if (!String(h?.group || '').trim()) return '请选择分组'
  if (h?.type === 'ssh') {
    if (!String(h.address || '').trim()) return '请填写服务器地址'
    const port = Number(h.port)
    if (!Number.isInteger(port) || port < 1 || port > 65535) return 'SSH 端口必须是 1–65535'
    if (!String(h.username || '').trim()) return '请填写 SSH 用户名'
    if (/公网|public/i.test(String(h.group)) && h.mode === 'agent') return '公网主机只允许 SSH 拉取'
  }
  return ''
}

async function startProvision() {
  if (jobStatus.value === 'running') return
  const err = basicValidate(props.host) || (props.validate ? props.validate(props.host) : '') || ''
  if (err) { provTip.value = err; provTipCls.value = 'bad'; return }
  if (!provPw.value) { provTip.value = '请输入目标机密码（仅用于本次自动配置）'; provTipCls.value = 'bad'; return }
  provTip.value = ''
  jobOpen.value = true
  jobStatus.value = 'running'
  jobSteps.value = []
  jobCurrent.value = '正在创建任务…'
  jobError.value = ''
  jobWarning.value = ''
  jobHost.value = null
  try {
    const r = await monApi('/api/monitor/hosts/provision', {
      method: 'POST',
      body: { host: JSON.parse(JSON.stringify(props.host)), password: provPw.value },
    })
    if (!r?.jobId) throw new Error('服务端未返回任务 id')
    jobId.value = r.jobId
    pollJob()
  } catch (e) {
    jobStatus.value = 'error'
    jobError.value = String(e.message || e)
    jobCurrent.value = ''
  }
}

function pollJob() {
  clearPoll()
  pollTimer = setTimeout(async () => {
    try {
      const r = await monApi(`/api/monitor/hosts/provision/${encodeURIComponent(jobId.value)}`)
      jobSteps.value = Array.isArray(r.steps) ? r.steps : []
      jobCurrent.value = r.current || ''
      jobStatus.value = r.status || 'running'
      jobError.value = r.error || ''
      jobWarning.value = r.warning || ''
      jobHost.value = r.host || null
      if (r.status === 'running') pollJob()
      else if (r.status === 'done' || r.status === 'warning') provPw.value = ''
    } catch (e) {
      jobStatus.value = 'error'
      jobError.value = String(e.message || e)
      jobCurrent.value = ''
    }
  }, 600)
}

function finishProvision() {
  const h = jobHost.value
  jobOpen.value = false
  clearPoll()
  if (h) emit('provisioned', h)
}
function dismissJob() {
  jobOpen.value = false
  jobStatus.value = ''
  jobError.value = ''
  jobWarning.value = ''
  jobSteps.value = []
  jobCurrent.value = ''
}
function retryProvision() {
  dismissJob()
  startProvision()
}

function onDoneClick() {
  if (props.direct) { emit('close'); return }
  if (!props.isNew) { emit('done'); return }
  startProvision()
}

/* 分组下拉：保留历史自定义值，避免选择后丢失 */
const groupOptions = computed(() => {
  const base = ['内网', '公网']
  const g = String(props.host?.group || '').trim()
  return g && !base.includes(g) ? [...base, g] : base
})
const isPublicGroup = computed(() => /公网|public/i.test(String(props.host?.group || '')))

/* 兜底：本机主机必须有 terminal 子对象（表单直接绑定其字段） */
watch(
  () => [props.open, props.host?.type, props.host?.group, props.isNew],
  () => {
    if (!props.open || !props.host) return
    if (props.host.type === 'local' && !props.host.terminal) {
      props.host.terminal = { host: '127.0.0.1', port: 22, username: 'root', authType: 'key', keyPath: '' }
    }
    if (props.host.type === 'ssh') {
      const isPublic = /公网|public/i.test(String(props.host.group || ''))
      if (isPublic) props.host.mode = 'ssh'
      else if (!props.host.mode) props.host.mode = props.isNew ? 'agent' : 'ssh'
    }
  },
  { immediate: true },
)

/* ---------- Agent 推送模式：一键安装命令 ---------- */
const installCmd = ref('')
const installTip = ref('')
const installBusy = ref(false)
async function genInstall() {
  if (!props.direct) { installTip.value = '草稿模式：请先保存配置，再重新打开主机生成安装命令'; return }
  installBusy.value = true
  installTip.value = ''
  try {
    const r = await monApi(`/api/monitor/hosts/${encodeURIComponent(props.host.id)}/agent-install`)
    installCmd.value = r.cmd
  } catch (e) { installTip.value = '生成失败：' + e.message } finally { installBusy.value = false }
}
async function copyInstall() {
  try { await navigator.clipboard.writeText(installCmd.value); installTip.value = '已复制，到目标服务器以 root 执行 ✓' }
  catch {
    const ta = document.createElement('textarea')
    ta.value = installCmd.value; ta.style.position = 'fixed'; ta.style.opacity = '0'
    document.body.appendChild(ta); ta.select()
    try { document.execCommand('copy'); installTip.value = '已复制，到目标服务器以 root 执行 ✓' } catch { installTip.value = '复制失败，请手动选择文本' }
    ta.remove()
  }
  setTimeout(() => { installTip.value = '' }, 2500)
}

function addDir() {
  const h = props.host
  const p = prompt(`输入 ${h.name || h.id} 上要跟踪的绝对目录路径（如 /opt/myapp）：`)
  if (!p) return
  if (!p.startsWith('/')) { alert('必须是绝对路径'); return }
  if (p === '/') { alert('不允许跟踪根目录（不越界采集）'); return }
  const clean = p.replace(/\/+$/, '')
  if ((props.host.effectiveDirs || []).some((d) => d.path === clean)) {
    alert('该目录已自动并入（主页登记 / 全局目录），无需重复添加')
    return
  }
  const list = h.trackedDirs || (h.trackedDirs = [])
  if (list.some((d) => d.path === clean)) { alert('该目录已在列表中'); return }
  list.push({ path: clean, source: 'host' })
}
function delDir(i) { props.host.trackedDirs.splice(i, 1) }

/* 自动并入的只读目录（统一探测发现 / 全局自定义 / 容器自动发现），与自有目录分开展示 */
const inheritedDirs = computed(() => {
  const own = new Set((props.host.trackedDirs || []).map((d) => d.path))
  return (props.host.effectiveDirs || []).filter((d) => d.source !== 'host' && !own.has(d.path))
})
function onDelete() {
  if (confirm(`删除主机 ${props.host.id}？（保存后生效）`)) emit('del')
}

/* 「前端隐藏」开关（与设置面板同一标记）：按目录写应用注解，后端探测与监控照常 */
const hideBusy = ref('')
async function toggleDirHidden(d) {
  if (hideBusy.value) return
  hideBusy.value = d.path
  try {
    await monApi('/api/appmeta', {
      method: 'POST',
      body: {
        directory: d.path,
        ...(props.host.type === 'ssh' && props.host.address ? { host: props.host.address } : {}),
        hidden: !d.hidden,
      },
    })
    d.hidden = !d.hidden
    emit('saved')
  } catch (e) {
    alert('操作失败：' + e.message)
  } finally {
    hideBusy.value = ''
  }
}
</script>

<template>
  <Teleport to="body">
    <!-- 点遮罩/空白处不关闭：防止误触丢失草稿，只能通过 ✕ / 取消/完成 按钮退出 -->
    <div v-if="open && host" class="mhe-mask">
      <div class="mhe">
        <div class="mhe-head">
          <h2>{{ host.type === 'local' ? '本机' : 'SSH 远程' }} · {{ host.name || host.id }}</h2>
          <code>{{ host.id }}</code>
          <span class="grow" />
          <button class="icon-btn" title="关闭" @click="emit('close')">✕</button>
        </div>
        <div class="mhe-body">
          <div class="form-grid">
            <label class="fitem">
              <span>主机标识 id{{ isNew ? '' : '（不可修改）' }}</span>
              <input
                v-model="host.id"
                type="text"
                class="mono"
                spellcheck="false"
                placeholder="如 my-server"
                :readonly="!isNew"
                :title="isNew ? '建议使用目录名或短标识，创建后不可修改' : '密钥与审计依赖此 id，创建后不可修改'"
              />
            </label>
            <label class="fitem"><span>名称</span><input v-model="host.name" placeholder="显示名称" /></label>
            <label class="fitem"><span>分组</span>
              <select v-model="host.group" title="内网 = 外机（绿）/ 公网（橙）；本机固定蓝色">
                <option v-for="g in groupOptions" :key="g" :value="g">{{ g }}</option>
              </select>
            </label>
            <template v-if="host.type === 'ssh'">
              <label class="fitem span2"><span>应用探测目录（该目录下每个子目录自动发现为一个应用；目录自身含 .git / package.json 等标记时视为单一应用）</span>
                <input v-model="host.appRoot" class="mono" placeholder="/root/applications" />
              </label>
              <label class="fitem"><span>地址</span><input v-model="host.address" class="mono" placeholder="IP 或域名" /></label>
              <label class="fitem"><span>SSH 端口</span><input v-model.number="host.port" type="number" min="1" max="65535" /></label>
              <label class="fitem"><span>用户名</span><input v-model="host.username" placeholder="root" /></label>
              <label class="fitem span2"><span>采集方式</span>
                <select v-model="host.mode" :disabled="isPublicGroup">
                  <option value="ssh">SSH 拉取（中心主动连接目标机，适合公网服务器；不安装 Agent）</option>
                  <option v-if="!isPublicGroup" value="agent">Agent 推送（目标机常驻 Agent 主动上报，适合内网服务器）</option>
                </select>
              </label>
              <p v-if="isPublicGroup" class="sub span2" style="margin:0">
                公网主机固定使用 SSH 拉取，不安装 Agent。密钥由中心自动生成并分发，无需填写私钥路径。
              </p>
            </template>
            <template v-else>
              <label class="fitem span2"><span>应用探测目录（该目录下每个子目录自动发现为一个应用；目录自身含 .git / package.json 等标记时视为单一应用）</span>
                <input v-model="host.appRoot" class="mono" placeholder="/root/applications" />
              </label>
              <label class="fitem"><span>展示地址</span><input v-model="host.address" class="mono" placeholder="10.8.11.4" /></label>
              <label class="fitem"><span>终端主机</span><input v-model="host.terminal.host" class="mono" placeholder="127.0.0.1" /></label>
              <label class="fitem"><span>终端端口</span><input v-model.number="host.terminal.port" type="number" min="1" max="65535" /></label>
              <label class="fitem"><span>终端用户</span><input v-model="host.terminal.username" placeholder="root" /></label>
              <label class="fitem"><span>认证</span>
                <select v-model="host.terminal.authType"><option value="key">密钥</option><option value="password">密码</option></select>
              </label>
              <label v-if="host.terminal.authType === 'key'" class="fitem span2"><span>私钥路径</span><input v-model="host.terminal.keyPath" class="mono" placeholder="/root/.ssh/id_rsa" /></label>
              <div v-else class="fitem span2"><span>密码凭据</span><div class="cred-box">密码由「自动部署」或 CLI 加密保存，此处不显示明文。</div></div>
            </template>
          </div>

          <div v-if="host.type === 'ssh' && (isNew || direct)" class="he-dirs">
            <div class="sub" style="margin-bottom:4px">
              自动配置密钥：{{ host.mode === 'agent'
                ? '生成并分发密钥，然后安装 Agent；日常由 Agent 主动推送，SSH 仅用于终端与维护。'
                : '只生成并分发密钥，不安装 Agent；由中心定时 SSH 拉取。' }}
            </div>
            <div class="dir-row" style="align-items:center">
              <input
                v-model="provPw"
                type="password"
                placeholder="目标机密码（仅本次使用，成功后加密存档备用）"
                autocomplete="new-password"
                style="flex:1;margin:0"
                :disabled="jobStatus === 'running'"
                @keydown.enter="direct ? startProvision() : onDoneClick()"
              />
              <button v-if="direct" class="mini-btn" :disabled="jobStatus === 'running'" @click="startProvision">
                {{ host.mode === 'agent' ? '自动配置并安装 Agent' : '自动配置 SSH 免密' }}
              </button>
            </div>
            <p v-if="isNew && !direct" class="sub">
              点击底部「完成」后才开始：{{ host.mode === 'agent' ? '生成密钥、写入 authorized_keys、安装 Agent' : '生成密钥、写入 authorized_keys、验证免密并首次采集' }}。
            </p>
            <p v-if="provTip" class="sub" :style="{ color: provTipCls === 'ok' ? 'var(--green)' : 'var(--red)' }">{{ provTip }}</p>
          </div>
          <p v-if="host.note" class="sub">{{ host.note }}</p>

          <div class="he-dirs">
            <div class="sub" style="margin-bottom:4px">
              该主机跟踪目录（目录级资源统计；探测发现的应用目录已自动并入，隐藏只影响前端展示、监控照常）
            </div>
            <div v-for="d in inheritedDirs" :key="'in-' + d.path" class="dir-row inherited">
              <span class="d-path" :title="d.path">{{ d.source === 'container' ? d.name : d.path }}</span>
              <span class="d-src" :class="d.source">{{ d.source === 'probe' ? '探测发现' : d.source === 'homepage' ? '主页登记' : d.source === 'container' ? '自动发现' : '全局' }}</span>
              <span v-if="d.hidden" class="d-src hidden-tag" title="已在前端隐藏；后端探测与监控照常">已隐藏</span>
              <button
                v-if="d._probe"
                class="mini-btn"
                :disabled="hideBusy === d.path"
                :title="d.hidden ? '取消隐藏：恢复在前端展示' : '在前端隐藏该应用（后端照常探测与监控）'"
                @click="toggleDirHidden(d)"
              >{{ hideBusy === d.path ? '…' : d.hidden ? '取消隐藏' : '隐藏' }}</button>
            </div>
            <div v-for="(d, di) in host.trackedDirs" :key="d.path" class="dir-row">
              <span class="d-path">{{ d.path }}</span>
              <span class="d-src">主机目录</span>
              <button class="mini-btn danger" @click="delDir(di)">移除</button>
            </div>
            <p v-if="!inheritedDirs.length && !(host.trackedDirs || []).length" class="sub">暂无跟踪目录（设置上方「应用探测目录」后自动发现）</p>
            <button class="mini-btn" @click="addDir">＋添加该主机目录</button>
          </div>

          <div v-if="host.type === 'ssh' && host.mode === 'agent' && direct" class="he-dirs">
            <div class="sub" style="margin-bottom:4px">
              Agent 一键安装（在目标服务器以 root 执行；安装后监控数据由 agent 推送，SSH 仅用于打开终端）
            </div>
            <div class="dir-row">
              <span class="d-path">{{ installCmd || '尚未生成安装命令' }}</span>
              <button class="mini-btn" :disabled="installBusy || !direct" :title="direct ? '' : '草稿模式：保存配置后才能生成'" @click="installCmd ? copyInstall() : genInstall()">
                {{ installBusy ? '生成中…' : installCmd ? '复制' : '生成安装命令' }}
              </button>
            </div>
            <p v-if="installTip" class="sub" :style="{ color: installTip.includes('复制') ? 'var(--green)' : 'var(--red)' }">{{ installTip }}</p>
          </div>

          <p v-if="host.type === 'ssh' && host.mode !== 'agent'" class="sub cred-tip">
            密钥由中心自动生成并分发，无需填写私钥路径；目标机密码仅用于本次免密引导，成功后加密存档备用。
          </p>
          <p v-if="host.type === 'ssh' && host.mode === 'agent'" class="sub cred-tip">
            密钥由中心自动生成并分发；Agent 模式下终端仍走 SSH，数据推送断流 >70 秒会显示离线。
          </p>
        </div>
        <div class="mhe-foot">
          <span v-if="err" class="err-tip">{{ err }}</span>
          <span v-else-if="!direct" class="sub">点击「完成」后开始自动配置；密钥无需手填</span>
          <button v-if="deletable" class="mini-btn danger" @click="onDelete">删除此主机</button>
          <span class="grow" />
          <button v-if="direct" class="ghost-btn" @click="emit('close')">取消</button>
          <button v-else class="primary-btn" :disabled="jobStatus === 'running' || saving" @click="onDoneClick">
            {{ isNew ? '完成并开始配置' : '完成' }}
          </button>
          <button v-if="direct" class="primary-btn" :disabled="saving" @click="emit('save')">{{ saving ? '保存中…' : '保存' }}</button>
        </div>
      </div>
    </div>

    <!-- 自动配置进度：完成任务后展示，执行中不可关闭 -->
    <div v-if="jobOpen" class="prov-mask">
      <div class="prov-panel">
        <h3>{{ jobStatus === 'error' ? '自动配置失败' : jobStatus === 'warning' ? '自动配置完成（有提示）' : jobStatus === 'done' ? '自动配置完成' : '正在自动配置…' }}</h3>
        <p class="sub">
          {{ host.mode === 'agent'
            ? 'Agent 推送：生成密钥 → 写入 authorized_keys → 安装 Agent → 等待首次推送'
            : 'SSH 拉取：生成密钥 → 写入 authorized_keys → 免密验证 → 首次采集（不安装 Agent）' }}
        </p>
        <ol class="job-steps">
          <li v-for="(st, i) in jobSteps" :key="i"><span class="step-ok">✓</span>{{ st }}</li>
          <li v-if="jobCurrent" class="step-running"><span class="step-spin" />{{ jobCurrent }}</li>
        </ol>
        <p v-if="jobWarning" class="job-warn">{{ jobWarning }}</p>
        <p v-if="jobError" class="job-err">{{ jobError }}</p>
        <div class="job-actions">
          <template v-if="jobStatus === 'error'">
            <button class="ghost-btn" @click="dismissJob">返回修改</button>
            <button class="primary-btn" @click="retryProvision">重试</button>
          </template>
          <button v-else-if="jobStatus === 'done' || jobStatus === 'warning'" class="primary-btn" @click="finishProvision">完成</button>
          <span v-else class="sub">执行中，请勿关闭…</span>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script>
export default { name: 'MonitorHostEdit' }
</script>

<style scoped>
.grow { flex: 1; }
.sub { color: var(--text-2); font-size: 12px; }
.mhe-mask { position: fixed; inset: 0; background: rgb(0 0 0 / 0.45); backdrop-filter: blur(3px); z-index: 80; display: flex; align-items: center; justify-content: center; padding: 24px; }
.mhe { width: 560px; max-width: 100%; max-height: 90vh; display: flex; flex-direction: column; background: var(--bg); border-radius: 14px; box-shadow: var(--shadow-hover); border: 1px solid var(--border); }
.mhe-head { display: flex; align-items: center; gap: 8px; padding: 13px 16px; border-bottom: 1px solid var(--border); flex: none; }
.mhe-head h2 { margin: 0; font-size: 15px; }
.mhe-head code { font-family: var(--mono); font-size: 11.5px; color: var(--text-2); background: var(--bg-hover); border-radius: 4px; padding: 1px 6px; }
.mhe-body { padding: 14px 16px 6px; flex: 1 1 auto; min-height: 0; overflow: auto; }
.form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px 14px; }
.fitem { display: flex; flex-direction: column; gap: 4px; font-size: 12px; color: var(--text-2); min-width: 0; }
.fitem > span { font-size: 12px; color: var(--text-2); }
.fitem input, .fitem select {
  font: inherit; font-size: 13.5px; color: var(--text);
  background-color: var(--bg); border: 1px solid var(--border); border-radius: 8px;
  padding: 7px 10px; outline: none; width: 100%; min-width: 0;
  transition: border-color 0.15s ease;
}
.fitem input:focus, .fitem select:focus { border-color: var(--accent); }
.fitem input:read-only { background: var(--bg-hover); color: var(--text-2); cursor: default; }
.fitem input::placeholder { color: var(--text-2); opacity: 0.55; }
.fitem select {
  appearance: none; cursor: pointer; padding-right: 30px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='6' viewBox='0 0 10 6'%3E%3Cpath d='M1 1l4 4 4-4' fill='none' stroke='%236b7280' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E");
  background-repeat: no-repeat; background-position: right 10px center; background-size: 10px;
}
.fitem.span2 { grid-column: 1 / -1; }
.cred-box { font-size: 12.5px; color: var(--text-2); line-height: 1.55; background: var(--bg-hover); border: 1px dashed var(--border); border-radius: 8px; padding: 7px 10px; }
.he-dirs { margin-top: 12px; padding-top: 10px; border-top: 1px dashed var(--border); }
.hidden-tag { background: var(--amber-soft) !important; color: var(--amber) !important; }
.prov-steps { margin: 8px 0 4px; padding-left: 20px; color: var(--text-2); font-size: 12px; }
.prov-steps li { margin: 2px 0; }
.dir-row { display: flex; align-items: center; gap: 8px; padding: 6px 10px; border: 1px solid var(--border); border-radius: 8px; margin-bottom: 6px; background: var(--bg); }
.dir-row.inherited { background: transparent; border-style: dashed; }
.d-path { font-family: var(--mono); font-size: 12.5px; flex: 1; overflow: hidden; text-overflow: ellipsis; }
.d-src { font-size: 11px; border-radius: 999px; padding: 0 8px; background: var(--purple-soft); color: var(--purple); flex: none; }
.d-src.homepage { background: var(--accent-soft); color: var(--accent); }
.d-src.custom { background: var(--amber-soft); color: var(--amber); }
.d-src.container { background: var(--teal-soft); color: var(--teal); }
.cred-tip { margin: 10px 0 8px; line-height: 1.6; }
code { font-family: var(--mono); font-size: 11.5px; background: var(--bg-hover); border-radius: 4px; padding: 0 4px; }
.mhe-foot { display: flex; align-items: center; gap: 10px; padding: 12px 16px 14px; border-top: 1px solid var(--border); flex-wrap: wrap; }
.err-tip { color: var(--red); font-size: 12.5px; }
.mini-btn { border: 1px solid var(--border); background: var(--bg-soft); border-radius: 6px; padding: 2px 8px; font-size: 12.5px; cursor: pointer; color: var(--text-2); }
.mini-btn:hover { border-color: var(--accent); color: var(--accent); }
.mini-btn.danger:hover { border-color: var(--red); color: var(--red); }
.ghost-btn { border: 1px solid var(--border); background: var(--bg-soft); color: var(--text); border-radius: 8px; padding: 5px 14px; font-size: 13.5px; cursor: pointer; }
.ghost-btn:hover { border-color: var(--accent); color: var(--accent); }
.primary-btn { border: 1px solid var(--accent); background: var(--accent); color: #fff; border-radius: 8px; padding: 6px 16px; font-size: 13.5px; cursor: pointer; }
.primary-btn:hover { filter: brightness(1.06); }
.primary-btn:disabled { opacity: 0.6; cursor: default; }
.prov-mask { position: fixed; inset: 0; z-index: 95; background: rgb(0 0 0 / 0.5); backdrop-filter: blur(3px); display: flex; align-items: center; justify-content: center; padding: 24px; }
.prov-panel { width: 520px; max-width: 100%; max-height: 88vh; overflow: auto; background: var(--bg); border: 1px solid var(--border); border-radius: 14px; padding: 18px 20px; box-shadow: var(--shadow-hover); }
.prov-panel h3 { margin: 0 0 6px; font-size: 15px; }
.job-steps { margin: 12px 0 6px; padding-left: 0; list-style: none; display: flex; flex-direction: column; gap: 6px; font-size: 12.5px; color: var(--text); }
.job-steps li { display: flex; align-items: center; gap: 8px; }
.step-ok { color: var(--green); font-weight: 700; }
.step-running { color: var(--accent); }
.step-spin { width: 10px; height: 10px; border: 2px solid var(--accent-soft); border-top-color: var(--accent); border-radius: 50%; animation: spin 0.8s linear infinite; flex: none; }
@keyframes spin { to { transform: rotate(360deg); } }
.job-warn { color: var(--amber); font-size: 12.5px; line-height: 1.6; background: var(--amber-soft); border-radius: 8px; padding: 8px 10px; }
.job-err { color: var(--red); font-size: 12.5px; line-height: 1.6; background: var(--red-soft); border-radius: 8px; padding: 8px 10px; }
.job-actions { display: flex; align-items: center; justify-content: flex-end; gap: 10px; margin-top: 14px; }
@media (max-width: 560px) {
  .form-grid { grid-template-columns: 1fr; }
  .fitem.span2 { grid-column: auto; }
}
</style>
