<template>
  <div class="step-header mb-3">
    <div class="d-flex justify-content-between align-items-center mb-2">
      <div class="d-flex align-items-center gap-3">
        <i class="bi bi-arrow-left-short back-icon fs-2" @click="$emit('back')"></i>
        
        <div class="d-flex flex-column justify-content-center">
          <h2 class="step-title m-0 lh-1">{{ title }}</h2>
          
          <p v-if="subtitle" class="step-subtitle text-muted m-0 mt-1 fs-6">{{ subtitle }}</p>
        </div>
      </div>
      
      <h4 class="step-step text-muted m-0">Step {{ step }}</h4>
    </div>

    <div v-if="progressPercent" class="progress mt-3" style="height: 6px;">
      <div
        class="progress-bar"
        role="progressbar"
        :style="{ width: progressPercent + '%' }"
      ></div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  title: { type: String, default: 'Create Travel Review' },
  subtitle: { type: String, default: '' },
  step: { type: [String, Number], default: '1/6' },
})

const progressPercent = computed(() => {
  const [current, total] = String(props.step).split('/').map(Number)
  if (!current || !total) return 0
  return Math.min(100, Math.round((current / total) * 100))
})
</script>

<style scoped>
.step-header {
  /* 하단 구분선 제거 (깔끔하게)하거나 연하게 유지 */
  /* border-bottom: 1px solid rgba(0, 0, 0, 0.05); */
  padding-bottom: 0.5rem;
}

.back-icon {
  cursor: pointer;
  color: #ff8c00; /* 오렌지 포인트 */
  transition: transform 0.2s ease;
  display: flex; /* 아이콘 수직 정렬 보정 */
  align-items: center;
}

.back-icon:hover {
  transform: translateX(-3px);
}

/* 폰트 관련은 글로벌 스타일(typography.scss)을 따르므로 제거 */
/* 레이아웃 미세 조정만 남김 */
.step-title {
  /* color: #1b3b6f; 필요하다면 주석 해제하여 색상 강제 지정 */
}

.step-subtitle {
  /* line-height 조정으로 손글씨 폰트 간격 최적화 */
  line-height: 1.4;
}

.step-step {
  white-space: nowrap;
  font-family: 'memoment'; /* 명시적으로 지정 (h4라 자동적용되지만 안전하게) */
  opacity: 0.6; /* 너무 튀지 않게 투명도 조절 */
}

.progress {
  background-color: #f1f3f5;
  border-radius: 10px; /* 둥글게 */
  overflow: hidden;
}

.progress-bar {
  background-color: #ff8c00; /* 오렌지색 */
  border-radius: 10px;
  transition: width 0.6s cubic-bezier(0.25, 1, 0.5, 1); /* 부드러운 애니메이션 */
}
</style>