<script setup lang="ts">
import { ref, watch, onUnmounted, provide, computed, onMounted } from 'vue'
import HeaderBar from './components/HeaderBar.vue'
import SidePanel from './components/SidePanel.vue'
import OscilloscopeChart from './components/OscilloscopeChart.vue'
import SelectionStatsPanel from './components/SelectionStatsPanel.vue'
import StatusBar from './components/StatusBar.vue'
import ChannelAnalysisModal from './components/ChannelAnalysisModal.vue'
import { useSerial } from './composables/useSerial'
import { useWebSocket } from './composables/useWebSocket'
import { useBluetooth } from './composables/useBluetooth'
import { useProtocolParser } from './composables/useProtocolParser'
import { useDataBuffer } from './composables/useDataBuffer'
import { useChannelConfig } from './composables/useChannelConfig'
import { useStorage } from './composables/useStorage'
import type { AppConfig, ExportData, ProtocolType, ConnectionType, ConnectionStatus, ExportSettings, ChannelConfig } from './types'
import { buildCsv, buildExportFileName, downloadJson, downloadText, readJsonFile } from '@/utils/helpers'

// 初始化存储
const { loadConfig, saveConfig, loadExportSettings, saveExportSettings } = useStorage()
const savedConfig = loadConfig()

// 初始化各模块
const serial = useSerial()
const websocket = useWebSocket()
const bluetooth = useBluetooth()
const parser = useProtocolParser()
const buffer = useDataBuffer(savedConfig.bufferSize)
const channelConfig = useChannelConfig()

// 手动采样率（null = 自动估算）
const sampleRateOverride = ref<number | null>(savedConfig.sampleRateOverride ?? null)
buffer.setSampleRateOverride(sampleRateOverride.value)

watch(sampleRateOverride, (rate) => {
  buffer.setSampleRateOverride(rate)
})

// 加载通道配置
if (savedConfig.channels.length > 0) {
  channelConfig.loadChannels(savedConfig.channels)
}

// 主题状态
const isDark = ref(savedConfig.isDark ?? true)

// 初始化主题
onMounted(() => {
  updateThemeClass()
})

// 更新主题类
const updateThemeClass = () => {
  if (isDark.value) {
    document.documentElement.classList.add('dark')
  } else {
    document.documentElement.classList.remove('dark')
  }
}

// 切换主题
const toggleTheme = () => {
  isDark.value = !isDark.value
  updateThemeClass()
}


// 配置状态
const baudRate = ref(savedConfig.baudRate)
const bufferSize = ref<number>(savedConfig.bufferSize)
const protocol = ref<ProtocolType>(savedConfig.protocol || 'justfloat')
const connectionType = ref<ConnectionType>(savedConfig.connectionType || 'serial')
const wsUrl = ref(savedConfig.wsUrl || 'ws://localhost:8080')
const btServiceUUID = ref(savedConfig.btServiceUUID || 'ffe0')
const btCharacteristicUUID = ref(savedConfig.btCharacteristicUUID || 'ffe1')
const isFirstSerialConnection = ref(savedConfig.isFirstSerialConnection ?? true)

// 数据采集运行状态（停止后保留当前波形，开始时会清空数据）
const isRunning = ref(true)

// 导出设置（更改后立即持久化）
const exportSettings = ref<ExportSettings>(loadExportSettings())
watch(exportSettings, (settings) => {
  saveExportSettings(settings)
}, { deep: true })

// 当前连接模块（根据连接类型切换）
const currentConnection = computed(() => {
  switch (connectionType.value) {
    case 'websocket':
      return websocket
    case 'bluetooth':
      return bluetooth
    default:
      return serial
  }
})

// 光标值状态
const cursorValues = ref<number[] | null>(null)
const cursorIndex = ref<number | null>(null)

// 选区统计状态
const selectionStats = ref<import('./types').SelectionStats | null>(null)

// 初始化协议
parser.setProtocol(protocol.value)

// ==================== 意外断连自动重连 ====================
const isAutoReconnecting = ref(false)
const AUTO_RECONNECT_INTERVAL_MS = 2000
let autoReconnectTimer: ReturnType<typeof setTimeout> | null = null
let autoReconnectGeneration = 0
let autoReconnectInFlight = false
let isManualDisconnect = false

const clearAutoReconnectTimer = () => {
  if (autoReconnectTimer) {
    clearTimeout(autoReconnectTimer)
    autoReconnectTimer = null
  }
}

const finishAutoReconnect = () => {
  isAutoReconnecting.value = false
  clearAutoReconnectTimer()
}

