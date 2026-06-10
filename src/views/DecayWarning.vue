<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useDiaryStore } from '@/stores/diary'
import { useInventoryStore } from '@/stores/inventory'
import { STATE_NAMES, STATE_COLORS } from '@/types'
import type { DecayWarning } from '@/types'
import { pluginLoader } from '@/engine/PluginLoader'
import { globalTimeline } from '@/engine/Timeline'
import { renderPipeline } from '@/engine/RenderPipeline'

const router = useRouter()
const diaryStore = useDiaryStore()
const inventoryStore = useInventoryStore()

const selectedIds = ref<Set<string>>(new Set())
const filterUrgency = ref<'all' | 'critical' | 'warning' | 'info'>('all')
const showBatchConfirm = ref(false)
const batchAction = ref<'freeze' | 'repair' | 'time_crystal' | null>(null)
const processing = ref(false)
const resultMessage = ref('')

const warnings = computed(() => diaryStore.decayWarnings)
const stats = computed(() => diaryStore.decayWarningStats)

const filteredWarnings = computed(() => {
  if (filterUrgency.value === 'all') {
    return warnings.value
  }
  return warnings.value.filter(w => w.urgency === filterUrgency.value)
})

const groupedWarnings = computed(() => {
  return {
    critical: warnings.value.filter(w => w.urgency === 'critical'),
    warning: warnings.value.filter(w => w.urgency === 'warning'),
    info: warnings.value.filter(w => w.urgency === 'info')
  }
})

const selectedWarnings = computed(() => {
  return warnings.value.filter(w => selectedIds.value.has(w.diary.id))
})

const allSelected = computed(() => {
  return filteredWarnings.value.length > 0 && 
         filteredWarnings.value.every(w => selectedIds.value.has(w.diary.id))
})

const urgencyConfig = {
  critical: {
    label: '紧急',
    color: '#ff0040',
    bgColor: 'bg-red-500/20',
    borderColor: 'border-red-500',
    icon: '🚨',
    description: '即将进入下一状态，需要立即处理'
  },
  warning: {
    label: '警告',
    color: '#ff6b35',
    bgColor: 'bg-orange-500/20',
    borderColor: 'border-orange-500',
    icon: '⚠️',
    description: '已过半，建议尽快处理'
  },
  info: {
    label: '提示',
    color: '#60a5fa',
    bgColor: 'bg-blue-500/20',
    borderColor: 'border-blue-500',
    icon: 'ℹ️',
    description: '开始接近下一状态，可以提前安排'
  }
}

const actionConfig = {
  freeze: {
    label: '冻结',
    icon: '❄️',
    description: '暂停腐烂进程',
    itemId: null
  },
  repair: {
    label: '修复',
    icon: '🧵',
    description: '回退一个状态阶段',
    itemId: 'repairPatch_common'
  },
  time_crystal: {
    label: '时间水晶',
    icon: '💎',
    description: '延后创建时间，减少流逝',
    itemId: 'timeCrystal_common'
  }
}

function getDiaryType(diary: any) {
  return pluginLoader.getDiaryType(diary.type)
}

function getUrgencyConfig(urgency: string) {
  return urgencyConfig[urgency as keyof typeof urgencyConfig]
}

function getActionConfig(action: string) {
  return actionConfig[action as keyof typeof actionConfig]
}

function toggleSelect(diaryId: string) {
  if (selectedIds.value.has(diaryId)) {
    selectedIds.value.delete(diaryId)
  } else {
    selectedIds.value.add(diaryId)
  }
}

function toggleSelectAll() {
  if (allSelected.value) {
    filteredWarnings.value.forEach(w => selectedIds.value.delete(w.diary.id))
  } else {
    filteredWarnings.value.forEach(w => selectedIds.value.add(w.diary.id))
  }
}

function openBatchConfirm(action: 'freeze' | 'repair' | 'time_crystal') {
  if (selectedIds.value.size === 0) return
  batchAction.value = action
  showBatchConfirm.value = true
}

function closeBatchConfirm() {
  showBatchConfirm.value = false
  batchAction.value = null
  resultMessage.value = ''
}

function getItemCount(itemId: string | null): number {
  if (!itemId) return Infinity
  return inventoryStore.getItemCount(itemId)
}

function canPerformAction(action: 'freeze' | 'repair' | 'time_crystal'): boolean {
  const config = getActionConfig(action)
  if (!config.itemId) return true
  return getItemCount(config.itemId) >= selectedIds.value.size
}

