<template>
  <view class="sleep-chart-container">
    <view class="chart-header">
      <text class="header-text" v-if="currentInfo">
        睡眠时长 {{ currentInfo.displayStart }}–{{ currentInfo.displayEnd }} ({{ currentInfo.durationText }})
      </text>
      <text class="header-text placeholder" v-else>点击睡眠块查看详情</text>
    </view>

    <canvas
      type="2d"
      id="sleepCanvas"
      class="sleep-canvas"
      :style="{ width: width + 'px', height: height + 'px' }"
      @touchstart="handleTouch"
    ></canvas>

    <view class="chart-legend">
      <view class="legend-item" v-for="key in legendKeys" :key="key">
        <view class="color-dot" :style="{ backgroundColor: computedColors[key] }"></view>
        <text class="legend-text">{{ getStageName(key) }}</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed, watch, onMounted, getCurrentInstance, nextTick } from 'vue';

// ========== 默认配置常量 ==========
const DEFAULT_COLORS = {
  wake: "#FFB300",    // 清醒 - 黄色
  rem: "#FF8D1A",     // 快速眼动 - 橙色
  light: "#9575CD",   // 浅睡 - 淡紫色
  deep: "#512DA8",    // 深睡 - 深紫色
  unknown: "#CCCCCC"  // 未知 - 灰色
};

const props = defineProps({
  baseStartTime: { type: String, required: true, default: "00:00" },
  sleepSegments: { type: Array, required: true, default: () => [] },
  // 修改点：props 这里只接收用户覆盖的配置，默认值设为空对象，避免覆盖默认逻辑
  colors: {
    type: Object,
    default: () => ({}) 
  },
  width: { type: Number, default: 350 },
  height: { type: Number, default: 200 }
});

const emit = defineEmits(['onSegmentClick']);

// ========== 响应式状态 ==========
const currentInfo = ref(null);
let ctx = null;
let dpr = 1;
let hitBoxes = [];
const instance = getCurrentInstance();

// ========== 核心逻辑修改：计算最终颜色配置 ==========

/**
 * 合并后的颜色配置
 * 逻辑：默认颜色 + 用户传入的颜色 (用户配置优先)
 * 解决了“只传一个颜色会导致其他颜色丢失”的问题
 */
const computedColors = computed(() => {
  // 1. 先把 props.colors 的 key 转为小写，防止用户传 'Deep' 匹配不到 'deep'
  const userColors = {};
  if (props.colors) {
    Object.keys(props.colors).forEach(key => {
      userColors[key.toLowerCase()] = props.colors[key];
    });
  }
  // 2. 合并默认值
  return { ...DEFAULT_COLORS, ...userColors };
});

/**
 * 图例显示的 Key 列表 (固定顺序)
 */
const legendKeys = computed(() => {
  return ['wake', 'rem', 'light', 'deep'];
});

// ========== 生命周期 & 监听 ==========

onMounted(() => {
  nextTick(() => initCanvas());
});

watch(() => props.sleepSegments, () => {
  nextTick(() => draw());
}, { deep: true });

// 监听 colors 变化也需要重绘
watch(() => props.colors, () => {
  nextTick(() => draw());
}, { deep: true });

watch(currentInfo, () => {
  draw();
});

// ========== Canvas 初始化 (保持不变) ==========
const initCanvas = () => {
  const query = uni.createSelectorQuery().in(instance);
  query.select('#sleepCanvas')
    .fields({ node: true, size: true })
    .exec((res) => {
      if (!res[0] || !res[0].node) return;
      const canvas = res[0].node;
      const context = canvas.getContext('2d');
      const systemInfo = uni.getSystemInfoSync();
      dpr = systemInfo.pixelRatio;

      canvas.width = res[0].width * dpr;
      canvas.height = res[0].height * dpr;
      context.scale(dpr, dpr);

      ctx = context;
      draw();
    });
};