const scheduleAutoReconnect = (delay: number) => {
  if (!isAutoReconnecting.value) return
  clearAutoReconnectTimer()
  autoReconnectTimer = setTimeout(() => {
    autoReconnectTimer = null
    void attemptAutoReconnect()
  }, delay)
}

const reconnectForType = async (type: ConnectionType): Promise<boolean> => {
  // 每次重连前重置解析器，避免从半帧开始解析
  parser.reset()
  switch (type) {
    case 'websocket': {
      const check = websocket.checkProtocolCompatibility(wsUrl.value)
      if (!check.compatible) return false
      return await websocket.connect(wsUrl.value)
    }
    case 'bluetooth':
      return await bluetooth.reconnect()
    default:
      return await serial.reconnect(baudRate.value)
  }
}

const attemptAutoReconnect = async () => {
  if (!isAutoReconnecting.value) return
  if (autoReconnectInFlight) {
    // 上一次尝试尚未结束（例如刚取消后又发生意外断连），稍后再试
    scheduleAutoReconnect(200)
    return
  }

  const type = connectionType.value
  const connection = currentConnection.value
  const generation = autoReconnectGeneration
  autoReconnectInFlight = true

  try {
    await reconnectForType(type)
  } catch {
    // 单次重连失败由下一轮定时尝试继续
  } finally {
    autoReconnectInFlight = false
  }

  // 用户取消自动重连 / 切换了连接方式：清理本次可能已经建立的连接
  if (generation !== autoReconnectGeneration || type !== connectionType.value) {
    if (connection.status.value === 'connecting' || connection.status.value === 'connected') {
      isManualDisconnect = true
      try {
        await connection.disconnect()
      } finally {
        isManualDisconnect = false
      }
    }
    return
  }

  if (connection.status.value === 'connected') {
    finishAutoReconnect()
    return
  }

  scheduleAutoReconnect(AUTO_RECONNECT_INTERVAL_MS)
}

const startAutoReconnect = () => {
  if (isAutoReconnecting.value) return
  autoReconnectGeneration++
  isAutoReconnecting.value = true
  // 断连期间没有数据，重新开始采样率统计，保留当前速率用于显示
  buffer.restartSampleRateMeasurement()
  scheduleAutoReconnect(500)
}

const cancelAutoReconnect = async () => {
  if (!isAutoReconnecting.value) return

  autoReconnectGeneration++
  isAutoReconnecting.value = false
  clearAutoReconnectTimer()

  // 取消后清理连接状态与错误信息，避免残留“连接错误”
  const connection = currentConnection.value
  isManualDisconnect = true
  try {
    await connection.disconnect()
  } finally {
    isManualDisconnect = false
  }
}

const handleConnectionStatusChange = (
  type: ConnectionType,
  newStatus: ConnectionStatus,
  oldStatus: ConnectionStatus
) => {
  // 只处理当前连接方式的状态变化
  if (type !== connectionType.value) return

  if (newStatus === 'connected') {
    // 自动重连期间由 attemptAutoReconnect 结束状态，这里只处理非尝试期间的连接成功
    if (isAutoReconnecting.value && !autoReconnectInFlight) {
      finishAutoReconnect()
    }
    return
  }

  // 只有“从已连接变为断开/错误”才视为意外断连；用户主动断开由 isManualDisconnect 排除
  if (oldStatus === 'connected' && !isManualDisconnect) {
    startAutoReconnect()
  }
}

watch(() => serial.status.value, (newStatus, oldStatus) => {
  handleConnectionStatusChange('serial', newStatus, oldStatus)
}, { flush: 'sync' })

watch(() => websocket.status.value, (newStatus, oldStatus) => {
  handleConnectionStatusChange('websocket', newStatus, oldStatus)
}, { flush: 'sync' })

watch(() => bluetooth.status.value, (newStatus, oldStatus) => {
  handleConnectionStatusChange('bluetooth', newStatus, oldStatus)
}, { flush: 'sync' })

// 切换连接方式时取消自动重连
watch(connectionType, () => {
  if (isAutoReconnecting.value) {
    autoReconnectGeneration++
    isAutoReconnecting.value = false
    clearAutoReconnectTimer()
  }
}, { flush: 'sync' })

