<template>
  <div
    class="drag-upload-container"
    :class="{
      'drag-over': isDragOver,
      'drag-active': isDragActive,
      'has-file': hasFile,
    }"
    @drop="handleDrop"
    @dragover="handleDragOver"
    @dragenter="handleDragEnter"
    @dragleave="handleDragLeave"
  >
    <!-- 拖拽时的视觉引导 -->
    <div class="drag-overlay" v-if="isDragOver">
      <div class="drag-content">
        <span class="material-symbols-rounded drag-icon">cloud_upload</span>
        <h3 class="drag-title">释放鼠标上传图片</h3>
        <p class="drag-subtitle">支持 JPG、PNG 等常见格式</p>
      </div>
    </div>

    <!-- 默认上传区域 -->
    <div class="upload-area" v-if="!isDragOver" @click="triggerFileSelect">
      <slot>
        <div class="default-upload-content">
          <span class="material-symbols-rounded upload-icon"
            >photo_library</span
          >
          <h3 class="upload-title">拖拽图片到此处</h3>
          <p class="upload-subtitle">或者点击选择文件</p>
          <a-button type="primary" size="large" ghost @click.stop>
            选择图片
          </a-button>
        </div>
      </slot>
    </div>

    <!-- 隐藏的input用于文件选择 -->
    <input
      ref="fileInput"
      type="file"
      accept="image/*"
      @change="handleFileSelect"
      style="display: none"
    />
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { message } from "ant-design-vue";

interface Props {
  accept?: string;
  maxSize?: number; // 最大文件大小，单位MB
}

const props = withDefaults(defineProps<Props>(), {
  accept: "image/*",
  maxSize: 50, // 默认50MB
});

const emit = defineEmits<{
  fileSelected: [file: File];
  error: [message: string];
}>();

const isDragOver = ref(false);
const isDragActive = ref(false);
const hasFile = ref(false);
const fileInput = ref<HTMLInputElement | null>(null);

// 处理拖拽进入
const handleDragEnter = (event: DragEvent) => {
  event.preventDefault();
  isDragActive.value = true;
};

// 处理拖拽悬停
const handleDragOver = (event: DragEvent) => {
  event.preventDefault();
  isDragOver.value = true;
};

// 处理拖拽离开
const handleDragLeave = (event: DragEvent) => {
  event.preventDefault();
  // 检查是否真的离开了容器（而不是进入子元素）
  const rect = (event.currentTarget as HTMLElement).getBoundingClientRect();
  const x = event.clientX;
  const y = event.clientY;

  if (x < rect.left || x > rect.right || y < rect.top || y > rect.bottom) {
    isDragOver.value = false;
    isDragActive.value = false;
  }
};

// 处理文件拖拽
const handleDrop = (event: DragEvent) => {
  event.preventDefault();
  isDragOver.value = false;
  isDragActive.value = false;

  const files = event.dataTransfer?.files;
  if (files && files.length > 0) {
    handleFiles(Array.from(files));
  }
};

// 处理文件选择
const handleFileSelect = (event: Event) => {
  const target = event.target as HTMLInputElement;
  const files = target.files;
  if (files && files.length > 0) {
    handleFiles(Array.from(files));
  }
};

// 处理文件列表
const handleFiles = (files: File[]) => {
  // 只处理第一个文件
  const file = files[0];

  // 验证文件类型
  if (!file.type.startsWith("image/")) {
    emit("error", "请选择图片文件");
    message.error("请选择图片文件");
    return;
  }

  // 验证文件大小
  const maxSizeBytes = props.maxSize * 1024 * 1024;
  if (file.size > maxSizeBytes) {
    emit("error", `文件大小不能超过 ${props.maxSize}MB`);
    message.error(`文件大小不能超过 ${props.maxSize}MB`);
    return;
  }

  hasFile.value = true;
  emit("fileSelected", file);
};

// 触发文件选择
const triggerFileSelect = () => {
  fileInput.value?.click();
};

// 重置状态
const reset = () => {
  hasFile.value = false;
  isDragOver.value = false;
  isDragActive.value = false;
  if (fileInput.value) {
    fileInput.value.value = "";
  }
};

// 暴露方法给父组件
defineExpose({
  triggerFileSelect,
  reset,
});
</script>

<style scoped>
.drag-upload-container {
  position: relative;
  width: 100%;
  min-height: 200px;
  border: 2px dashed #d9d9d9;
  border-radius: 12px;
  background: #fafafa;
  transition: all 0.3s ease;
  cursor: pointer;
  overflow: hidden;
}

.drag-upload-container:hover {
  border-color: #1890ff;
  background: #f0f9ff;
}

.drag-upload-container.drag-over {
  border-color: #1890ff;
  border-width: 3px;
  background: rgba(24, 144, 255, 0.05);
  transform: scale(1.02);
}

.drag-upload-container.drag-active {
  border-color: #52c41a;
  background: rgba(82, 196, 26, 0.05);
}

.drag-upload-container.has-file {
  border-color: #52c41a;
  background: #f6ffed;
}

.drag-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(24, 144, 255, 0.95);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  animation: fadeIn 0.3s ease;
}

.drag-content {
  text-align: center;
  color: white;
  animation: slideUp 0.3s ease;
}

.drag-icon {
  font-size: 4rem;
  margin-bottom: 16px;
  animation: bounce 1s infinite;
  font-variation-settings:
    "FILL" 0,
    "wght" 400,
    "GRAD" 0,
    "opsz" 48;
}

.drag-title {
  font-size: 1.5rem;
  margin-bottom: 8px;
  font-weight: 600;
}

.drag-subtitle {
  font-size: 1rem;
  opacity: 0.9;
  margin-bottom: 0;
}

.upload-area {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px;
}

.default-upload-content {
  text-align: center;
  color: #666;
}

.upload-icon {
  font-size: 3rem;
  color: #1890ff;
  margin-bottom: 16px;
  font-variation-settings:
    "FILL" 0,
    "wght" 400,
    "GRAD" 0,
    "opsz" 48;
}

.upload-title {
  font-size: 1.25rem;
  margin-bottom: 8px;
  color: #333;
  font-weight: 500;
}

.upload-subtitle {
  font-size: 1rem;
  color: #999;
  margin-bottom: 24px;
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
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@keyframes bounce {
  0%,
  20%,
  50%,
  80%,
  100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

/* 响应式设计 */
@media (max-width: 768px) {
  .drag-upload-container {
    min-height: 160px;
  }

  .drag-icon {
    font-size: 3rem;
  }

  .drag-title {
    font-size: 1.25rem;
  }

  .upload-icon {
    font-size: 2.5rem;
  }

  .upload-title {
    font-size: 1.1rem;
  }
}
</style>
