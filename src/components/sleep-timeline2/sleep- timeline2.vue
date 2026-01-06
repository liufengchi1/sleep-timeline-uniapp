<template>
  <view class="sleep-card">
    <view class="header-info">
      <block v-if="currInfo">
        <view class="info-content">
          <text class="info-stage">{{ currInfo.stageName }}</text>
          <text class="info-time">{{ currInfo.startTime }}-{{ currInfo.endTime }}</text>
          <text class="info-duration">{{ currInfo.duration }}</text>
        </view>
      </block>
      <block v-else>
        <text class="info-placeholder">点击图表查看详情</text>
      </block>
    </view>

    <view class="canvas-box" :style="{ height: canvasHeight + 'px' }">
      <canvas
        canvas-id="sleepCanvas"
        id="sleepCanvas"
        class="canvas"
        @touchstart="onTouch"
        @touchmove="onTouch"
        @touchend="onTouchEnd"
      ></canvas>
    </view>

    <view class="x-axis">
      <text>{{ startClock }}</text>
      <text>{{ endClock }}</text>
    </view>

    <view class="legend-row">
      <view class="legend-item" v-for="(item, key) in LEGEND_CONFIG" :key="key">
        <view class="legend-color" :style="{ backgroundColor: item.color }"></view>
        <text class="legend-text">{{ item.name }}</text>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed, onMounted, watch, getCurrentInstance } from 'vue';

const props = defineProps({
  segments: { type: Array, default: () => [] },
  startClock: { type: String, default: '00:20' },
  // 高度降至 80，让色块更小更精致
  height: { type: Number, default: 80 }
});

const STAGE_CONFIG = {
  wake:  { name: '清醒', color: '#D2EAF6', row: 0 },
  rem:   { name: '快速眼动', color: '#B39BF6', row: 1 },
  light: { name: '浅睡', color: '#6A00FF', row: 2 },
  deep:  { name: '深睡', color: '#2B0E75', row: 3 }
};

const LEGEND_CONFIG = {
  deep: STAGE_CONFIG.deep,
  light: STAGE_CONFIG.light,
  rem: STAGE_CONFIG.rem,
  wake: STAGE_CONFIG.wake
};

const instance = getCurrentInstance();
const ctx = ref(null);
const canvasWidth = ref(0);
const canvasHeight = computed(() => props.height);
const currInfo = ref(null);
const selectedIndex = ref(-1);

const endClock = computed(() => {
  if (!props.segments.length) return '';
  const lastEnd = props.segments[props.segments.length - 1].end;
  return addMinutes(props.startClock, lastEnd);
});

async function initCanvas() {
  const sys = uni.getWindowInfo();
  canvasWidth.value = sys.windowWidth; // 使用窗口的全宽度
  ctx.value = uni.createCanvasContext('sleepCanvas', instance.proxy);

  // 获取 canvas 实际尺寸并设置
  const query = uni.createSelectorQuery().in(instance.proxy);
  query.select('.canvas-box').boundingClientRect();
  query.exec((res) => {
    if (res && res[0]) {
      canvasWidth.value = res[0].width;
      draw();
    }
  });
}