// 连接串口时的波特率
const handleConnect = async (forceSelect: boolean = false) => {
  const conn = currentConnection.value
  if (conn.status.value === 'connected') {
    // 用户主动断开：不要触发自动重连
    isManualDisconnect = true
    try {
      await conn.disconnect()
      // 只重置parser状态，不清空数据buffer
      parser.reset()
    } finally {
      isManualDisconnect = false
    }
  } else {
    // 连接前重置协议解析器，避免残留数据导致解析错误
    parser.reset()
    if (connectionType.value === 'websocket') {
      // 在连接 WebSocket 之前检查协议兼容性
      const checkResult = websocket.checkProtocolCompatibility(wsUrl.value)
      if (!checkResult.compatible) {
        // 显示警告对话框
        alert(checkResult.reason || 'WebSocket 协议不兼容')
        return
      }
      await websocket.connect(wsUrl.value)
    } else if (connectionType.value === 'bluetooth') {
      await bluetooth.connect({
        serviceUUID: btServiceUUID.value,
        characteristicUUID: btCharacteristicUUID.value
      })
    } else {
      // 串口连接
      if (forceSelect) {
        // 强制选择：重置端口缓存，确保弹窗选择
        serial.resetPort()
      }
      // autoConnect = !isFirstSerialConnection：非首次连接时尝试自动连接
      const result = await serial.connect(baudRate.value, forceSelect, !isFirstSerialConnection.value)
      if (result.success) {
        // 如果是用户手动选择的串口（弹窗选择），标记为非首次连接
        if (result.isUserSelected) {
          isFirstSerialConnection.value = false
        }
      }
    }
  }
}

// 数据回调
const handleData = (data: Uint8Array) => {
  if (!isRunning.value) return
  parser.processData(data)
}

// 串口数据回调
serial.onData(handleData)

// WebSocket 数据回调
websocket.onData(handleData)

// 蓝牙数据回调
bluetooth.onData(handleData)

// 协议帧批量回调（高性能）
parser.onFramesBatch((frames) => {
  if (!isRunning.value) return
  buffer.addFrames(frames)
  // 根据缓冲区使用率动态调整批量策略
  const usage = buffer.totalPoints.value / buffer.bufferSize.value
  parser.setBufferUsage(usage)
})

// 当通道数变化时更新配置
watch(() => parser.channelCount.value, (count) => {
  if (count > 0) {
    channelConfig.ensureChannels(count)
  }
})

// 监听缓冲区使用率变化，动态调整批量策略
watch(() => buffer.totalPoints.value, (totalPoints) => {
  const usage = totalPoints / buffer.bufferSize.value
  parser.setBufferUsage(usage)
})

// 保存配置（使用防抖避免频繁写入 localStorage）
let saveConfigTimer: ReturnType<typeof setTimeout> | null = null
watch([() => baudRate.value, () => bufferSize.value, () => protocol.value, () => connectionType.value, () => wsUrl.value, () => btServiceUUID.value, () => btCharacteristicUUID.value, () => channelConfig.channels.value, () => sampleRateOverride.value, () => isDark.value, () => isFirstSerialConnection.value], () => {
  // 清除之前的定时器
  if (saveConfigTimer) {
    clearTimeout(saveConfigTimer)
  }

  // 延迟500ms保存，避免频繁写入
  saveConfigTimer = setTimeout(() => {
    const config: AppConfig = {
      baudRate: baudRate.value,
      bufferSize: bufferSize.value,
      protocol: protocol.value,
      connectionType: connectionType.value,
      wsUrl: wsUrl.value,
      btServiceUUID: btServiceUUID.value,
      btCharacteristicUUID: btCharacteristicUUID.value,
      channels: channelConfig.channels.value,
      sampleRateOverride: sampleRateOverride.value,
      isDark: isDark.value,
      isFirstSerialConnection: isFirstSerialConnection.value
    }
    saveConfig(config)
  }, 500)
}, { deep: true })

// 协议变化时更新解析器
watch(protocol, (newProtocol) => {
  parser.setProtocol(newProtocol)
})

// 缓冲区大小变化
watch(bufferSize, (size) => {
  buffer.setBufferSize(size)
})

// 开始 / 停止数据采集
const handleToggleRunning = () => {
  if (isRunning.value) {
    isRunning.value = false
    return
  }

  // 开始时清除旧数据，保证新一轮采集从零开始
  buffer.clear()
  parser.fullReset()
  cursorValues.value = null
  cursorIndex.value = null
  selectionStats.value = null
  isRunning.value = true
}

// 波形分析快照（打开分析弹窗时冻结当前通道数据）
interface AnalysisSnapshot {
  channel: ChannelConfig
  data: Float64Array
  sampleRate: number
}

const analysisSnapshot = ref<AnalysisSnapshot | null>(null)