// ========== 核心绘制函数 ==========
const draw = () => {
  if (!ctx || !props.sleepSegments.length) return;

  // 注意：这里解构时去掉 colors，改用 computedColors
  const { width, height, baseStartTime, sleepSegments } = props;
  const finalColors = computedColors.value; // 使用计算后的颜色

  const padding = { top: 20, right: 20, bottom: 40, left: 20 };
  const chartWidth = width - padding.left - padding.right;
  const chartHeight = height - padding.top - padding.bottom;
  const LINE_WIDTH = 2;
  const OVERLAP = LINE_WIDTH / 2;

  let maxOffset = 0;
  sleepSegments.forEach(s => { if (s.end > maxOffset) maxOffset = s.end; });
  const totalDuration = maxOffset > 0 ? maxOffset : 60;

  ctx.clearRect(0, 0, width, height);
  hitBoxes = [];

  // 1. 背景虚线
  const axisY = Math.floor(padding.top + chartHeight) + 0.5;
  ctx.beginPath();
  ctx.strokeStyle = '#555';
  ctx.lineWidth = 1;
  ctx.setLineDash([4, 4]);
  ctx.moveTo(padding.left, axisY);
  ctx.lineTo(width - padding.right, axisY);
  ctx.stroke();
  ctx.setLineDash([]);

  // 2. 时间标签
  drawTimeLabels(totalDuration, chartWidth, axisY, padding, baseStartTime);

  // 3. 准备数据
  const stageMap = { wake: 0, rem: 1, light: 2, deep: 3 };
  const levelHeight = chartHeight / 4;
  const blockHeight = levelHeight * 0.4; // 保持 0.4 的厚度

  const renderData = sleepSegments.map(seg => {
    // --- 颜色匹配增强逻辑 ---
    const rawStage = seg.stage || 'unknown';
    // 统一转小写进行匹配 ('Wake' -> 'wake')
    let stageKey = rawStage.toLowerCase();
    // 兼容映射 (防止后端传 'awake' 但 key 是 'wake' 的情况)
    if (stageKey === 'awake') stageKey = 'wake';

    // 从合并后的配置中取色
    const color = finalColors[stageKey] || finalColors.unknown;
    
    const levelIndex = stageMap[stageKey] !== undefined ? stageMap[stageKey] : 0;
    const x1 = padding.left + (seg.start / totalDuration) * chartWidth;
    const x2 = padding.left + (seg.end / totalDuration) * chartWidth;
    const w = x2 - x1;
    
    // 居中布局
    const topY = padding.top + (levelIndex * levelHeight) + (levelHeight - blockHeight) / 2;
    const bottomY = topY + blockHeight;

    return { x1, x2, w, topY, bottomY, color, raw: seg };
  });

  // 4. 连接线
  ctx.lineWidth = LINE_WIDTH;
  for (let i = 1; i < renderData.length; i++) {
    const curr = renderData[i];
    const prev = renderData[i - 1];

    if ((curr.x1 - prev.x2) < 5) {
      let startY, endY;
      if (curr.topY > prev.topY) {
        startY = prev.bottomY; endY = curr.topY;
      } else if (curr.topY < prev.topY) {
        startY = prev.topY; endY = curr.bottomY;
      } else {
        continue;
      }

      const lineX = (prev.x2 + curr.x1) / 2;
      const gradient = ctx.createLinearGradient(lineX, startY, lineX, endY);
      gradient.addColorStop(0, prev.color);
      gradient.addColorStop(1, curr.color);

      ctx.beginPath();
      ctx.strokeStyle = gradient;
      ctx.moveTo(lineX, startY);
      ctx.lineTo(lineX, endY);
      ctx.stroke();
    }
  }

  // 5. 色块
  renderData.forEach((item, index) => {
    ctx.fillStyle = item.color;
    let drawX = item.x1;
    let drawW = item.w;
    if (index > 0) { drawX -= OVERLAP; drawW += OVERLAP; }
    if (index < renderData.length - 1) { drawW += OVERLAP; }
    ctx.fillRect(drawX, item.topY, drawW, blockHeight);
    hitBoxes.push({
      x: item.x1, y: item.topY, w: item.w, h: blockHeight, data: item.raw
    });
  });

  // 6. 选中线
  if (currentInfo.value) {
    const { selectX, selectW } = currentInfo.value;
    const centerX = Math.floor(selectX + selectW / 2) + 0.5;
    ctx.beginPath();
    ctx.strokeStyle = '#FFFFFF';
    ctx.lineWidth = 1;
    ctx.setLineDash([4, 2]);
    ctx.moveTo(centerX, padding.top);
    ctx.lineTo(centerX, axisY);
    ctx.stroke();
    ctx.setLineDash([]);
  }
};