function draw() {
  if (!ctx.value || !props.segments.length) return;
  const c = ctx.value;
  const W = canvasWidth.value;
  const H = canvasHeight.value;
  const totalDuration = props.segments[props.segments.length - 1].end;

  c.clearRect(0, 0, W, H);

  // 1. 动态网格线
  let gridInterval = 120; 
  if (totalDuration <= 360) gridInterval = 60; 
  else if (totalDuration > 720) gridInterval = 240; 
  else gridInterval = 120;

  const [sh, sm] = props.startClock.split(':').map(Number);
  const startTotal = sh * 60 + sm;
  let nextGrid = gridInterval - (startTotal % gridInterval);
  if (nextGrid === gridInterval) nextGrid = 0;

  c.beginPath();
  c.setStrokeStyle('#F5F5F5');
  c.setLineWidth(1);
  c.setLineDash([4, 4], 0);

  for (let m = nextGrid; m < totalDuration; m += gridInterval) {
    const x = (m / totalDuration) * W;
    c.moveTo(x, 0);
    c.lineTo(x, H);
  }
  c.stroke();
  c.setLineDash([0, 0], 0);

  // 2. 绘制色块 (填满行高，无间隙)
  const ROW_COUNT = 4;
  const rowHeight = H / ROW_COUNT;

  props.segments.forEach((seg) => {
    const conf = STAGE_CONFIG[seg.stage] || STAGE_CONFIG.light;

    const x = (seg.start / totalDuration) * W;
    const w = ((seg.end - seg.start) / totalDuration) * W;

    // 【关键修改】宽度 +1，确保消除左右缝隙
    const drawW = Math.max(1, w + 1);

    // 【关键修改】高度填满 rowHeight，确保上下紧密相连
    const y = conf.row * rowHeight;
    const h = rowHeight; // 严丝合缝，无间隙

    c.setFillStyle(conf.color);
    c.fillRect(x, y, drawW, h);
  });

  // 3. 选中线
  if (selectedIndex.value >= 0) {
    const seg = props.segments[selectedIndex.value];
    const midMin = (seg.start + seg.end) / 2;
    const lineX = (midMin / totalDuration) * W;

    c.beginPath();
    c.setStrokeStyle('#333333');
    c.setLineWidth(1.5); // 稍微细一点，配合小图表
    c.moveTo(lineX, 0);
    c.lineTo(lineX, H);
    c.stroke();
  }

  // 4. 底线
  c.beginPath();
  c.setStrokeStyle('#EEEEEE');
  c.setLineWidth(1);
  c.moveTo(0, H);
  c.lineTo(W, H);
  c.stroke();

  c.draw();
}

function onTouch(e) {
  const x = e.touches[0].x;
  const W = canvasWidth.value;
  const totalDuration = props.segments[props.segments.length - 1].end;
  
  let clickMin = (x / W) * totalDuration;
  if (clickMin < 0) clickMin = 0;
  if (clickMin >= totalDuration) clickMin = totalDuration - 0.01;

  const idx = props.segments.findIndex(s => clickMin >= s.start && clickMin < s.end);
  if (idx !== -1 && idx !== selectedIndex.value) {
    selectedIndex.value = idx;
    updateInfo(idx);
    draw();
  }
}

function onTouchEnd() {}

function updateInfo(idx) {
  const seg = props.segments[idx];
  const conf = STAGE_CONFIG[seg.stage];
  const dur = seg.end - seg.start;
  currInfo.value = {
    stageName: conf.name,
    startTime: addMinutes(props.startClock, seg.start),
    endTime: addMinutes(props.startClock, seg.end),
    duration: (dur / 60).toFixed(2) + 'H'
  };
}

function addMinutes(time, mins) {
  const [h, m] = time.split(':').map(Number);
  let t = h * 60 + m + mins;
  t = ((t % 1440) + 1440) % 1440;
  return `${Math.floor(t/60).toString().padStart(2,'0')}:${(t%60).toString().padStart(2,'0')}`;
}

watch(() => props.segments, draw, { deep: true });
onMounted(() => setTimeout(initCanvas, 100));
</script>

<style scoped>
.sleep-card {
  background-color: #fff;
  width: 100%;
  padding: 16rpx 0; /* 减小一点外部 padding */
  box-sizing: border-box;
}

.header-info {
  height: 40rpx; /* 头部也做小一点 */
  margin-bottom: 8rpx;
  display: flex;
  align-items: center;
  padding: 0 24rpx;
}

.info-content { display: flex; align-items: baseline; gap: 12rpx; }
.info-stage { font-size: 28rpx; font-weight: bold; color: #333; }
.info-time { font-size: 24rpx; color: #888; font-family: Arial, sans-serif; }
.info-duration { font-size: 28rpx; font-weight: bold; color: #333; }
.info-placeholder { font-size: 24rpx; color: #aaa; }

.canvas-box {
  width: 100%;
}
.canvas {
  width: 100%;
  height: 100%;
}

.x-axis {
  display: flex;
  justify-content: space-between;
  font-size: 22rpx;
  color: #999;
  margin-top: 8rpx;
  margin-bottom: 20rpx;
  padding: 0 24rpx;
}

.legend-row {
  display: flex;
  justify-content: center;
  gap: 24rpx; /* 间距紧凑一点 */
  padding-top: 12rpx;
  border-top: 1rpx solid #F8F8F8;
  margin: 0 24rpx;
}

.legend-item { display: flex; align-items: center; gap: 6rpx; }
.legend-color { width: 20rpx; height: 10rpx; border-radius: 2rpx; }
.legend-text { font-size: 22rpx; color: #666; }
</style>