const handleAnalyzeChannel = (channelId: number) => {
  const channel = channelConfig.channels.value.find(ch => ch.id === channelId)
  if (!channel) return

  const data = buffer.getChannelData(channelId, channel.coefficient)
  if (!data) {
    alert('该通道暂无有效数据')
    return
  }
  if (buffer.sampleRate.value <= 0) {
    alert('采样率未知，暂时无法进行波形分析')
    return
  }

  analysisSnapshot.value = {
    channel: { ...channel },
    data,
    sampleRate: buffer.sampleRate.value
  }
}

// 光标值变化
const handleCursorValues = (values: number[] | null, index: number | null) => {
  cursorValues.value = values
  cursorIndex.value = index
}

// 导出数据
const handleExport = () => {
  const rawChannels = buffer.exportData()
  if (rawChannels.length === 0) {
    alert('暂无数据可导出')
    return
  }

  const settings = exportSettings.value
  const filename = buildExportFileName(settings.fileName, settings.format)

  if (settings.format === 'json') {
    const config: AppConfig = {
      baudRate: baudRate.value,
      bufferSize: bufferSize.value,
      protocol: protocol.value,
      connectionType: connectionType.value,
      wsUrl: wsUrl.value,
      btServiceUUID: btServiceUUID.value,
      btCharacteristicUUID: btCharacteristicUUID.value,
      channels: channelConfig.channels.value,
      sampleRateOverride: sampleRateOverride.value,
      isFirstSerialConnection: isFirstSerialConnection.value
    }

    const exportData: ExportData = {
      ...(settings.includeConfig ? { config } : {}),
      channels: rawChannels,
      sampleRate: buffer.sampleRate.value,
      exportTime: new Date().toISOString()
    }
    downloadJson(exportData, filename)
    return
  }

  // CSV：应用通道系数，使输出与图表显示一致
  const coefficients = channelConfig.getCoefficients()
  const columns = rawChannels.map((column, index) => {
    const coefficient = coefficients[index] ?? 1
    return column.map(value => value * coefficient)
  })
  const headers = rawChannels.map((_, index) => {
    const channel = channelConfig.channels.value[index]
    const name = channel?.name || `通道 ${index + 1}`
    return channel?.unit ? `${name} (${channel.unit})` : name
  })
  const csv = buildCsv(
    headers,
    columns,
    buffer.sampleRate.value,
    settings.includeTimeColumn,
    settings.precision
  )
  // 加 BOM，避免 Excel 打开中文表头乱码
  downloadText('﻿' + csv, filename, 'text/csv;charset=utf-8')
}

// 导入数据
const handleImport = async () => {
  const input = document.createElement('input')
  input.type = 'file'
  input.accept = '.json'
  input.onchange = async (e) => {
    const file = (e.target as HTMLInputElement).files?.[0]
    if (!file) return

    try {
      console.log('开始导入文件:', file.name)
      const data = await readJsonFile<ExportData>(file)
      console.log('解析后的数据:', data)

      // 导入文件自带采样率，切换到自动模式以使用文件中的数值
      sampleRateOverride.value = null
      buffer.setSampleRateOverride(null)

      if (data.config) {
        console.log('导入配置:', data.config)
        baudRate.value = data.config.baudRate
        bufferSize.value = data.config.bufferSize
        // 导入时保留当前的 isFirstSerialConnection 状态，不跟随配置文件
        // isFirstSerialConnection.value = data.config.isFirstSerialConnection ?? true
        if (data.config.channels) {
          channelConfig.loadChannels(data.config.channels)
        }
      }

      // 导入通道数据
      if (data.channels && data.channels.length > 0) {
        console.log('通道数据长度:', data.channels.length)
        console.log('第一个通道数据点数:', data.channels[0]?.length)
        console.log('采样率:', data.sampleRate)
        const channelCount = data.channels.length
        parser.setChannelCount(channelCount)
        channelConfig.ensureChannels(channelCount)
        buffer.importChannels(data.channels, channelCount, data.sampleRate)
        console.log('导入完成，总数据点:', buffer.totalPoints.value)
        alert('导入成功！共导入 ' + buffer.totalPoints.value + ' 个数据点')
      } else {
        console.error('没有找到通道数据')
        alert('导入失败：文件中没有找到通道数据，请确保导出了正确的文件格式')
      }
    } catch (error) {
      console.error('导入失败:', error)
      alert('导入失败: ' + (error as Error).message)
    }
  }
  input.click()
}

// 提供给子组件
provide('serial', serial)
provide('parser', parser)
provide('buffer', buffer)
provide('channelConfig', channelConfig)

// 清理
onUnmounted(() => {
  isManualDisconnect = true
  autoReconnectGeneration++
  isAutoReconnecting.value = false
  clearAutoReconnectTimer()
  serial.disconnect()
  websocket.disconnect()
  bluetooth.disconnect()
})
</script>

