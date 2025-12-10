<template>
  <div class="review-caption-select">
    <PageHeader title="Travelgram" subtitle="당신의 지난 여행 기록들" icon="bi-instagram" />
    <StepHeader title="여행 후기 작성" :subtitle="reviewStore.planTitle" step="3/6" @back="goBack" />

    <section class="caption-section">
      <h6 class="section-title">
        <i class="bi bi-stars text-primary me-2"></i>
        AI가 생성한 후기
      </h6>
      <p class="section-subtitle">
        스타일을 선택해주세요.
      </p>

      <div v-if="isLoading" class="loading-container">
        <div class="spinner-border text-primary" role="status"></div>
        <p>AI가 당신의 여행 후기를 작성하고 있어요... 🤖✏️</p>
      </div>

      <div v-else class="caption-list">
        <div
          v-for="(item, index) in reviewStore.generatedOptions"
          :key="index"
          class="caption-card"
          :class="{ active: selectedIndex === index }"
          @click="selectStyle(index)"
        >
          <span class="caption-label" :class="getLabelClass(item.style.toneCode)">
            {{ item.style.name }}
          </span>
          
          <p class="caption-text">
            {{ item.style.caption }}
          </p>
          
          <div class="hashtag-preview">
            <small class="text-muted">
              {{ item.hashtags.map(h => '#' + h.name).slice(0, 3).join(' ') }} ...
            </small>
          </div>

          <div v-if="selectedIndex === index" class="checkmark">
            <i class="bi bi-check-circle-fill"></i>
          </div>
        </div>
      </div>
    </section>

    <!-- 하단 버튼 -->
    <div class="navigation-buttons">
      <button class="btn-back" @click="goBack">Back</button>
      <button class="btn-next" @click="goNext" :disabled="selectedIndex === null">
        Next Step
      </button>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
/* 기존 스타일 유지 + 추가 스타일 */
.loading-container {
  text-align: center;
  margin-top: 3rem;
  color: #666;
}

.hashtag-preview {
  margin-top: 0.5rem;
  font-size: 0.8rem;
  color: #888;
}

.review-caption-select {
  background-color: #fffaf3;
  min-height: 100vh;
  padding: 2rem 1.25rem 6rem;
}

/* 제목 섹션 */
.section-title {
  color: #1b3b6f;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.section-subtitle {
  font-size: 0.9rem;
  color: #6c757d;
  margin-bottom: 1rem;
}

/* 캡션 카드 */
.caption-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.caption-card {
  position: relative;
  background: #fff;
  border: 2px solid transparent;
  border-radius: 1rem;
  padding: 1rem 1.25rem;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.03);
  cursor: pointer;
  transition: all 0.2s ease;
}

.caption-card:hover {
  background-color: #fff8ef;
}

.caption-card.active {
  border-color: #ff8c00;
  background-color: #fffaf3;
}

.caption-label {
  display: inline-block;
  font-weight: 600;
  font-size: 0.85rem;
  padding: 0.2rem 0.6rem;
  border-radius: 0.5rem;
  margin-bottom: 0.5rem;
}

/* 라벨 색상별 */
.poetic {
  background: #e7d7ff;
  color: #6a1b9a;
}

.casual {
  background: #fff0c2;
  color: #d9822b;
}

.inspirational {
  background: #d8f3dc;
  color: #2b7a0b;
}

.fun {
  background: #ffdce0;
  color: #c2185b;
}

.caption-text {
  color: #333;
  font-size: 0.9rem;
  line-height: 1.5;
}

/* 체크 아이콘 */
.checkmark {
  position: absolute;
  top: 1rem;
  right: 1rem;
  color: #ff8c00;
  font-size: 1.3rem;
}

/* 하단 버튼 영역 */
.navigation-buttons {
  display: flex;
  gap: 0.75rem;
  margin-top: 2rem;
}

.btn-back,
.btn-next {
  flex: 1;
  height: 48px;
  border-radius: 1rem;
  border: none;
  font-weight: 600;
  font-size: 1rem;
}

.btn-back {
  background-color: #fff;
  color: #1b3b6f;
  border: 2px solid #1b3b6f;
  margin-right: 0.75rem;
}

.btn-next {
  background-color: #1b3b6f;
  color: #fff;
}

.btn-next:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
</style>
