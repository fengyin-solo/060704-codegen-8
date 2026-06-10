<script setup lang="ts">
import { computed } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import type { User } from '@/types'
import { useDiaryStore } from '@/stores/diary'

interface NavItem {
  path: string
  label: string
  icon: string
  badge?: number
  critical?: boolean
}

interface Props {
  isLoggedIn: boolean
  isVisiting: boolean
  currentUser: User | null
  visitingUser: User | null
}

const props = defineProps<Props>()
const emit = defineEmits<{
  logout: []
  'stop-visiting': []
}>()

const router = useRouter()
const route = useRoute()
const diaryStore = useDiaryStore()

const warningCount = computed(() => diaryStore.decayWarningStats.total)
const criticalWarningCount = computed(() => diaryStore.decayWarningStats.critical)

const navItems = computed<NavItem[]>(() => {
  const items: NavItem[] = [
    { path: '/', label: '日记墙', icon: '📒' },
    { path: '/gallery', label: '展陈馆', icon: '🏛️' }
  ]
  
  if (props.isLoggedIn && !props.isVisiting) {
    items.push(
      { path: '/warning', label: '预警中心', icon: '🚨', badge: warningCount.value, critical: criticalWarningCount.value > 0 },
      { path: '/inventory', label: '道具仓库', icon: '🎒' },
      { path: '/archive', label: '旧档案馆', icon: '📜' },
      { path: '/visit', label: '串门', icon: '🚪' },
      { path: '/user', label: '用户中心', icon: '👤' }
    )
  }
  
  return items
})

function isActive(path: string): boolean {
  if (path === '/') {
    return route.path === '/' || route.path.startsWith('/visit/')
  }
  if (path === '/gallery') {
    return route.path === '/gallery'
  }
  if (path === '/warning') {
    return route.path === '/warning'
  }
  return route.path === path
}

function navigate(path: string) {
  router.push(path)
}
</script>

<template>
  <nav class="border-b border-gray-800 bg-diary-bg/95 backdrop-blur-sm sticky top-0 z-40">
    <div class="container mx-auto px-4">
      <div class="flex items-center justify-between h-16">
        <div class="flex items-center gap-2">
          <span class="text-2xl">📓</span>
          <h1 
            class="font-vt323 text-2xl text-diary-fresh glow-text cursor-pointer"
            @click="navigate('/')"
          >
            故障日记
          </h1>
        </div>
        
        <div v-if="isVisiting && visitingUser" class="flex items-center gap-4">
          <div class="text-diary-frozen font-vt323 text-lg">
            正在访问: <span class="glow-text">{{ visitingUser.name }}</span> 的墙
          </div>
          <button 
            class="btn-pixel text-diary-frozen border-diary-frozen"
            @click="emit('stop-visiting')"
          >
            离开
          </button>
        </div>
        
        <div v-else class="flex items-center gap-6">
          <div class="flex items-center gap-2">
            <button
              v-for="item in navItems"
              :key="item.path"
              class="relative px-3 py-1 font-vt323 text-lg transition-all"
              :class="[
                isActive(item.path) 
                  ? 'text-diary-fresh glow-text' 
                  : 'text-gray-400 hover:text-diary-fresh'
              ]"
              @click="navigate(item.path)"
            >
              <span class="mr-1">{{ item.icon }}</span>
              {{ item.label }}
              <span 
                v-if="item.badge && item.badge > 0"
                class="absolute -top-1 -right-1 min-w-[18px] h-[18px] flex items-center justify-center rounded-full text-xs font-bold px-1"
                :class="item.critical ? 'bg-red-500 text-white animate-pulse' : 'bg-diary-fresh text-gray-900'"
              >
                {{ item.badge > 99 ? '99+' : item.badge }}
              </span>
            </button>
          </div>
          
          <div v-if="isLoggedIn && currentUser" class="flex items-center gap-3">
            <span class="font-vt323 text-gray-300">
              {{ currentUser.name }}
            </span>
            <button 
              class="btn-pixel text-gray-400 border-gray-600 text-sm"
              @click="emit('logout')"
            >
              登出
            </button>
          </div>
        </div>
      </div>
    </div>
  </nav>
</template>