// ========== 时间刻度绘制 (保持不变) ==========
const drawTimeLabels = (totalDuration, chartWidth, axisY, padding, baseStartTime) => {
  ctx.fillStyle = '#888';
  ctx.font = '12px sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'top';

  let intervalMin = 60;
  if (totalDuration > 720) intervalMin = 180;
  else if (totalDuration > 360) intervalMin = 120;

  const SAFE_DISTANCE_PX = 45;
  const [startH, startM] = baseStartTime.split(':').map(Number);

  drawLabel(0, baseStartTime, 'left', padding, chartWidth, totalDuration, axisY);

  let minutesToNextHour = 60 - startM;
  if (startM === 0) minutesToNextHour = 60;

  for (let min = minutesToNextHour; min < totalDuration; min += intervalMin) {
    const currentX = (min / totalDuration) * chartWidth;
    if (currentX < SAFE_DISTANCE_PX) continue;
    if (chartWidth - currentX < SAFE_DISTANCE_PX) continue;

    const timeStr = calculateTime(baseStartTime, min);
    const label = timeStr.split(':')[0];
    drawLabel(min, label, 'center', padding, chartWidth, totalDuration, axisY);
  }

  const endTimeStr = calculateTime(baseStartTime, totalDuration);
  drawLabel(totalDuration, endTimeStr, 'right', padding, chartWidth, totalDuration, axisY);
};

const drawLabel = (min, text, align, padding, chartWidth, totalDuration, axisY) => {
  const x = padding.left + (min / totalDuration) * chartWidth;
  const y = axisY + 10;
  ctx.textAlign = align;
  ctx.fillText(text, x, y);
};

// ========== 交互处理 (保持不变) ==========
const handleTouch = (e) => {
  let x, y;
  if (e.changedTouches && e.changedTouches.length > 0) {
    x = e.changedTouches[0].x;
    y = e.changedTouches[0].y;
  } else {
    x = e.detail.x;
    y = e.detail.y;
  }
  const matched = hitBoxes.find(box => x >= box.x && x <= box.x + box.w && y >= box.y && y <= box.y + box.h);
  if (matched) updateCurrentInfo(matched.data, matched.x, matched.w);
};

const updateCurrentInfo = (seg, x, w) => {
  const startStr = calculateTime(props.baseStartTime, seg.start);
  const endStr = calculateTime(props.baseStartTime, seg.end);
  const duration = seg.end - seg.start;
  let durText = duration >= 60 ? (duration / 60).toFixed(2) + 'H' : duration + 'min';
  currentInfo.value = {
    displayStart: startStr, displayEnd: endStr, durationText: durText, selectX: x, selectW: w, ...seg
  };
  emit('onSegmentClick', currentInfo.value);
};

// ========== 工具函数 (保持不变) ==========
const calculateTime = (base, offsetMin) => {
  const [h, m] = base.split(':').map(Number);
  const totalMin = h * 60 + m + offsetMin;
  let newH = Math.floor(totalMin / 60) % 24;
  let newM = Math.floor(totalMin % 60);
  const pad = (n) => n.toString().padStart(2, '0');
  return `${pad(newH)}:${pad(newM)}`;
};

const getStageName = (key) => {
  const map = { wake: '清醒', rem: '快速眼动', light: '浅睡', deep: '深睡' };
  return map[key] || key;
};
</script>

<style scoped>
.sleep-chart-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: #222;
  padding: 10rpx;
  border-radius: 16rpx;
}
.chart-header { width: 100%; margin-bottom: 10rpx; padding-left: 10rpx; height: 40rpx; }
.header-text { font-size: 28rpx; color: #fff; font-weight: bold; }
.placeholder { color: #888; font-weight: normal; }
.sleep-canvas { display: block; }
.chart-legend { width: 100%; display: flex; justify-content: space-around; margin-top: 20rpx; }
.legend-item { display: flex; align-items: center; }
.color-dot { width: 20rpx; height: 6rpx; border-radius: 4rpx; margin-right: 8rpx; }
.legend-text { font-size: 24rpx; color: #999; }
</style>