async function executeBatchAction() {
  if (!batchAction.value || selectedIds.value.size === 0) return
  
  processing.value = true
  const ids = Array.from(selectedIds.value)
  let successCount = 0
  let failCount = 0
  
  try {
    for (const id of ids) {
      const success = await executeAction(id, batchAction.value)
      if (success) {
        successCount++
        selectedIds.value.delete(id)
      } else {
        failCount++
      }
    }
    
    resultMessage.value = `处理完成：成功 ${successCount} 篇，失败 ${failCount} 篇`
  } catch (e) {
    resultMessage.value = '处理过程中发生错误'
  } finally {
    processing.value = false
  }
}

async function executeAction(diaryId: string, action: 'freeze' | 'repair' | 'time_crystal'): Promise<boolean> {
  const config = getActionConfig(action)
  
  if (action === 'freeze') {
    diaryStore.toggleFreeze(diaryId)
    return true
  }
  
  if (config.itemId) {
    return inventoryStore.useItem(config.itemId, diaryId)
  }
  
  return false
}

function goToDetail(diaryId: string) {
  router.push(`/diary/${diaryId}`)
}

function renderCanvas(canvas: HTMLCanvasElement | null, warning: DecayWarning) {
  if (!canvas) return
  
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  
  const diaryType = getDiaryType(warning.diary)
  const decayRate = diaryType?.decayRate || 1
  
  renderPipeline.render(warning.diary, ctx, undefined, decayRate)
}

function formatTime(time: number): string {
  if (time < 100) {
    return `~${Math.floor(time)}`
  }
  return `~${Math.floor(time / 10) * 10}`
}

function getProgressColor(progress: number): string {
  if (progress >= 0.8) return '#ff0040'
  if (progress >= 0.5) return '#ff6b35'
  return '#60a5fa'
}

onMounted(() => {
  const userStore = useDiaryStore()
  if (!userStore) return
})
</script>

