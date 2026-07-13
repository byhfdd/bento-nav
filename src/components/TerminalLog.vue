<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

interface LogEntry {
  id: number
  time: string
  level: 'INFO' | 'WARN' | 'OK' | 'ERR'
  msg: string
}

const logMessages = [
  { level: 'INFO' as const, msg: '系统初始化完成，加载导航模块...' },
  { level: 'OK' as const, msg: '连接节点 NODE-01 成功，延迟 12ms' },
  { level: 'INFO' as const, msg: '同步数据流 #4829，包大小 2.4KB' },
  { level: 'WARN' as const, msg: 'NODE-03 响应超时，切换备用链路' },
  { level: 'OK' as const, msg: '备用链路建立，延迟 34ms' },
  { level: 'INFO' as const, msg: '缓存刷新完成，命中率 94.7%' },
  { level: 'ERR' as const, msg: 'NODE-04 连接中断，错误码 0x7F2A' },
  { level: 'INFO' as const, msg: '启动自动重连协议，尝试 1/3...' },
  { level: 'OK' as const, msg: 'NODE-04 重连成功，延迟 89ms' },
  { level: 'INFO' as const, msg: '全息地图渲染引擎 v2.4.1 已启动' },
  { level: 'WARN' as const, msg: '内存使用率 78%，接近阈值' },
  { level: 'INFO' as const, msg: '执行垃圾回收，释放 128MB' },
  { level: 'OK' as const, msg: '内存使用率降至 52%' },
  { level: 'INFO' as const, msg: '接收广播信号，频率 2.4GHz' },
  { level: 'INFO' as const, msg: '加密通道建立，AES-256-GCM' },
  { level: 'ERR' as const, msg: 'NODE-08 心跳丢失，标记为离线' },
  { level: 'WARN' as const, msg: '安全扫描检测到异常流量' },
  { level: 'OK' as const, msg: '防火墙规则已更新，拦截 23 个请求' },
  { level: 'INFO' as const, msg: '日志轮转完成，归档至 /var/log/nav/' },
  { level: 'INFO' as const, msg: '系统运行时间 14h 32m 07s' },
]

const logs = ref<LogEntry[]>([])
let logId = 0
let timer: number | null = null

function formatTime(): string {
  const now = new Date()
  return now.toTimeString().split(' ')[0] + '.' + String(now.getMilliseconds()).padStart(3, '0')
}

function addLog() {
  const template = logMessages[Math.floor(Math.random() * logMessages.length)]
  logs.value.push({
    id: ++logId,
    time: formatTime(),
    level: template.level,
    msg: template.msg,
  })
  // 保留最近 50 条
  if (logs.value.length > 50) {
    logs.value = logs.value.slice(-50)
  }
}

function levelColor(level: string) {
  switch (level) {
    case 'OK': return '#00ff88'
    case 'WARN': return '#ffcc00'
    case 'ERR': return '#ff3300'
    default: return 'var(--text-secondary)'
  }
}

onMounted(() => {
  // 初始填充几条
  for (let i = 0; i < 6; i++) addLog()
  timer = window.setInterval(addLog, 2000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div
    class="relative overflow-hidden"
    :style="{
      border: '2px solid var(--border)',
      background: 'var(--bg-secondary)',
    }"
  >
    <!-- 标题栏 -->
    <div class="flex items-center justify-between px-4 py-2" style="border-bottom: 2px solid var(--border);">
      <div class="flex items-center gap-2">
        <span class="tag tag-accent">LOG</span>
        <span class="font-mono text-[10px] sm:text-xs font-bold text-[var(--text-secondary)] uppercase tracking-wider">
          终端日志 / TERMINAL
        </span>
      </div>
      <div class="flex items-center gap-3">
        <span class="font-mono text-[10px] text-[var(--text-secondary)]">
          {{ logs.length }} ENTRIES
        </span>
        <span class="w-2 h-2 rounded-full bg-[#00ff88] animate-pulse"></span>
      </div>
    </div>

    <!-- 日志区域 -->
    <div
      class="overflow-y-auto font-mono text-[11px] sm:text-xs"
      :style="{
        maxHeight: '200px',
        borderTop: '1px solid var(--border-thin)',
      }"
    >
      <div
        v-for="log in logs"
        :key="log.id"
        class="flex items-start gap-2 px-4 py-1.5 transition-all duration-300"
        :style="{
          borderBottom: '1px solid var(--border-thin)',
          opacity: 0.9,
        }"
      >
        <!-- 时间戳 -->
        <span class="flex-shrink-0 text-[var(--text-secondary)] opacity-60">
          [{{ log.time }}]
        </span>
        <!-- 级别 -->
        <span
          class="flex-shrink-0 font-bold w-10 text-center"
          :style="{ color: levelColor(log.level) }"
        >
          {{ log.level }}
        </span>
        <!-- 消息 -->
        <span class="flex-1" :style="{ color: 'var(--text-primary)' }">
          {{ log.msg }}
        </span>
      </div>
    </div>

    <!-- 底部状态栏 -->
    <div class="flex items-center justify-between px-4 py-1.5" style="border-top: 2px solid var(--border);">
      <div class="flex items-center gap-3">
        <span class="font-mono text-[9px] sm:text-[10px] text-[var(--text-secondary)]">
          STREAM: ACTIVE
        </span>
        <span class="font-mono text-[9px] sm:text-[10px] text-[var(--text-secondary)]">
          BUF: {{ logs.length }}/50
        </span>
      </div>
      <span class="font-mono text-[9px] sm:text-[10px] text-[var(--text-secondary)]">
        NAV-SYS v2.4.1
      </span>
    </div>
  </div>
</template>
