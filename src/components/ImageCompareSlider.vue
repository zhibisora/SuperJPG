<template>
  <div class="image-compare-container" ref="containerRef">
    <div
      class="image-compare-wrapper"
      @mousemove="handleMouseMove"
      @mouseleave="handleMouseLeave"
    >
      <!-- 原始图片 -->
      <div class="image-layer original-image">
        <img :src="originalImageUrl" :alt="originalAlt" />
      </div>

      <!-- 处理后的图片（通过clip-path控制显示区域） -->
      <div
        class="image-layer processed-image"
        :style="{ clipPath: `inset(0 ${100 - sliderPosition}% 0 0)` }"
      >
        <img :src="processedImageUrl" :alt="processedAlt" />
      </div>

      <!-- 分割线 -->
      <div
        class="slider-divider"
        :style="{ left: sliderPosition + '%' }"
        @mousedown="startDragging"
      >
        <div class="slider-handle">
          <span class="material-symbols-rounded slider-icon">
            compare_arrows
          </span>
        </div>
      </div>

      <!-- 标签 -->
      <div class="image-labels">
        <div class="label original-label">原始图片</div>
        <div class="label processed-label">{{ scale }}x 放大</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

interface Props {
  originalImageUrl: string;
  processedImageUrl: string;
  originalAlt?: string;
  processedAlt?: string;
  scale: number;
}

const props = withDefaults(defineProps<Props>(), {
  originalAlt: "原始图片",
  processedAlt: "处理后图片",
});

const sliderPosition = ref(50); // 滑块位置，百分比
const isDragging = ref(false);
const containerRef = ref<HTMLDivElement | null>(null);

// 处理鼠标移动
const handleMouseMove = (event: MouseEvent) => {
  if (!isDragging.value) return;

  updateSliderPosition(event);
};

// 更新滑块位置
const updateSliderPosition = (event: MouseEvent) => {
  if (!containerRef.value) return;

  const rect = containerRef.value.getBoundingClientRect();
  const x = event.clientX - rect.left;
  const percentage = (x / rect.width) * 100;

  // 限制滑块位置在0-100%之间
  sliderPosition.value = Math.max(0, Math.min(100, percentage));
};

// 开始拖拽
const startDragging = (event: MouseEvent) => {
  isDragging.value = true;
  event.preventDefault();
};

// 停止拖拽
const stopDragging = () => {
  isDragging.value = false;
};

// 处理鼠标离开
const handleMouseLeave = () => {
  if (isDragging.value) {
    stopDragging();
  }
};

// 全局鼠标移动和释放事件
onMounted(() => {
  document.addEventListener("mousemove", handleMouseMove);
  document.addEventListener("mouseup", stopDragging);
});

onUnmounted(() => {
  document.removeEventListener("mousemove", handleMouseMove);
  document.removeEventListener("mouseup", stopDragging);
});
</script>

<style scoped>
.image-compare-container {
  width: 100%;
  max-width: 800px;
  margin: 0 auto;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  background: #fff;
}

.image-compare-wrapper {
  position: relative;
  width: 100%;
  height: 400px;
  cursor: grab;
  user-select: none;
}

.image-compare-wrapper:active {
  cursor: grabbing;
}

.image-layer {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  overflow: hidden;
}

.image-layer img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.original-image {
  z-index: 1;
}

.processed-image {
  z-index: 2;
}

.slider-divider {
  position: absolute;
  top: 0;
  width: 2px;
  height: 100%;
  background: linear-gradient(to bottom, #1890ff, #52c41a);
  z-index: 3;
  cursor: ew-resize;
  transition: all 0.2s ease;
}

.slider-divider:hover {
  width: 3px;
  box-shadow: 0 0 10px rgba(24, 144, 255, 0.5);
}

.slider-handle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 40px;
  height: 40px;
  background: #fff;
  border: 2px solid #1890ff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: ew-resize;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
  transition: all 0.2s ease;
}

.slider-handle:hover {
  transform: translate(-50%, -50%) scale(1.1);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}

.slider-icon {
  font-size: 18px;
  color: #1890ff;
  font-variation-settings:
    "FILL" 0,
    "wght" 500,
    "GRAD" 0,
    "opsz" 24;
}

.image-labels {
  position: absolute;
  top: 16px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 16px;
  z-index: 4;
  pointer-events: none;
}

.label {
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 500;
  backdrop-filter: blur(4px);
}

.original-label {
  margin-left: 8px;
}

.processed-label {
  margin-right: 8px;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .image-compare-wrapper {
    height: 300px;
  }

  .image-labels {
    top: 12px;
    padding: 0 12px;
  }

  .label {
    font-size: 12px;
    padding: 4px 8px;
  }
}

@media (max-width: 480px) {
  .image-compare-wrapper {
    height: 250px;
  }

  .slider-handle {
    width: 32px;
    height: 32px;
  }

  .slider-icon {
    font-size: 16px;
  }
}
</style>
