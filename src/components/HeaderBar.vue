<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import type { ConnectionStatus, ConnectionType, ExportSettings } from '@/types'
import { CONNECTION_TYPE_OPTIONS, BAUD_RATES } from '@/types'
import ExportSettingsPopover from './ExportSettingsPopover.vue'

const props = defineProps<{
  status: ConnectionStatus
  isSupported: boolean
  connectionType: ConnectionType
  wsUrl: string
  btServiceUUID: string
  btCharacteristicUUID: string
  baudRate: number
  isDark: boolean
  isRunning: boolean
  isAutoReconnecting: boolean
  exportSettings: ExportSettings
  hasData: boolean
  hasConnectedBefore?: boolean
}>()

const emit = defineEmits<{
  connect: []
  'connect:forceSelect': []
  cancelAutoReconnect: []
  toggleRunning: []
  export: []
  import: []
  toggleTheme: []
  'update:exportSettings': [value: ExportSettings]
  'update:connectionType': [value: ConnectionType]
  'update:wsUrl': [value: string]
  'update:btServiceUUID': [value: string]
  'update:btCharacteristicUUID': [value: string]
  'update:baudRate': [value: number]
}>()

const exportMenuOpen = ref(false)
const exportWrapper = ref<HTMLElement | null>(null)

const handleExportClick = () => {
  if (!props.hasData) return
  exportMenuOpen.value = false
  emit('export')
}

const handlePopoverExport = () => {
  exportMenuOpen.value = false
  emit('export')
}

const handleDocumentMouseDown = (event: MouseEvent) => {
  if (!exportMenuOpen.value) return
  if (exportWrapper.value && !exportWrapper.value.contains(event.target as Node)) {
    exportMenuOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('mousedown', handleDocumentMouseDown)
})

onUnmounted(() => {
  document.removeEventListener('mousedown', handleDocumentMouseDown)
})

const localWsUrl = ref(props.wsUrl)
const localBtServiceUUID = ref(props.btServiceUUID)
const localBtCharacteristicUUID = ref(props.btCharacteristicUUID)
const localBaudRate = ref(props.baudRate)

watch(() => props.wsUrl, (val) => {
  localWsUrl.value = val
})

watch(() => props.btServiceUUID, (val) => {
  localBtServiceUUID.value = val
})

watch(() => props.btCharacteristicUUID, (val) => {
  localBtCharacteristicUUID.value = val
})

watch(() => props.baudRate, (val) => {
  localBaudRate.value = val
})

const updateWsUrl = () => {
  emit('update:wsUrl', localWsUrl.value)
}

const updateBtServiceUUID = () => {
  emit('update:btServiceUUID', localBtServiceUUID.value)
}

const updateBtCharacteristicUUID = () => {
  emit('update:btCharacteristicUUID', localBtCharacteristicUUID.value)
}

const updateBaudRate = () => {
  const value = Math.max(300, localBaudRate.value || 115200)
  localBaudRate.value = value
  emit('update:baudRate', value)
}

const handleConnectionTypeChange = (event: Event) => {
  const target = event.target as HTMLSelectElement
  emit('update:connectionType', target.value as ConnectionType)
}

const statusText = {
  disconnected: '未连接',
  connecting: '连接中...',
  connected: '已连接',
  error: '错误'
}

const statusColor = {
  disconnected: 'bg-gray-500',
  connecting: 'bg-yellow-500',
  connected: 'bg-green-500',
  error: 'bg-red-500'
}

const currentStatusText = computed(() => props.isAutoReconnecting ? '自动重连中' : statusText[props.status])
const currentStatusColor = computed(() => props.isAutoReconnecting ? 'bg-yellow-500' : statusColor[props.status])
</script>