<template>
  <div :class="['h-screen flex flex-col', isDark ? 'bg-gray-900' : 'bg-white']">
    <!-- 顶部导航栏 -->
    <HeaderBar
      :status="currentConnection.status.value"
      :is-supported="connectionType === 'websocket' || (connectionType === 'bluetooth' ? bluetooth.isSupported() : serial.isSupported())"
      :connection-type="connectionType"
      :ws-url="wsUrl"
      :bt-service-u-u-i-d="btServiceUUID"
      :bt-characteristic-u-u-i-d="btCharacteristicUUID"
      :baud-rate="baudRate"
      :is-dark="isDark"
      :is-running="isRunning"
      :is-auto-reconnecting="isAutoReconnecting"
      :export-settings="exportSettings"
      :has-data="buffer.totalPoints.value > 0"
      :has-connected-before="!isFirstSerialConnection"
      @connect="handleConnect()"
      @connect:force-select="handleConnect(true)"
      @cancel-auto-reconnect="cancelAutoReconnect"
      @toggle-running="handleToggleRunning"
      @export="handleExport"
      @import="handleImport"
      @toggle-theme="toggleTheme"
      @update:export-settings="exportSettings = $event"
      @update:connection-type="connectionType = $event"
      @update:ws-url="wsUrl = $event"
      @update:bt-service-u-u-i-d="btServiceUUID = $event"
      @update:bt-characteristic-u-u-i-d="btCharacteristicUUID = $event"
      @update:baud-rate="baudRate = $event"
    />

    <!-- 主内容区 -->
    <div class="flex-1 flex overflow-hidden">
      <!-- 左侧面板 -->
      <SidePanel
        v-model:buffer-size="bufferSize"
        v-model:protocol="protocol"
        :channels="channelConfig.channels.value"
        :channel-count="parser.channelCount.value"
        :cursor-values="cursorValues"
        :cursor-index="cursorIndex"
        :sample-rate-override="sampleRateOverride"
        :effective-sample-rate="buffer.sampleRate.value"
        :get-channel-stats="(id: number) => buffer.getChannelStats(id, channelConfig.channels.value[id]?.coefficient ?? 1)"
        :is-dark="isDark"
        @update-channel="channelConfig.updateChannel"
        @toggle-visibility="channelConfig.toggleVisibility"
        @analyze-channel="handleAnalyzeChannel"
        @update:sample-rate-override="sampleRateOverride = $event"
      />

      <!-- 图表区域 -->
      <div class="flex-1 min-w-0 p-4">
        <OscilloscopeChart
          :channels="channelConfig.channels.value"
          :channel-count="parser.channelCount.value"
          :sample-rate="buffer.sampleRate.value"
          :total-points="buffer.totalPoints.value"
          :get-chart-data="() => buffer.getChartData(parser.channelCount.value, channelConfig.getCoefficients())"
          :get-full-chart-data="() => buffer.getFullChartData(parser.channelCount.value, channelConfig.getCoefficients())"
          :get-minimap-data="() => buffer.getMinimapData(parser.channelCount.value, channelConfig.getCoefficients())"
          :dropped-count="buffer.droppedCount.value"
          :is-dark="isDark"
          @selection-change="selectionStats = $event"
          @cursor-values="handleCursorValues"
        >
          <!-- 选区统计面板插槽 -->
          <template #stats-panel="{ stats, resetZoom }">
            <SelectionStatsPanel
              v-if="stats"
              :stats="stats"
              :channels="channelConfig.channels.value"
              :is-dark="isDark"
              @close="resetZoom"
            />
          </template>
        </OscilloscopeChart>
      </div>
    </div>

    <!-- 状态栏 -->
    <StatusBar
      :status="currentConnection.status.value"
      :error-message="currentConnection.errorMessage.value"
      :sample-rate="buffer.sampleRate.value"
      :total-points="buffer.totalPoints.value"
      :frame-count="parser.frameCount.value"
      :channel-count="parser.channelCount.value"
      :buffer-size="bufferSize"
      :is-auto-reconnecting="isAutoReconnecting"
      :is-dark="isDark"
    />

    <!-- 波形分析弹窗 -->
    <ChannelAnalysisModal
      v-if="analysisSnapshot"
      :channel="analysisSnapshot.channel"
      :data="analysisSnapshot.data"
      :sample-rate="analysisSnapshot.sampleRate"
      :is-dark="isDark"
      @close="analysisSnapshot = null"
    />
  </div>
</template>
