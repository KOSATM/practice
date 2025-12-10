<template>
  <header class="page-header">
    <div class="header-top">
      <i v-if="icon" :class="['bi', icon, 'me-2', 'fs-2']" :style="{ color: iconColor }"></i>
      
      <h5 class="page-title m-0">{{ title }}</h5>
    </div>

    <p v-if="subtitle" class="page-subtitle text-muted">{{ subtitle }}</p>
  </header>
</template>

<script setup>
defineProps({
  title: { type: String, required: true },
  subtitle: { type: String, default: "" },
  icon: { type: String, default: "" },
  iconColor: { type: String, default: "#ff8c00" }
});
</script>

<style scoped>
.page-header {
  background: linear-gradient(90deg, #fffaf3 0%, #ffffff 100%);
  padding: 1.25rem 1.5rem 1rem;
  border-bottom: 1px solid rgba(27, 59, 111, 0.08);
  margin-bottom: 1.5rem;
}

.header-top {
  display: flex;
  align-items: center;
  /* 아이콘과 텍스트 수직 중앙 정렬 */
  align-items: center; 
}

/* 폰트 설정은 글로벌(typography.scss)에 맡기고 제거 */
.page-title {
  /* font-family, font-weight, color 등 제거 -> 글로벌 h2 스타일 따름 */
}

.page-subtitle {
  /* font-size 제거 -> 글로벌 body 스타일(약 20px) 따름 */
  /* color 제거 -> class="text-muted"로 제어 */
  margin: 0.5rem 0 0 0; /* 상단 여백만 살짝 줌 */
  padding-left: 2.5rem; /* 아이콘 너비만큼 들여쓰기 (선택사항) */
}
</style>