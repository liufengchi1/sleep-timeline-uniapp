<template>
  <view class="ring-progress-wrapper" :style="{ width: size + 'px', height: size + 'px' }">
    <canvas
      :canvas-id="canvasId"
      :id="canvasId"
      class="ring-canvas"
      :style="{ width: size + 'px', height: size + 'px' }"
    />
  </view>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch, getCurrentInstance, nextTick } from 'vue';

const props = defineProps({
  // 当前数值
  value: {
    type: Number,
    default: 30
  },
  // 目标数值
  target: {
    type: Number,
    default: 100
  },
  // 单位文字
  unit: {
    type: String,
    default: '%'
  },
  // 整体尺寸(px)
  size: {
    type: Number,
    default: 200
  },
  // 主色调
  color: {
    type: String,
    default: '#FF7A00'
  },
  // 外圈虚线颜色
  outerColor: {
    type: String,
    default: 'rgba(255, 165, 0, 0.3)'
  },
  // 背景色
  backgroundColor: {
    type: String,
    default: 'transparent'
  },
  // 进度条宽度
  progressWidth: {
    type: Number,
    default: 4
  },
  // 外圈虚线宽度
  outerWidth: {
    type: Number,
    default: 2
  },
  // 是否显示动画
  animation: {
    type: Boolean,
    default: true
  },
  // 动画时长(ms)
  animationDuration: {
    type: Number,
    default: 1000
  },
  // 是否显示外圈虚线
  showOuterRing: {
    type: Boolean,
    default: true
  }
});

const instance = getCurrentInstance();
const canvasId = `ring_progress_${Math.random().toString(36).slice(2)}`;
const currentPercentage = ref(0);
let animationTimer = null;
let canvasContext = null; // Canvas 上下文

// 计算目标百分比
const percentage = computed(() => {
  if (props.target === 0) return 0;
  const pct = (props.value / props.target) * 100;
  return Math.min(Math.max(pct, 0), 100);
});

// 将 hex 颜色转换为 rgba
function hexToRgba(hex, alpha = 1) {
  let h = (hex || '').replace('#', '').trim();
  if (h.length === 3) h = h.split('').map((c) => c + c).join('');
  if (h.length !== 6) return `rgba(255,255,255,${alpha})`;
  const r = parseInt(h.slice(0, 2), 16);
  const g = parseInt(h.slice(2, 4), 16);
  const b = parseInt(h.slice(4, 6), 16);
  return `rgba(${r},${g},${b},${alpha})`;
}

function drawChart() {
  // 使用旧版 Canvas API
  if (!canvasContext) {
    canvasContext = uni.createCanvasContext(canvasId, instance?.proxy);
  }
  const ctx = canvasContext;

  const S = props.size;
  const cx = S / 2;
  const cy = S / 2;
  const pct = currentPercentage.value;
  const radius = S / 2 * 0.8;

  // 清空画布
  ctx.clearRect(0, 0, S, S);

  // 1. 进度条背景环(灰色底)
  ctx.save();
  ctx.setLineWidth(props.progressWidth);
  ctx.setStrokeStyle('rgba(255, 255, 255, 0.1)');
  ctx.setLineCap('round');
  ctx.beginPath();
  ctx.arc(cx, cy, radius, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();

  // 2. 进度条(彩色)
  if (pct > 0) {
    // 外发光
    ctx.save();
    ctx.setLineWidth(props.progressWidth + 2);
    ctx.setStrokeStyle(hexToRgba(props.color, 0.3));
    ctx.setLineCap('round');
    ctx.beginPath();
    ctx.arc(cx, cy, radius, -Math.PI / 2, (-Math.PI / 2) + (Math.PI * 2 * pct / 100));
    ctx.stroke();
    ctx.restore();

    // 进度实体
    ctx.save();
    ctx.setLineWidth(props.progressWidth);
    ctx.setStrokeStyle(props.color);
    ctx.setLineCap('round');
    ctx.beginPath();
    ctx.arc(cx, cy, radius, -Math.PI / 2, (-Math.PI / 2) + (Math.PI * 2 * pct / 100));
    ctx.stroke();
    ctx.restore();
  }

  // 4. 中心数值
  const fontSize = Math.floor(S * 0.14);
  ctx.save();
  ctx.setFillStyle('#FFFFFF');
  ctx.setFontSize(fontSize);
  ctx.setTextAlign('center');
  ctx.setTextBaseline('middle');
  ctx.fillText(Math.round(props.value).toString(), cx, cy - fontSize * 0.2);
  ctx.restore();

  // 5. 中心单位
  const unitSize = Math.floor(S * 0.1);
  ctx.save();
  ctx.setFillStyle('rgba(255, 255, 255, 0.6)');
  ctx.setFontSize(unitSize);
  ctx.setTextAlign('center');
  ctx.setTextBaseline('middle');
  ctx.fillText(props.unit, cx, cy + fontSize * 1.0);
  ctx.restore();

  // 绘制到屏幕
  ctx.draw();
}

function animateTo(targetPct) {
  // 直接设置,不使用动画,避免性能问题
  currentPercentage.value = targetPct;
  drawChart();
}

onMounted(async () => {
  await nextTick();
  // 延迟绘制,确保 Canvas 节点完全准备好
  setTimeout(() => {
    animateTo(percentage.value);
  }, 200);
});

onUnmounted(() => {
  if (animationTimer) {
    cancelAnimationFrame(animationTimer);
  }
});

watch(
  () => [props.value, props.target, props.color, props.size],
  async () => {
    await nextTick();
    animateTo(percentage.value);
  }
);
</script>

<style scoped>
.ring-progress-wrapper {
  display: inline-block;
  position: relative;
}

.ring-canvas {
  display: block;
  width: 100%;
  height: 100%;
}
</style>