<template>
  <div class="space-y-6">
    <div class="flex items-center justify-between">
      <div>
        <h1 class="font-vt323 text-3xl text-diary-fresh glow-text mb-1">
          🚨 腐烂预警中心
        </h1>
        <p class="text-gray-400 font-vt323">
          集中查看即将进入下一状态的日记，一键安排处理
        </p>
      </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
      <div class="bg-gray-800/50 border-2 border-gray-700 rounded-lg p-4">
        <div class="flex items-center gap-3">
          <span class="text-3xl">📊</span>
          <div>
            <p class="text-gray-400 font-vt323 text-sm">总计预警</p>
            <p class="font-vt323 text-2xl text-white">{{ stats.total }}</p>
          </div>
        </div>
      </div>
      <div class="bg-red-500/10 border-2 border-red-500/50 rounded-lg p-4">
        <div class="flex items-center gap-3">
          <span class="text-3xl">🚨</span>
          <div>
            <p class="text-red-400 font-vt323 text-sm">紧急</p>
            <p class="font-vt323 text-2xl text-red-400">{{ stats.critical }}</p>
          </div>
        </div>
      </div>
      <div class="bg-orange-500/10 border-2 border-orange-500/50 rounded-lg p-4">
        <div class="flex items-center gap-3">
          <span class="text-3xl">⚠️</span>
          <div>
            <p class="text-orange-400 font-vt323 text-sm">警告</p>
            <p class="font-vt323 text-2xl text-orange-400">{{ stats.warning }}</p>
          </div>
        </div>
      </div>
      <div class="bg-blue-500/10 border-2 border-blue-500/50 rounded-lg p-4">
        <div class="flex items-center gap-3">
          <span class="text-3xl">ℹ️</span>
          <div>
            <p class="text-blue-400 font-vt323 text-sm">提示</p>
            <p class="font-vt323 text-2xl text-blue-400">{{ stats.info }}</p>
          </div>
        </div>
      </div>
    </div>

    <div v-if="warnings.length === 0" class="text-center py-16">
      <div class="text-6xl mb-4">✅</div>
      <p class="text-gray-500 font-vt323 text-xl">
        目前没有需要处理的预警
      </p>
      <p class="text-gray-600 font-vt323 mt-2">
        所有日记状态良好
      </p>
    </div>

    <template v-else>
      <div class="flex flex-wrap items-center justify-between gap-4">
        <div class="flex flex-wrap gap-2">
          <button
            v-for="(label, value) in { all: '全部', critical: '紧急', warning: '警告', info: '提示' }"
            :key="value"
            class="px-3 py-1 rounded font-vt323 text-sm transition-all border-2"
            :class="[
              filterUrgency === value 
                ? 'bg-diary-fresh/20 border-diary-fresh text-diary-fresh' 
                : 'bg-gray-800/50 border-gray-700 text-gray-400 hover:border-gray-500'
            ]"
            @click="filterUrgency = value as any"
          >
            {{ label }} ({{ value === 'all' ? stats.total : stats[value as keyof typeof stats] }})
          </button>
        </div>

        <div class="flex items-center gap-3">
          <label class="flex items-center gap-2 cursor-pointer">
            <input 
              type="checkbox" 
              :checked="allSelected"
              @change="toggleSelectAll"
              class="w-4 h-4 rounded"
            />
            <span class="font-vt323 text-gray-400 text-sm">全选当前</span>
          </label>
          
          <span class="font-vt323 text-gray-500 text-sm">
            已选 {{ selectedIds.size }} 篇
          </span>
        </div>
      </div>

      <div v-if="selectedIds.size > 0" class="bg-gray-800/80 border-2 border-diary-fresh rounded-lg p-4">
        <div class="flex flex-wrap items-center justify-between gap-4">
          <div>
            <p class="font-vt323 text-diary-fresh">
              已选择 {{ selectedIds.size }} 篇日记
            </p>
            <p class="text-gray-500 font-vt323 text-sm">
              选择一个操作批量处理
            </p>
          </div>
          
          <div class="flex flex-wrap gap-2">
            <button
              class="btn-pixel text-diary-frozen border-diary-frozen"
              :class="{ 'opacity-50 cursor-not-allowed': !canPerformAction('freeze') }"
              :disabled="!canPerformAction('freeze')"
              @click="openBatchConfirm('freeze')"
            >
              ❄️ 全部冻结
            </button>
            <button
              class="btn-pixel text-green-400 border-green-400"
              :class="{ 'opacity-50 cursor-not-allowed': !canPerformAction('repair') }"
              :disabled="!canPerformAction('repair')"
              @click="openBatchConfirm('repair')"
            >
              🧵 全部修复 ({{ getItemCount('repairPatch_common') }})
            </button>
            <button
              class="btn-pixel text-blue-400 border-blue-400"
              :class="{ 'opacity-50 cursor-not-allowed': !canPerformAction('time_crystal') }"
              :disabled="!canPerformAction('time_crystal')"
              @click="openBatchConfirm('time_crystal')"
            >
              💎 全部时间水晶 ({{ getItemCount('timeCrystal_common') }})
            </button>
          </div>
        </div>
      </div>

      <div class="ascii-divider">
        ----------------------------------------------------------------
      </div>

      <div class="space-y-8">
        <template v-for="(group, urgency) in groupedWarnings" :key="urgency">
          <div v-if="group.length > 0 && (filterUrgency === 'all' || filterUrgency === urgency)">
            <div class="flex items-center gap-2 mb-4">
              <span class="text-2xl">{{ getUrgencyConfig(urgency).icon }}</span>
              <h2 
                class="font-vt323 text-xl"
                :style="{ color: getUrgencyConfig(urgency).color }"
              >
                {{ getUrgencyConfig(urgency).label }} ({{ group.length }})
              </h2>
              <span class="text-gray-500 font-vt323 text-sm">
                {{ getUrgencyConfig(urgency).description }}
              </span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
              <div 
                v-for="warning in group" 
                :key="warning.diary.id"
                class="relative bg-gray-800/50 rounded-lg border-2 transition-all hover:scale-[1.01]"
                :class="[
                  getUrgencyConfig(warning.urgency).borderColor,
                  { 'ring-2 ring-diary-fresh': selectedIds.has(warning.diary.id) }
                ]"
              >
                <div class="absolute top-3 left-3 z-10">
                  <input 
                    type="checkbox" 
                    :checked="selectedIds.has(warning.diary.id)"
                    @change="toggleSelect(warning.diary.id)"
                    class="w-5 h-5 rounded cursor-pointer"
                  />
                </div>

                <div class="p-4">
                  <div class="flex gap-4">
                    <div 
                      class="flex-shrink-0 cursor-pointer"
                      @click="goToDetail(warning.diary.id)"
                    >
                      <canvas 
                        :ref="(el) => renderCanvas(el as HTMLCanvasElement, warning)"
                        width="160"
                        height="100"
                        class="rounded border border-gray-700"
                      ></canvas>
                    </div>

                    <div class="flex-1 min-w-0">
                      <div class="flex items-start justify-between gap-2 mb-2">
                        <h3 
                          class="font-vt323 text-lg truncate cursor-pointer hover:text-diary-fresh transition-colors"
                          @click="goToDetail(warning.diary.id)"
                        >
                          {{ warning.diary.title }}
                        </h3>
                        <span 
                          class="state-indicator whitespace-nowrap flex-shrink-0"
                          :style="{ 
                            color: STATE_COLORS[warning.currentState], 
                            borderColor: STATE_COLORS[warning.currentState] 
                          }"
                        >
                          {{ STATE_NAMES[warning.currentState] }}
                        </span>
                      </div>

                      <div class="text-sm text-gray-500 font-vt323 mb-3">
                        {{ getDiaryType(warning.diary)?.name || '未知类型' }}
                      </div>

                      <div class="space-y-2">
                        <div class="flex items-center justify-between text-sm">
                          <span class="text-gray-400 font-vt323">
                            → {{ STATE_NAMES[warning.nextState] }}
                          </span>
                          <span 
                            class="font-vt323"
                            :style="{ color: getProgressColor(warning.progressToNext) }"
                          >
                            {{ Math.floor(warning.progressToNext * 100) }}%
                          </span>
                        </div>
                        
                        <div class="h-2 bg-gray-700 rounded-full overflow-hidden">
                          <div 
                            class="h-full rounded-full transition-all duration-500"
                            :style="{ 
                              width: `${warning.progressToNext * 100}%`,
                              backgroundColor: getProgressColor(warning.progressToNext)
                            }"
                          ></div>
                        </div>

                        <div class="flex items-center justify-between text-xs">
                          <span class="text-gray-500 font-vt323">
                            预计剩余: {{ formatTime(warning.timeToNext) }} 时间单位
                          </span>
                          <span 
                            class="font-vt323"
                            :class="{
                              'text-red-400': warning.recommendedAction === 'repair',
                              'text-orange-400': warning.recommendedAction === 'time_crystal',
                              'text-blue-400': warning.recommendedAction === 'freeze'
                            }"
                          >
                            建议: {{ getActionConfig(warning.recommendedAction).icon }} {{ getActionConfig(warning.recommendedAction).label }}
                          </span>
                        </div>
                      </div>

                      <div class="flex gap-2 mt-4">
                        <button
                          class="flex-1 btn-pixel text-diary-frozen border-diary-frozen text-xs"
                          @click="executeAction(warning.diary.id, 'freeze')"
                        >
                          ❄️ 冻结
                        </button>
                        <button
                          class="flex-1 btn-pixel text-green-400 border-green-400 text-xs"
                          :class="{ 'opacity-50': getItemCount('repairPatch_common') <= 0 }"
                          :disabled="getItemCount('repairPatch_common') <= 0"
                          @click="executeAction(warning.diary.id, 'repair')"
                        >
                          🧵 修复 ({{ getItemCount('repairPatch_common') }})
                        </button>
                        <button
                          class="flex-1 btn-pixel text-blue-400 border-blue-400 text-xs"
                          :class="{ 'opacity-50': getItemCount('timeCrystal_common') <= 0 }"
                          :disabled="getItemCount('timeCrystal_common') <= 0"
                          @click="executeAction(warning.diary.id, 'time_crystal')"
                        >
                          💎 水晶 ({{ getItemCount('timeCrystal_common') }})
                        </button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </template>
      </div>
    </template>

    <div v-if="showBatchConfirm" class="fixed inset-0 bg-black/80 z-50 flex items-center justify-center p-4" @click.self="closeBatchConfirm">
      <div class="bg-gray-900 rounded-lg border-2 border-diary-fresh w-full max-w-md" @click.stop>
        <div class="p-6">
          <h3 class="font-vt323 text-xl text-diary-fresh mb-4">
            {{ batchAction ? getActionConfig(batchAction).icon : '' }} 确认批量{{ batchAction ? getActionConfig(batchAction).label : '' }}
          </h3>
          
          <p class="text-gray-300 font-vt323 mb-4">
            确定要对选中的 <span class="text-diary-fresh">{{ selectedIds.size }}</span> 篇日记执行「{{ batchAction ? getActionConfig(batchAction).label : '' }}」操作吗？
          </p>
          
          <p v-if="batchAction && getActionConfig(batchAction).itemId" class="text-gray-400 font-vt323 text-sm mb-4">
            将消耗 {{ selectedIds.size }} 个 {{ getActionConfig(batchAction).label }}道具
            (当前库存: {{ getItemCount(getActionConfig(batchAction).itemId) }})
          </p>

          <p v-if="resultMessage" class="text-diary-fresh font-vt323 mb-4">
            {{ resultMessage }}
          </p>
          
          <div class="flex gap-3">
            <button
              v-if="!resultMessage"
              class="flex-1 btn-pixel text-gray-400 border-gray-600 text-sm"
              :disabled="processing"
              @click="closeBatchConfirm"
            >
              取消
            </button>
            <button
              v-if="!resultMessage"
              class="flex-1 btn-pixel text-diary-fresh border-diary-fresh text-sm"
              :disabled="processing || !canPerformAction(batchAction!)"
              @click="executeBatchAction"
            >
              {{ processing ? '处理中...' : '确认执行' }}
            </button>
            <button
              v-else
              class="flex-1 btn-pixel text-diary-fresh border-diary-fresh text-sm"
              @click="closeBatchConfirm"
            >
              关闭
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