<template>
  <header :class="['border-b px-4 py-3 flex items-center justify-between', isDark ? 'bg-gray-800 border-gray-700' : 'bg-gray-100 border-gray-300']">
    <!-- 标题 -->
    <div class="flex items-center gap-3">
      <h1 :class="['text-xl font-semibold', isDark ? 'text-white' : 'text-gray-900']">JustFloat 示波器</h1>
      <span :class="['text-xs', isDark ? 'text-gray-500' : 'text-gray-400']">Web Serial Protocol Analyzer</span>
    </div>

    <!-- 工具按钮组 -->
    <div class="flex items-center gap-2">
      <!-- 导入 -->
      <button
        :class="['px-3 py-1.5 text-sm rounded', isDark ? 'bg-gray-700 hover:bg-gray-600 text-gray-300' : 'bg-white hover:bg-gray-200 text-gray-700']"
        @click="emit('import')"
      >
        导入
      </button>

      <!-- 导出 + 导出设置 -->
      <div ref="exportWrapper" class="relative flex items-center gap-1">
        <button
          :class="['px-3 py-1.5 text-sm rounded', hasData
            ? (isDark ? 'bg-gray-700 hover:bg-gray-600 text-gray-300' : 'bg-white hover:bg-gray-200 text-gray-700')
            : (isDark ? 'bg-gray-800 text-gray-600 cursor-not-allowed' : 'bg-gray-100 text-gray-400 cursor-not-allowed')]"
          :disabled="!hasData"
          :title="hasData ? '按当前导出设置导出数据' : '暂无数据可导出'"
          @click="handleExportClick"
        >
          导出
        </button>
        <button
          :class="['p-1.5 text-sm rounded', isDark ? 'bg-gray-700 hover:bg-gray-600 text-gray-300' : 'bg-white hover:bg-gray-200 text-gray-700', exportMenuOpen ? (isDark ? 'ring-1 ring-blue-500' : 'ring-1 ring-blue-600') : '']"
          title="导出设置（名称、格式等）"
          :aria-expanded="exportMenuOpen"
          @click="exportMenuOpen = !exportMenuOpen"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.5 6h9.75M10.5 6a1.5 1.5 0 11-3 0m3 0a1.5 1.5 0 10-3 0M3.75 6H7.5m3 12h9.75m-9.75 0a1.5 1.5 0 01-3 0m3 0a1.5 1.5 0 00-3 0m-3.75 0H7.5m9-6h3.75m-3.75 0a1.5 1.5 0 01-3 0m3 0a1.5 1.5 0 00-3 0m-9.75 0h9.75" />
          </svg>
        </button>

        <ExportSettingsPopover
          v-if="exportMenuOpen"
          :settings="exportSettings"
          :has-data="hasData"
          :is-dark="isDark"
          @update:settings="emit('update:exportSettings', $event)"
          @export="handlePopoverExport"
          @close="exportMenuOpen = false"
        />
      </div>

      <!-- 开始 / 停止 -->
      <button
        :class="['px-3 py-1.5 text-sm rounded text-white flex items-center gap-1.5', isRunning ? 'bg-red-600 hover:bg-red-700' : 'bg-green-600 hover:bg-green-700']"
        :title="isRunning ? '停止接收数据（保留当前波形）' : '开始接收数据（会先清除当前数据）'"
        @click="emit('toggleRunning')"
      >
        <svg v-if="isRunning" class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24">
          <rect x="6" y="5" width="4" height="14" rx="1" />
          <rect x="14" y="5" width="4" height="14" rx="1" />
        </svg>
        <svg v-else class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 24 24">
          <path d="M7 4.5v15a1 1 0 001.54.84l12-7.5a1 1 0 000-1.68l-12-7.5A1 1 0 007 4.5z" />
        </svg>
        {{ isRunning ? '停止' : '开始' }}
      </button>

      <!-- 主题切换按钮 -->
      <button
        :class="['p-1.5 rounded', isDark ? 'bg-gray-700 hover:bg-gray-600 text-gray-300' : 'bg-white hover:bg-gray-200 text-gray-700']"
        @click="emit('toggleTheme')"
        title="切换主题"
      >
        <!-- 月亮图标（浅色模式显示） -->
        <svg v-if="!isDark" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z" />
        </svg>
        <!-- 太阳图标（深色模式显示） -->
        <svg v-else class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z" />
        </svg>
      </button>

      <div :class="['w-px h-6 mx-2', isDark ? 'bg-gray-600' : 'bg-gray-400']"></div>

      <!-- 连接方式选择 -->
      <select
        :value="connectionType"
        :class="['px-2 py-1.5 text-sm rounded border focus:outline-none focus:border-blue-500', isDark ? 'bg-gray-700 text-gray-300 border-gray-600' : 'bg-white text-gray-700 border-gray-300']"
        :disabled="status === 'connected' || status === 'connecting'"
        @change="handleConnectionTypeChange"
      >
        <option
          v-for="option in CONNECTION_TYPE_OPTIONS"
          :key="option.value"
          :value="option.value"
        >
          {{ option.label }}
        </option>
      </select>

      <!-- 串口波特率输入 -->
      <div v-if="connectionType === 'serial'" class="flex items-center gap-1">
        <input
          v-model.number="localBaudRate"
          type="number"
          list="baudRateList"
          min="300"
          max="4000000"
          placeholder="115200"
          :class="['px-2 py-1.5 text-sm rounded border focus:outline-none focus:border-blue-500 w-28', isDark ? 'bg-gray-700 text-gray-300 border-gray-600' : 'bg-white text-gray-700 border-gray-300']"
          :disabled="status === 'connected' || status === 'connecting'"
          @blur="updateBaudRate"
          @keyup.enter="updateBaudRate"
        />
        <datalist id="baudRateList">
          <option v-for="rate in BAUD_RATES" :key="rate" :value="rate" />
        </datalist>
        <span :class="['text-xs', isDark ? 'text-gray-500' : 'text-gray-400']">bps</span>
      </div>

      <!-- WebSocket 地址输入 -->
      <input
        v-if="connectionType === 'websocket'"
        v-model="localWsUrl"
        type="text"
        placeholder="ws://localhost:8080"
        :class="['px-2 py-1.5 text-sm rounded border focus:outline-none focus:border-blue-500 w-48', isDark ? 'bg-gray-700 text-gray-300 border-gray-600' : 'bg-white text-gray-700 border-gray-300']"
        :disabled="status === 'connected' || status === 'connecting'"
        @blur="updateWsUrl"
        @keyup.enter="updateWsUrl"
      />

      <!-- 蓝牙 UUID 输入 -->
      <template v-if="connectionType === 'bluetooth'">
        <input
          v-model="localBtServiceUUID"
          type="text"
          placeholder="服务 UUID (如 ffe0)"
          :class="['px-2 py-1.5 text-sm rounded border focus:outline-none focus:border-blue-500 w-36', isDark ? 'bg-gray-700 text-gray-300 border-gray-600' : 'bg-white text-gray-700 border-gray-300']"
          :disabled="status === 'connected' || status === 'connecting'"
          @blur="updateBtServiceUUID"
          @keyup.enter="updateBtServiceUUID"
        />
        <input
          v-model="localBtCharacteristicUUID"
          type="text"
          placeholder="特征 UUID (如 ffe1)"
          :class="['px-2 py-1.5 text-sm rounded border focus:outline-none focus:border-blue-500 w-36', isDark ? 'bg-gray-700 text-gray-300 border-gray-600' : 'bg-white text-gray-700 border-gray-300']"
          :disabled="status === 'connected' || status === 'connecting'"
          @blur="updateBtCharacteristicUUID"
          @keyup.enter="updateBtCharacteristicUUID"
        />
      </template>

      <div :class="['w-px h-6 mx-2', isDark ? 'bg-gray-600' : 'bg-gray-400']"></div>

      <!-- 连接状态 -->
      <div class="flex items-center gap-2">
        <span
          class="w-2 h-2 rounded-full"
          :class="currentStatusColor"
        ></span>
        <span :class="['text-sm', isDark ? 'text-gray-400' : 'text-gray-600']">{{ currentStatusText }}</span>
      </div>

      <!-- 连接按钮组 -->
      <template v-if="isSupported">
        <!-- 意外断连后的自动重连：按钮显示“自动重连”，点击取消 -->
        <button
          v-if="isAutoReconnecting"
          class="px-4 py-1.5 text-sm rounded bg-amber-600 hover:bg-amber-700 text-white flex items-center gap-1.5"
          title="点击取消自动重连"
          @click="emit('cancelAutoReconnect')"
        >
          <svg class="w-4 h-4 animate-spin" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
          </svg>
          自动重连
        </button>

        <template v-else>
          <!-- 重新选择串口按钮（仅在串口模式下且非首次连接时显示） -->
          <button
            v-if="connectionType === 'serial' && hasConnectedBefore && status !== 'connected'"
            :class="['px-3 py-1.5 text-sm rounded', isDark ? 'bg-gray-700 hover:bg-gray-600 text-gray-300' : 'bg-white hover:bg-gray-200 text-gray-700']"
            :disabled="status === 'connecting'"
            @click="emit('connect:forceSelect')"
            title="重新选择串口"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
            </svg>
          </button>

          <!-- 连接/断开按钮 -->
          <button
            class="px-4 py-1.5 text-sm rounded"
            :class="status === 'connected'
              ? 'bg-red-600 hover:bg-red-700 text-white'
              : 'bg-blue-600 hover:bg-blue-700 text-white'"
            :disabled="status === 'connecting'"
            @click="emit('connect')"
          >
            {{ status === 'connected' ? '断开' : status === 'connecting' ? '连接中...' : '连接' }}
          </button>
        </template>
      </template>

      <span v-else :class="['text-sm', isDark ? 'text-red-400' : 'text-red-600']">
        浏览器不支持 Web Serial API
      </span>
    </div>
  </header>
</template>
