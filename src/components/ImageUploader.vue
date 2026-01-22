<script setup lang="ts">
import { ref, reactive, onMounted } from "vue";
import {
  message,
  Upload,
  Space,
  Card,
  Typography,
  Divider,
  Badge,
  Statistic,
  Row,
  Col,
  Select,
} from "ant-design-vue";
import type { UploadChangeParam, UploadProps } from "ant-design-vue";
import Pica from "pica";

const { Title, Paragraph, Text } = Typography;
const { Option } = Select;

interface ImageState {
  originalImage: HTMLImageElement | null;
  processedImage: HTMLCanvasElement | null;
  originalImageUrl: string;
  processedImageUrl: string;
  fileName: string;
  processing: boolean;
  scale: 2 | 4;
  outputFormat: "jpeg" | "png";
  jpegQuality: number;
  progressPercent: number;
}

const pica = new Pica();
const state = reactive<ImageState>({
  originalImage: null,
  processedImage: null,
  originalImageUrl: "",
  processedImageUrl: "",
  fileName: "",
  processing: false,
  scale: 2,
  outputFormat: "jpeg",
  jpegQuality: 0.9,
  progressPercent: 0,
});

const outputCanvas = ref<HTMLCanvasElement | null>(null);
const previewCanvas = ref<HTMLCanvasElement | null>(null);

// 自定义请求处理
const customRequest = (options: any) => {
  const { file, onSuccess } = options;
  // 直接标记为成功
  window.setTimeout(() => {
    onSuccess && onSuccess(file);
  }, 0);
};

// 处理图片上传
const handleUpload: UploadProps["onChange"] = (info: UploadChangeParam) => {
  if (info.file.status === "uploading") {
    state.processing = true;
    return;
  }

  if (info.file.status === "done") {
    // 确保可以获取到文件对象
    const file = info.file.originFileObj;
    if (!file) {
      message.error("无法获取文件，请重试");
      return;
    }

    state.fileName = file.name;

    // 读取文件并转换为图像
    const reader = new FileReader();
    reader.onload = (e) => {
      const imageUrl = e.target?.result as string;
      state.originalImageUrl = imageUrl;

      const img = new Image();
      img.onload = () => {
        state.originalImage = img;
        state.processing = false;
        message.success("图片加载成功");
      };
      img.src = imageUrl;
    };
    reader.readAsDataURL(file);
  }
};

// 处理图片放大
const resizeImage = async () => {
  if (!state.originalImage) {
    message.error("请先上传图片");
    return;
  }

  state.processing = true;
  state.progressPercent = 0;

  // 模拟进度
  const progressInterval = setInterval(() => {
    if (state.progressPercent < 90) {
      state.progressPercent += 10;
    }
  }, 200);

  try {
    // 创建目标画布
    const srcWidth = state.originalImage.width;
    const srcHeight = state.originalImage.height;
    const dstWidth = srcWidth * state.scale;
    const dstHeight = srcHeight * state.scale;

    // 创建源画布
    const srcCanvas = document.createElement("canvas");
    srcCanvas.width = srcWidth;
    srcCanvas.height = srcHeight;
    const srcCtx = srcCanvas.getContext("2d");
    if (srcCtx) {
      srcCtx.drawImage(state.originalImage, 0, 0);
    }

    // 创建目标画布
    const dstCanvas = document.createElement("canvas");
    dstCanvas.width = dstWidth;
    dstCanvas.height = dstHeight;

    // 使用pica进行高质量缩放
    await pica.resize(srcCanvas, dstCanvas, {
      unsharpAmount: 80,
      unsharpRadius: 0.6,
      unsharpThreshold: 2,
    });

    state.processedImage = dstCanvas;

    // 根据选择的格式转换处理后的画布为URL用于显示
    if (state.outputFormat === "jpeg") {
      state.processedImageUrl = dstCanvas.toDataURL(
        "image/jpeg",
        state.jpegQuality,
      );
    } else {
      state.processedImageUrl = dstCanvas.toDataURL("image/png");
    }

    // 完成进度
    state.progressPercent = 100;
    message.success(`图片已成功放大${state.scale}倍`);
  } catch (error) {
    message.error("图片处理失败，请重试");
    console.error(error);
  } finally {
    clearInterval(progressInterval);
    state.processing = false;
  }
};

