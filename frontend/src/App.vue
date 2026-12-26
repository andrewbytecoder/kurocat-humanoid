<script setup>
import { computed, ref } from 'vue'

const moods = [
  { name: '专注', icon: 'mdi-head-lightbulb-outline', accent: '#73a8ff' },
  { name: '开心', icon: 'mdi-emoticon-happy-outline', accent: '#ff86af' },
  { name: '休息', icon: 'mdi-sleep', accent: '#b39ddb' },
]

const moodIndex = ref(1)
const mood = computed(() => moods[moodIndex.value])
const action = ref('idle')
const isPanelOpen = ref(true)

function setMood(index) {
  moodIndex.value = index
  action.value = moods[index].name === '休息' ? 'sleep' : 'idle'
  window.setTimeout(() => { action.value = 'idle' }, 1300)
}

function wave() {
  action.value = 'wave'
  window.setTimeout(() => { action.value = 'idle' }, 1600)
}
</script>

<template>
  <main class="pet-shell" :style="{ '--mood-accent': mood.accent }">
    <div class="drag-zone" aria-label="拖动窗口"></div>

    <v-btn class="panel-toggle" icon size="34" variant="text" @click="isPanelOpen = !isPanelOpen">
      <v-icon>{{ isPanelOpen ? 'mdi-chevron-right' : 'mdi-chevron-left' }}</v-icon>
    </v-btn>

    <section class="stage" :class="`action-${action}`">
      <div class="orbit orbit-one"></div>
      <div class="orbit orbit-two"></div>
      <div class="shadow"></div>

      <svg class="humanoid" viewBox="0 0 260 430" role="img" aria-label="人形桌面伙伴">
        <defs>
          <linearGradient id="hair" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#e9ecf7" />
            <stop offset=".48" stop-color="#bfc7da" />
            <stop offset="1" stop-color="#7d879d" />
          </linearGradient>
          <linearGradient id="jacket" x1=".2" y1="0" x2=".8" y2="1">
            <stop offset="0" stop-color="#dce7ff" />
            <stop offset=".55" stop-color="#8aaedc" />
            <stop offset="1" stop-color="#536d94" />
          </linearGradient>
          <linearGradient id="skin" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0" stop-color="#fff1df" />
            <stop offset="1" stop-color="#dcae91" />
          </linearGradient>
        </defs>

        <g class="arm arm-left">
          <path d="M91 166 C65 181 57 215 66 256 L85 251 C84 216 95 193 111 180Z" fill="url(#jacket)" stroke="#657895" stroke-width="2"/>
          <circle cx="69" cy="258" r="15" fill="url(#skin)" stroke="#c99e86" stroke-width="2"/>
        </g>
        <g class="arm arm-right">
          <path d="M169 166 C194 177 205 211 199 252 L178 249 C179 215 169 192 149 180Z" fill="url(#jacket)" stroke="#657895" stroke-width="2"/>
          <circle cx="196" cy="254" r="15" fill="url(#skin)" stroke="#c99e86" stroke-width="2"/>
        </g>

        <path d="M92 158 C108 145 152 145 168 158 L176 278 C158 297 102 297 84 278Z" fill="url(#jacket)" stroke="#657895" stroke-width="3"/>
        <path d="M124 181 L130 273" stroke="#eef4ff" stroke-width="3" opacity=".7"/>
        <circle cx="130" cy="214" r="4" fill="#eef4ff"/>
        <circle cx="130" cy="248" r="4" fill="#eef4ff"/>

        <path d="M106 284 L123 286 L119 354 L91 354Z" fill="#3f526f"/>
        <path d="M137 286 L154 284 L169 354 L141 354Z" fill="#3f526f"/>
        <path d="M91 348 C100 344 112 348 119 354 L119 378 L83 378 C80 362 82 354 91 348Z" fill="#2a3850"/>
        <path d="M141 354 C148 348 160 344 169 348 C178 354 180 362 177 378 L141 378Z" fill="#2a3850"/>

        <ellipse cx="130" cy="153" rx="31" ry="24" fill="#d9aa91"/>
        <ellipse cx="130" cy="104" rx="51" ry="58" fill="url(#skin)" stroke="#d0a48d" stroke-width="3"/>
        <path d="M79 101 C79 51 102 35 132 35 C166 35 184 57 181 99 C164 84 155 62 151 51 C128 67 102 75 79 101Z" fill="url(#hair)" stroke="#8792a7" stroke-width="3"/>
        <path d="M82 88 C70 112 77 139 94 151 C83 128 86 108 99 89Z" fill="#aab3c4"/>
        <path d="M178 88 C190 112 183 139 166 151 C177 128 174 108 161 89Z" fill="#aab3c4"/>

        <g class="face">
          <ellipse cx="111" cy="105" rx="6" ry="8" fill="#5b6680"/>
          <ellipse cx="149" cy="105" rx="6" ry="8" fill="#5b6680"/>
          <circle cx="109" cy="102" r="2" fill="#fff"/>
          <circle cx="147" cy="102" r="2" fill="#fff"/>
          <path d="M121 126 C126 130 134 130 139 126" fill="none" stroke="#a06f70" stroke-width="3" stroke-linecap="round"/>
        </g>
        <path d="M98 133 C105 139 115 141 126 139" fill="none" stroke="#e8a1ad" stroke-width="2" opacity=".5"/>
        <path d="M134 139 C145 141 155 139 162 133" fill="none" stroke="#e8a1ad" stroke-width="2" opacity=".5"/>
      </svg>
    </section>

    <transition name="panel">
      <aside v-if="isPanelOpen" class="control-panel">
        <div class="panel-head">
          <div>
            <p class="eyebrow">DESKTOP PARTNER</p>
            <h1>亞</h1>
          </div>
          <v-chip size="small" label variant="tonal" color="white">在线</v-chip>
        </div>

        <p class="status-text">{{ mood.name === '休息' ? '正在安静充电' : mood.name === '开心' ? '今天也有好心情' : '正在陪你工作' }}</p>

        <div class="mood-row" aria-label="切换心情">
          <v-btn
            v-for="(item, index) in moods"
            :key="item.name"
            :icon="item.icon"
            :active="moodIndex === index"
            size="42"
            variant="tonal"
            @click="setMood(index)"
          />
        </div>

        <v-btn class="wave-button" block rounded="lg" prepend-icon="mdi-hand-wave" @click="wave">
          和亚打招呼
        </v-btn>
      </aside>
    </transition>
  </main>
</template>
