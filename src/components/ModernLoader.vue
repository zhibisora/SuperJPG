<template>
  <div class="modern-loader" v-if="loading">
    <div class="loader-content">
      <!-- 主要加载动画 -->
      <div class="loader-main">
        <div class="loader-spinner">
          <div class="spinner-ring"></div>
          <div class="spinner-ring"></div>
          <div class="spinner-ring"></div>
        </div>
        
        <!-- 图片处理进度指示 -->
        <div class="image-processing-indicator">
          <div class="image-preview-skeleton">
            <div class="skeleton-shimmer"></div>
          </div>
        </div>
      </div>
      
      <!-- 加载文本 -->
      <div class="loader-text">
        <h3 class="loader-title">{{ title }}</h3>
        <p class="loader-subtitle">{{ subtitle }}</p>
        
        <!-- 进度指示 -->
        <div class="progress-indicators">
          <div class="progress-dots">
            <span 
              v-for="i in 4" 
              :key="i"
              class="progress-dot"
              :class="{ active: currentStep >= i }"
            ></span>
          </div>
          <div class="progress-text">{{ getCurrentStepText() }}</div>
        </div>
        
        <!-- 百分比进度（如果提供） -->
        <div v-if="percent !== undefined" class="progress-percentage">
          <div class="progress-circle">
            <svg class="progress-ring" width="60" height="60">
              <circle
                class="progress-ring-circle"
                stroke="#1890ff"
                stroke-width="4"
                fill="transparent"
                r="26"
                cx="30"
                cy="30"
              />
            </svg>
            <div class="progress-text-inner">{{ Math.round(percent) }}%</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch, computed } from 'vue';

interface Props {
  loading: boolean;
  title?: string;
  subtitle?: string;
  percent?: number; // 0-100
}

const props = withDefaults(defineProps<Props>(), {
  title: '正在处理图片',
  subtitle: '请稍候，我们正在为您优化图片质量',
  percent: undefined,
});

const currentStep = ref(1);

// 步骤文本
const stepTexts = [
  '正在分析图片...',
  '正在应用AI算法...', 
  '正在优化细节...',
  '正在生成结果...'
];

// 获取当前步骤文本
const getCurrentStepText = () => {
  return stepTexts[currentStep.value - 1] || '正在处理...';
};

// 根据进度更新步骤
watch(() => props.percent, (newPercent) => {
  if (newPercent !== undefined) {
    if (newPercent < 25) {
      currentStep.value = 1;
    } else if (newPercent < 50) {
      currentStep.value = 2;
    } else if (newPercent < 75) {
      currentStep.value = 3;
    } else {
      currentStep.value = 4;
    }
  }
});

// 计算进度环的周长
const circumference = 2 * Math.PI * 26;
const strokeDasharray = computed(() => {
  if (props.percent === undefined) return '0 163';
  const offset = circumference - (props.percent / 100) * circumference;
  return `${circumference} ${offset}`;
});
</script>

<style scoped>
.modern-loader {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

.loader-content {
  text-align: center;
  max-width: 400px;
  padding: 40px;
  background: white;
  border-radius: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  animation: slideUp 0.4s ease;
}

.loader-main {
  margin-bottom: 24px;
}

.loader-spinner {
  position: relative;
  width: 80px;
  height: 80px;
  margin: 0 auto 24px;
}

.spinner-ring {
  position: absolute;
  width: 100%;
  height: 100%;
  border: 4px solid transparent;
  border-radius: 50%;
  animation: spin 1.5s linear infinite;
}

.spinner-ring:nth-child(1) {
  border-top-color: #1890ff;
  animation-duration: 1.2s;
}

.spinner-ring:nth-child(2) {
  border-right-color: #52c41a;
  animation-duration: 1.5s;
  animation-delay: 0.2s;
}

.spinner-ring:nth-child(3) {
  border-bottom-color: #faad14;
  animation-duration: 1.8s;
  animation-delay: 0.4s;
}

.image-processing-indicator {
  width: 120px;
  height: 80px;
  margin: 0 auto;
  background: linear-gradient(135deg, #f0f9ff 0%, #e6f7ff 100%);
  border-radius: 8px;
  position: relative;
  overflow: hidden;
}

.image-preview-skeleton {
  width: 100%;
  height: 100%;
  position: relative;
}

.skeleton-shimmer {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255, 255, 255, 0.4),
    transparent
  );
  animation: shimmer 2s infinite;
}

.loader-text {
  color: #333;
}

.loader-title {
  font-size: 1.5rem;
  font-weight: 600;
  margin-bottom: 8px;
  color: #1890ff;
}

.loader-subtitle {
  font-size: 1rem;
  color: #666;
  margin-bottom: 24px;
}

.progress-indicators {
  margin-bottom: 16px;
}

.progress-dots {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-bottom: 12px;
}

.progress-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #e8e8e8;
  transition: all 0.3s ease;
}

.progress-dot.active {
  background: #1890ff;
  transform: scale(1.2);
  animation: pulse 1.5s infinite;
}

.progress-text {
  font-size: 0.9rem;
  color: #666;
  font-weight: 500;
}

.progress-percentage {
  display: flex;
  justify-content: center;
}

.progress-circle {
  position: relative;
  display: inline-block;
}

.progress-ring {
  transform: rotate(-90deg);
}

.progress-ring-circle {
  stroke-dasharray: 163;
  stroke-dashoffset: 0;
  animation: progress-ring 2s ease-in-out infinite;
  transition: stroke-dashoffset 0.3s ease;
}

.progress-text-inner {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 0.9rem;
  font-weight: 600;
  color: #1890ff;
}

/* 动画效果 */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slideUp {
  from {
    transform: translateY(30px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

@keyframes shimmer {
  0% {
    left: -100%;
  }
  100% {
    left: 100%;
  }
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

@keyframes progress-ring {
  0% {
    stroke-dashoffset: 163;
  }
  50% {
    stroke-dashoffset: 41;
  }
  100% {
    stroke-dashoffset: 163;
  }
}

/* 响应式设计 */
@media (max-width: 768px) {
  .loader-content {
    padding: 24px;
    margin: 16px;
  }
  
  .loader-title {
    font-size: 1.25rem;
  }
  
  .loader-spinner {
    width: 60px;
    height: 60px;
  }
  
  .image-processing-indicator {
    width: 100px;
    height: 60px;
  }
}
</style>