// 下载图片
const downloadImage = () => {
  if (!state.processedImage) {
    message.error("请先处理图片");
    return;
  }

  // 创建下载链接
  const link = document.createElement("a");
  const extension = state.outputFormat === "jpeg" ? "jpg" : "png";
  const fileName =
    state.fileName.replace(/\.[^.]+$/, "") + `_${state.scale}x.${extension}`;

  // 根据选择的格式导出图片
  state.processedImage.toBlob(
    (blob) => {
      if (blob) {
        const url = URL.createObjectURL(blob);
        link.href = url;
        link.download = fileName;
        link.click();
        URL.revokeObjectURL(url);
        message.success("图片下载成功");
      } else {
        message.error("图片下载失败");
      }
    },
    state.outputFormat === "jpeg" ? "image/jpeg" : "image/png",
    state.outputFormat === "jpeg" ? state.jpegQuality : undefined,
  );
};

// 监听缩放比例变化
const handleScaleChange = (value: number) => {
  state.scale = value as 2 | 4;
};

// 图像对比滑块相关
const sliderPosition = ref(50);
const isDragging = ref(false);

const handleSliderMouseDown = () => {
  isDragging.value = true;
};

const handleSliderMouseMove = (event: MouseEvent) => {
  if (isDragging.value) {
    const sliderContainer = document.querySelector(
      ".image-comparison-container",
    ) as HTMLElement;
    if (sliderContainer) {
      const rect = sliderContainer.getBoundingClientRect();
      const position = ((event.clientX - rect.left) / rect.width) * 100;
      sliderPosition.value = Math.max(0, Math.min(100, position));
    }
  }
};

const handleSliderMouseUp = () => {
  isDragging.value = false;
};

// 拖拽上传相关
const isDraggingOver = ref(false);

const handleDragOver = (event: DragEvent) => {
  event.preventDefault();
  isDraggingOver.value = true;
};

const handleDragLeave = (event: DragEvent) => {
  event.preventDefault();
  isDraggingOver.value = false;
};

const handleDrop = (event: DragEvent) => {
  event.preventDefault();
  isDraggingOver.value = false;

  const files = event.dataTransfer?.files;
  if (files && files.length > 0) {
    const file = files[0];
    if (file.type.startsWith("image/")) {
      // 处理上传的图片
      state.fileName = file.name;
      const reader = new FileReader();
      reader.onload = (e) => {
        const imageUrl = e.target?.result as string;
        state.originalImageUrl = imageUrl;

        const img = new Image();
        img.onload = () => {
          state.originalImage = img;
          message.success("图片加载成功");
        };
        img.src = imageUrl;
      };
      reader.readAsDataURL(file);
    } else {
      message.error("请上传图片文件");
    }
  }
};

// 监听鼠标移动和释放事件
onMounted(() => {
  window.addEventListener("mousemove", handleSliderMouseMove);
  window.addEventListener("mouseup", handleSliderMouseUp);

  // 监听拖拽事件
  const container = document.querySelector(
    ".image-uploader-container",
  ) as HTMLElement;
  if (container) {
    container.addEventListener("dragover", handleDragOver);
    container.addEventListener("dragleave", handleDragLeave);
    container.addEventListener("drop", handleDrop);
  }
});

// 计算放大后文件大小估计值
const getEstimatedSize = () => {
  if (!state.originalImage) return "未知";

  const width = state.originalImage.width * state.scale;
  const height = state.originalImage.height * state.scale;

  // 根据格式选择不同的压缩系数，考虑更高效的现代压缩算法
  let compressionFactor;
  if (state.outputFormat === "jpeg") {
    // JPEG格式的照片压缩率通常非常高
    compressionFactor = 0.05; // 降低至原始数据的5%，更符合现代JPEG压缩效率
  } else {
    // PNG格式的压缩率视图像内容而定
    compressionFactor = 0.15; // 降低至原始数据的15%
  }

  // 对于非常大的图像，压缩效率会更高，加入动态系数
  if (width * height > 4000000) {
    // 400万像素以上
    compressionFactor *= 0.8; // 进一步降低20%
  }

  const estimatedBytes = width * height * 4 * compressionFactor;

  if (estimatedBytes < 1024 * 1024) {
    return `约 ${(estimatedBytes / 1024).toFixed(1)} KB`;
  } else {
    return `约 ${(estimatedBytes / (1024 * 1024)).toFixed(1)} MB`;
  }
};

// 清除当前图片
const clearImage = () => {
  state.originalImage = null;
  state.processedImage = null;
  state.originalImageUrl = "";
  state.processedImageUrl = "";
  state.fileName = "";
  state.progressPercent = 0;
  message.info("已清除图片");
};
</script>

<template>
  <div class="image-uploader-container" :class="{ dragover: isDraggingOver }">
    <div class="app-header">
      <Badge color="#1890ff" :count="state.scale + 'x'" :offset="[10, 0]">
        <Title class="app-title">SuperJPG</Title>
      </Badge>
      <Paragraph class="app-description"> 专业图片超分辨率放大工具 </Paragraph>
    </div>

    <Row>
      <Col :span="24">
        <Card class="control-panel">
          <div class="panel-content">
            <Space direction="vertical" style="width: 100%">
              <div class="upload-section">
                <Space>
                  <Upload
                    :show-upload-list="false"
                    accept="image/*"
                    :customRequest="customRequest"
                    @change="handleUpload"
                  >
                    <a-button
                      type="primary"
                      size="large"
                      :disabled="state.processing"
                      ghost
                    >
                      <template #icon
                        ><span class="material-symbols-rounded"
                          >photo_library</span
                        ></template
                      >
                      选择图片
                    </a-button>
                  </Upload>

                  <a-button
                    v-if="state.originalImage"
                    type="dashed"
                    size="large"
                    @click="clearImage"
                    danger
                  >
                    <template #icon
                      ><span class="material-symbols-rounded"
                        >delete</span
                      ></template
                    >
                    清除
                  </a-button>
                </Space>
              </div>

              <Divider>放大设置</Divider>

              <div class="scale-selector">
                <Text strong>放大倍数：</Text>
                <a-radio-group v-model:value="state.scale" buttonStyle="solid">
                  <a-radio-button :value="2">
                    <div class="scale-content">
                      <span class="scale-value">2x</span>
                      <span class="scale-description">标准放大</span>
                    </div>
                  </a-radio-button>
                  <a-radio-button :value="4">
                    <div class="scale-content">
                      <span class="scale-value">4x</span>
                      <span class="scale-description">超级放大</span>
                    </div>
                  </a-radio-button>
                </a-radio-group>
              </div>

              <div class="format-selector">
                <Text strong>输出格式：</Text>
                <a-radio-group
                  v-model:value="state.outputFormat"
                  buttonStyle="outline"
                >
                  <a-radio-button value="jpeg">
                    <div class="format-content">
                      <span>JPEG</span>
                      <span class="format-description">较小文件，照片最佳</span>
                    </div>
                  </a-radio-button>
                  <a-radio-button value="png">
                    <div class="format-content">
                      <span>PNG</span>
                      <span class="format-description">更高质量，文件更大</span>
                    </div>
                  </a-radio-button>
                </a-radio-group>
              </div>

              <div v-if="state.originalImage">
                <Row :gutter="16" class="estimation-row">
                  <Col :span="12">
                    <Statistic
                      title="预计输出尺寸"
                      :value="`${state.originalImage.width * state.scale} × ${
                        state.originalImage.height * state.scale
                      }`"
                      :value-style="{ fontSize: '0.9rem' }"
                    />
                  </Col>
                  <Col :span="12">
                    <Statistic
                      title="预计文件大小"
                      :value="getEstimatedSize()"
                      :value-style="{ fontSize: '0.9rem' }"
                    />
                  </Col>
                </Row>
              </div>

              <Divider dashed />

              <Space style="width: 100%" direction="vertical">
                <div class="button-container">
                  <a-button
                    type="primary"
                    size="large"
                    :disabled="!state.originalImage || state.processing"
                    @click="resizeImage"
                    :loading="state.processing"
                    shape="round"
                  >
                    <template #icon
                      ><span class="material-symbols-rounded"
                        >image_search</span
                      ></template
                    >
                    开始放大
                  </a-button>

                  <a-button
                    type="primary"
                    size="large"
                    :disabled="!state.processedImage"
                    @click="downloadImage"
                    shape="round"
                  >
                    <template #icon
                      ><span class="material-symbols-rounded"
                        >download</span
                      ></template
                    >
                    下载图片
                  </a-button>
                </div>

                <div v-if="state.processing" class="loading-container">
                  <div class="loading-spinner">
                    <span class="material-symbols-rounded loading-icon"
                      >image_search</span
                    >
                  </div>
                  <div class="loading-text">正在处理图片...</div>
                  <div class="loading-progress">
                    <div
                      class="progress-bar"
                      :style="{ width: `${state.progressPercent}%` }"
                    >
                      <div class="progress-glow"></div>
                    </div>
                  </div>
                </div>
              </Space>
            </Space>
          </div>
        </Card>
      </Col>
    </Row>

    <Row :gutter="16" class="preview-row">
      <Col :xs="24" :sm="24" :md="24">
        <Card
          v-if="state.originalImage && state.processedImage"
          hoverable
          class="image-preview-card"
        >
          <template #title>
            <Space>
              <span class="material-symbols-rounded">compare</span>
              <span>图片对比 (拖动滑块查看细节)</span>
            </Space>
          </template>
          <template #extra>
            <Space>
              <Badge
                status="processing"
                :text="`原始: ${state.originalImage.width} × ${state.originalImage.height}`"
              />
              <Badge
                status="success"
                :text="`放大: ${state.processedImage.width} × ${state.processedImage.height}`"
              />
            </Space>
          </template>

          <div class="image-comparison-container">
            <div class="image-before">
              <img
                :src="state.originalImageUrl"
                class="comparison-image"
                alt="原始图片"
              />
            </div>
            <div
              class="image-after"
              :style="{
                clipPath: `polygon(0 0, ${sliderPosition}% 0, ${sliderPosition}% 100%, 0 100%)`,
              }"
            >
              <img
                :src="state.processedImageUrl"
                class="comparison-image"
                alt="处理后图片"
              />
            </div>
            <div
              class="slider"
              :style="{ left: `${sliderPosition}%` }"
              @mousedown="handleSliderMouseDown"
            >
              <div class="slider-handle">
                <span class="material-symbols-rounded">drag_indicator</span>
              </div>
            </div>
          </div>
        </Card>

        <Card
          v-if="state.originalImage && !state.processedImage"
          hoverable
          class="image-preview-card"
        >
          <template #title>
            <Space>
              <span class="material-symbols-rounded">image</span>
              <span>原始图片</span>
            </Space>
          </template>
          <template #extra>
            <Badge
              status="processing"
              :text="`${state.originalImage.width} × ${state.originalImage.height}`"
            />
          </template>

          <div class="image-container">
            <img
              :src="state.originalImageUrl"
              class="preview-image"
              alt="原始图片"
            />
          </div>
          <div style="text-align: center; margin-top: 8px">
            <Text type="secondary">文件名: {{ state.fileName }}</Text>
          </div>
        </Card>
      </Col>

      <Col :span="24" v-if="!state.originalImage">
        <a-empty
          description="请选择一张图片开始或拖拽图片到此处"
          class="empty-state"
          :image-style="{ height: '100px' }"
        >
          <template #image>
            <span class="material-symbols-rounded empty-icon"
              >image_search</span
            >
          </template>
          <Paragraph> 支持JPG、PNG等常见图片格式 </Paragraph>
        </a-empty>
      </Col>
    </Row>

    <!-- 保留canvas元素用于处理，但不显示 -->
    <canvas ref="previewCanvas" style="display: none"></canvas>
    <canvas ref="outputCanvas" style="display: none"></canvas>

    <div class="footer">
      <Paragraph
        >© {{ new Date().getFullYear() }} SuperJPG - 图片放大工具</Paragraph
      >
      <Paragraph type="secondary">使用高质量算法，提供最佳放大效果</Paragraph>
    </div>
  </div>
</template>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@24,400,0,0");

/* 全局样式设置 */
.image-uploader-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 16px;
  font-family:
    "Poppins",
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    Roboto,
    "Helvetica Neue",
    Arial,
    sans-serif;
  color: #333;
  transition: all 0.3s ease;
}

.image-uploader-container.dragover {
  background-color: #f0f5ff;
  border: 2px dashed #1890ff;
  border-radius: 8px;
  box-shadow: 0 0 20px rgba(24, 144, 255, 0.2);
}

/* 卡片悬停效果 */
.image-preview-card {
  transition: all 0.3s ease;
}

.image-preview-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
}

/* 按钮悬停效果 */
.button-container a-button {
  transition: all 0.3s ease;
}

.button-container a-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(24, 144, 255, 0.3);
}

/* 控制面板样式优化 */
.control-panel {
  transition: all 0.3s ease;
}

.control-panel:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.08);
}

/* 响应式优化 */
@media (max-width: 768px) {
  .image-comparison-container {
    height: 300px;
  }

  .slider-handle {
    width: 40px;
    height: 40px;
  }

  .slider-handle .material-symbols-rounded {
    font-size: 16px;
  }
}

/* 应用标题 */
.app-header {
  text-align: center;
  margin-bottom: 24px;
}

.app-title {
  font-size: 2rem !important;
  color: #1890ff !important;
  margin-bottom: 4px !important;
  font-weight: 600 !important;
  letter-spacing: -0.5px;
}

.app-description {
  color: #666;
  font-size: 1rem;
  margin-bottom: 0 !important;
}

/* 控制面板 */
.control-panel {
  margin-bottom: 16px;
}

.upload-section {
  display: flex;
  justify-content: center;
  padding: 12px 0;
  width: 100%;
}

.scale-selector {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 12px 0;
}

.format-selector {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 12px 0;
}

.scale-content,
.format-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2px 0;
}

.scale-value {
  font-size: 1.1rem;
  font-weight: 600;
}

.scale-description,
.format-description {
  font-size: 0.7rem;
  color: rgba(0, 0, 0, 0.45);
}

.estimation-row {
  background-color: #fafafa;
  border-radius: 4px;
  padding: 16px;
  margin: 8px 0;
}

/* 预览区域 */
.preview-row {
  margin-bottom: 24px;
}

.image-preview-card {
  margin-bottom: 16px;
}

.image-container {
  background-color: #fafafa;
  padding: 16px;
  text-align: center;
  border-radius: 4px;
  min-height: 200px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.preview-image {
  max-width: 100%;
  max-height: 380px;
  border-radius: 2px;
  object-fit: contain;
}

/* 图像对比滑块样式 */
.image-comparison-container {
  position: relative;
  width: 100%;
  height: 400px;
  overflow: hidden;
  border-radius: 4px;
  background-color: #fafafa;
}

.image-before,
.image-after {
  position: absolute;
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.image-before {
  z-index: 1;
}

.image-after {
  z-index: 2;
  background-color: rgba(255, 255, 255, 0.95);
}

.comparison-image {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  transition: all 0.3s ease;
}

.slider {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 4px;
  background-color: #1890ff;
  cursor: ew-resize;
  z-index: 3;
  transform: translateX(-50%);
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
}

.slider-handle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 48px;
  height: 48px;
  background-color: #1890ff;
  border-radius: 50%;
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: grab;
  box-shadow: 0 0 15px rgba(24, 144, 255, 0.5);
  transition: all 0.3s ease;
}

.slider-handle:hover {
  background-color: #40a9ff;
  box-shadow: 0 0 20px rgba(24, 144, 255, 0.7);
}

.slider-handle:active {
  cursor: grabbing;
  background-color: #096dd9;
}

.slider-handle .material-symbols-rounded {
  color: white;
  font-size: 20px;
  font-weight: 500;
}

/* 加载占位符样式 */
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  padding: 24px;
}

.loading-spinner {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: linear-gradient(45deg, #1890ff, #87d068);
  animation: spin 1.5s linear infinite;
  display: flex;
  justify-content: center;
  align-items: center;
  box-shadow: 0 0 20px rgba(24, 144, 255, 0.3);
}

@keyframes spin {
  0% {
    transform: rotate(0deg);
  }
  100% {
    transform: rotate(360deg);
  }
}

.loading-icon {
  font-size: 32px;
  color: white;
  background-color: rgba(0, 0, 0, 0.2);
  border-radius: 50%;
  padding: 8px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
}

.loading-text {
  font-size: 1.1rem;
  color: #666;
  font-weight: 500;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.6;
  }
}

.loading-progress {
  width: 100%;
  height: 8px;
  background-color: #f0f0f0;
  border-radius: 4px;
  overflow: hidden;
  box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.05);
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #1890ff, #87d068);
  border-radius: 4px;
  transition: width 0.3s ease;
  position: relative;
  overflow: hidden;
}

.progress-glow {
  position: absolute;
  top: 0;
  left: -100px;
  width: 100px;
  height: 100%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255, 255, 255, 0.4),
    transparent
  );
  animation: glow 2s linear infinite;
}

@keyframes glow {
  0% {
    left: -100px;
  }
  100% {
    left: calc(100% + 100px);
  }
}

/* 空状态 */
.empty-state {
  padding: 48px 0;
}

.empty-icon {
  font-size: 3.5rem;
  color: #bfbfbf;
}

/* 页脚 */
.footer {
  text-align: center;
  padding: 16px 0;
  border-top: 1px solid #f0f0f0;
  margin-top: 24px;
}

/* Material图标样式 */
.material-symbols-rounded {
  font-variation-settings:
    "FILL" 0,
    "wght" 400,
    "GRAD" 0,
    "opsz" 24;
  vertical-align: middle;
}

/* 新增按钮容器样式 */
.button-container {
  display: flex;
  justify-content: center;
  gap: 16px;
  width: 100%;
  margin: 8px 0;
}
</style>
