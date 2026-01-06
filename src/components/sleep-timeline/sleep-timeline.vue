<template>
  <view class="sleep-timeline-wrapper">
    <!-- 选中信息展示 -->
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

    <view class="canvas-wrapper" :style="{ height: height + 'px' }">
      <canvas
        canvas-id="stCanvas"
        id="stCanvas"
        class="canvas"
        @touchmove="onTouchMove"
        @touchstart="onTouchStart"
        @touchend="onTouchEnd"
      ></canvas>
    </view>

    <!-- 颜色图例 -->
    <view class="legend-row">
      <view class="legend-item" v-for="(item, key) in LEGEND_CONFIG" :key="key">
        <view class="legend-color" :style="{ backgroundColor: item.color }"></view>
        <text class="legend-text">{{ item.name }}</text>
      </view>
    </view>
  </view>
</template>

<script setup>

// 睡眠阶段配置表：定义每个阶段的名称、颜色和显示层级
// level: 0=最底层(深睡), 3=最顶层(清醒)
const STAGE = {
  deep: { name: "深睡", color: "#420080", level: 0 },
  light: { name: "浅睡", color: "#8400FF", level: 1 },
  rem: { name: "快速眼动", color: "#C1B1F8", level: 2 },
  wake: { name: "清醒", color: "#DDEFF7", level: 3 }
};

// 图例配置
const LEGEND_CONFIG = {
  deep: STAGE.deep,
  light: STAGE.light,
  rem: STAGE.rem,
  wake: STAGE.wake
};

// 缓动函数：让动画从快到慢，产生自然的减速效果
// t: 进度值 0~1
function easeOutCubic(t) {
  return 1 - Math.pow(1 - t, 3);
}

// 时间计算工具函数：在起始时间上增加指定的分钟数
// clockStr: 起始时间，格式 "HH:MM"
// addMin: 要增加的分钟数（可以是负数）
// 返回: 新时间，格式 "HH:MM"
function addMinutesToClock(clockStr, addMin) {
  const [hh, mm] = clockStr.split(":").map(n => parseInt(n, 10));
  const base = hh * 60 + mm;
  let v = base + addMin;
  // 处理跨天情况（确保结果是正数）
  v = ((v % (24 * 60)) + (24 * 60)) % (24 * 60);
  const H = String(Math.floor(v / 60)).padStart(2, "0");
  const M = String(v % 60).padStart(2, "0");
  return `${H}:${M}`;
}


import { ref, watch, onMounted, getCurrentInstance } from 'vue';

// Props: 组件接收的属性
const props = defineProps({
  segments: {
    type: Array,
    default: () => []
    // 数据格式: [{ start: 0, end: 25, stage: "light" }, ...]
    // start/end: 相对于起始时间的分钟数
    // stage: 睡眠阶段类型 (deep/light/rem/wake)
  },
  startClock: {
    type: String,
    default: "00:00"
    // 起始时间，格式 "HH:MM"
  },
  height: {
    type: Number,
    default: 320
    // Canvas 的高度（单位：像素）
  },
  autoplay: {
    type: Boolean,
    default: false
    // 是否自动播放入场动画
  }
});

// Emits: 组件触发的事件
const emit = defineEmits(['change']);
  // change 事件：用户点击某个睡眠段时触发
  // 参数: { index, seg, stageName, startClock, endClock }

// 在顶层获取组件实例（用于 uni.createSelectorQuery）
const instance = getCurrentInstance();

// 选中状态和信息
const selectedIndex = ref(-1);  // 当前选中的睡眠段索引，-1 表示未选中
const isTouching = ref(false);  // 用户是否正在触摸
const currInfo = ref(null);  // 当前选中的睡眠段信息

// Canvas 相关状态
const canvas = ref(null);       // Canvas DOM 元素
const ctx = ref(null);          // Canvas 2D 绘图上下文
const size = ref(null);         // Canvas 的宽高信息 { w, h }
const _ready = ref(false);      // Canvas 是否已初始化完成
const _progress = ref(1);       // 入场动画的进度 0~1
const _raf = ref(null);         // 动画帧定时器 ID
const _hitRects = ref([]);      // 每个睡眠段的位置信息（用于触摸检测）


/**
 * 初始化 Canvas (使用旧版 Canvas API,避免滚动偏移)
 * 1. 获取 Canvas 上下文
 * 2. 保存绘图上下文和尺寸信息
 */
async function initCanvas() {
  if (!instance) {
    console.error('[SleepTimeline] 无法获取组件实例');
    return;
  }

  // 使用旧版 Canvas API
  const context = uni.createCanvasContext('stCanvas', instance?.proxy);

  // 获取 Canvas 实际尺寸
  const sysInfo = uni.getWindowInfo();
  const h = props.height;

  // 使用 selector query 获取 canvas 元素的实际宽度
  const query = uni.createSelectorQuery().in(instance.proxy);
  query.select('#stCanvas').boundingClientRect();
  query.exec((res) => {
    if (res && res[0]) {
      const w = res[0].width;  // 使用实际宽度
      console.log('Canvas 实际尺寸:', { w, h, windowWidth: sysInfo.windowWidth });

      // 保存到响应式状态
      ctx.value = context;
      size.value = { w, h };
      _ready.value = true;

      // 初始化完成后立即渲染
      render(_progress.value ?? 1);
    } else {
      // 降级方案：使用窗口宽度
      console.warn('[SleepTimeline] 无法获取 Canvas 尺寸,使用窗口宽度作为降级方案');
      const w = sysInfo.windowWidth;
      ctx.value = context;
      size.value = { w, h };
      _ready.value = true;
      render(_progress.value ?? 1);
    }
  });
}

/**
 * 播放入场动画
 * 使用缓动函数从左到右逐渐展开时间线
 */
function playIn() {
  // 如果不需要自动播放，直接显示完整时间线
  if (!props.autoplay) {
    _progress.value = 1;
    render(1);
    return;
  }

  const duration = 650;  // 动画时长 650ms
  const start = Date.now();

  // 动画帧函数
  const tick = () => {
    const t = Date.now() - start;
    const p = Math.min(1, t / duration);  // 计算进度 0~1
    const eased = easeOutCubic(p);        // 应用缓动函数
    _progress.value = eased;
    render(eased);                        // 根据进度渲染

    // 如果动画未完成，继续下一帧
    if (p < 1) {
      _raf.value = setTimeout(tick, 16);  // 约 60fps
    }
  };

  clearTimeout(_raf.value);
  tick();
}

/**
 * 触摸开始：标记触摸状态并检测点击的睡眠段
 */
function onTouchStart(e) {
  isTouching.value = true;
  handleTouch(e);
}

/**
 * 触摸移动：持续检测点击的睡眠段
 */
function onTouchMove(e) {
  handleTouch(e);
}

/**
 * 触摸结束：触发 change 事件，通知父组件用户选择的睡眠段
 */
function onTouchEnd() {
  isTouching.value = false;
  const sel = selectedIndex.value;

  if (sel >= 0) {
    const seg = props.segments[sel];
    const stageInfo = STAGE[seg.stage];
    const startClock = addMinutesToClock(props.startClock, seg.start);
    const endClock = addMinutesToClock(props.startClock, seg.end);

    // 触发 change 事件
    emit("change", {
      index: sel,
      seg,
      stageName: stageInfo?.name || seg.stage,
      startClock,
      endClock
    });
  }
}

/**
 * 处理触摸检测
 * 1. 获取触摸点坐标
 * 2. 将 x 坐标转换为时间（分钟）
 * 3. 找到对应的睡眠段
 * 4. 如果选中了新的睡眠段，重新渲染
 */
function handleTouch(e) {
  const touch = e.touches && e.touches[0];
  if (!touch) return;

  const x = touch.x;
  const y = touch.y;

  const segs = props.segments || [];
  if (!segs.length || !size.value) return;

  const { w, h } = size.value;
  const paddingX = 14;
  const paddingTop = 12;
  const paddingBottom = 15; // 与 render 函数中的 paddingBottom 保持一致

  // 如果触摸点在时间线区域外，忽略
  if (x < paddingX || x > w - paddingX || y < paddingTop || y > h - paddingBottom) {
    return;
  }

  // 将 x 坐标转换为分钟数
  const usableW = w - paddingX * 2;
  const totalMinutes = segs[segs.length - 1].end;
  const touchMinutes = ((x - paddingX) / usableW) * totalMinutes;

  // 找到对应的睡眠段
  const hit = segs.findIndex(seg => touchMinutes >= seg.start && touchMinutes < seg.end);

  // 如果选中了睡眠段，更新选中状态并重新渲染（即使选中同一个段也更新，确保信息刷新）
  if (hit >= 0) {
    // 只有当索引真正改变时才重新渲染，但总是更新信息
    if (hit !== selectedIndex.value) {
      selectedIndex.value = hit;
      render(1);
    }
    updateInfo(hit);
  }
}

// 更新选中信息
function updateInfo(idx) {
  const seg = props.segments[idx];
  const stageInfo = STAGE[seg.stage];
  const dur = seg.end - seg.start;
  currInfo.value = {
    stageName: stageInfo?.name || seg.stage,
    startTime: addMinutesToClock(props.startClock, seg.start),
    endTime: addMinutesToClock(props.startClock, seg.end),
    duration: (dur / 60).toFixed(2) + 'H'
  };
}
// ============================================================================
// 核心渲染函数
// ============================================================================

/**
 * 渲染睡眠时间线
 * @param {number} progress - 渲染进度 0~1，用于入场动画（1=完整显示）
 *
 * 渲染步骤：
 * 1. 绘制背景
 * 2. 应用动画裁剪区域（根据 progress）
 * 3. 绘制所有睡眠段的彩色矩形
 * 4. 绘制选中状态的指示线和圆点
 * 5. 绘制时间刻度标签
 * 6. 绘制网格参考线
 */
function render(progress = 1) {
  if (!ctx.value || !size.value) return;

  const context = ctx.value;
  const { w, h } = size.value;
  const segs = props.segments || [];

  // 如果没有数据，清空 Canvas
  if (!segs.length) {
    context.clearRect(0, 0, w, h);
    return;
  }

  // ========== 布局参数 ==========
  const paddingX = 14;           // 左右边距
  const paddingTop = 12;         // 顶部边距
  const paddingBottom = 15;      // 底部边距（为时间标签预留空间）
  const chartH = h - paddingTop - paddingBottom;  // 图表高度
  const usableW = w - paddingX * 2;              // 可用宽度

  // 睡眠段层级布局（4个阶段分4行显示，层与层完全紧密相连）
  const levels = 5;                   // 总共 4 个层级
  const bottomGap = 8;                // 底部间隙（避免穿过横线）
  const effectiveChartH = chartH - bottomGap;  // 有效图表高度
  const bandH = effectiveChartH / levels;      // 每层高度
  const blockH = bandH;               // 睡眠块高度 = 每层高度（完全填满，消除间隙）
  const blockPad = 0;                 // 无偏移，从顶部开始
  const gap = 0;                      // 层级间距（设为0）

  // 清空并绘制白色背景
  context.clearRect(0, 0, w, h);
  context.setFillStyle("#ffffff");
  context.fillRect(0, 0, w, h);

  const totalMinutes = segs[segs.length - 1].end;  // 总睡眠时长（分钟）

  // ========== 第1步：应用动画裁剪区域 ==========
  context.save();
  context.beginPath();
  context.rect(0, 0, paddingX + usableW * progress, h);
  context.clip();

  const rects = [];  // 保存每个睡眠段的位置信息

  // ========== 第2步：绘制所有睡眠段 ==========
  for (let i = 0; i < segs.length; i++) {
    const seg = segs[i];
    const st = STAGE[seg.stage] || { name: seg.stage, color: "#999", level: 1 };

    // 计算睡眠段的位置
    const x0 = paddingX + (seg.start / totalMinutes) * usableW;  // 左边 x 坐标
    const x1 = paddingX + (seg.end / totalMinutes) * usableW;    // 右边 x 坐标
    const row = levels - 1 - st.level;                           // 根据 level 决定在哪一行
    const yBandTop = paddingTop + row * (bandH + gap);           // 该行的顶部 y 坐标
    const y0 = yBandTop + blockPad;                              // 睡眠段的顶部 y 坐标

    const segW = Math.max(1, x1 - x0);  // 睡眠段宽度（至少 1px）

    // 绘制睡眠段矩形
    context.setFillStyle(st.color);
    context.fillRect(x0, y0, segW, blockH);

    // 保存位置信息，用于后续绘制选中效果和触摸检测
    rects.push({ x: x0, y: y0, w: segW, h: blockH });
  }

  // ========== 第3步：绘制选中指示 ==========
  // 动态计算网格间隔,确保显示约5-6条网格线
  const targetGridCount = 5; // 目标网格线数量
  const gridInterval = Math.ceil(totalMinutes / targetGridCount / 60) * 60; // 向上取整到最近的60分钟倍数

  const [startHH, startMM] = props.startClock.split(":").map(n => parseInt(n, 10));
  const startTotalMinutes = startHH * 60 + startMM;
  let firstGridMinutes = gridInterval - (startTotalMinutes % gridInterval);
  if (firstGridMinutes === gridInterval) firstGridMinutes = 0;

  const sel = selectedIndex.value;
  if (sel >= 0 && rects[sel]) {
    const r = rects[sel];

    context.save();

    const centerX = r.x + r.w / 2;

    // 绘制垂直指示线（在横线处停止）
    context.setStrokeStyle("rgba(100, 100, 100, 0.7)");
    context.setLineWidth(2);
    context.beginPath();
    context.moveTo(centerX, paddingTop - 8);
    context.lineTo(centerX, h - paddingBottom - 8);  // 在横线处停止
    context.stroke();

    context.restore();
  }

  context.restore();  // 恢复动画裁剪前的状态

  // ========== 第4步：绘制时间刻度标签 ==========

  context.setFillStyle("#000000");
  context.setFontSize(14);
  context.setTextAlign("left");
  context.setTextBaseline("middle");

  // 左端标签（起始时间）- 靠近左边缘
  const leftLabel = props.startClock;
  const leftTimeY = h - paddingBottom / 2;
  context.fillText(leftLabel, paddingX - 10, leftTimeY);  // 向左偏移10px,更靠近左��缘

  // 右端标签（结束时间）- 靠近右边缘
  const rightLabel = addMinutesToClock(props.startClock, totalMinutes);
  context.setTextAlign("right");
  const rightTimeX = paddingX + usableW + 10;  // 向右偏移10px,更靠近右边缘
  context.fillText(rightLabel, rightTimeX, leftTimeY);

  console.log('绘制时间标签:', { leftLabel, rightLabel, leftTimeY, rightTimeX, h, w, paddingBottom });

  // 生成中间网��点（不显示时间标签，只用于绘制网格线）
  const middleLabels = [];
  for (let min = firstGridMinutes; min < totalMinutes; min += gridInterval) {
    const gridX = paddingX + (min / totalMinutes) * usableW;
    middleLabels.push({ min, gridX });
  }

  // ========== 第5步：绘制网格参考线 ==========

  // 第一个睡眠段结束位置的线
  if (segs.length > 0) {
    const firstSegEndX = paddingX + (segs[0].end / totalMinutes) * usableW;
    context.setStrokeStyle("rgba(0, 0, 0, 0.2)");
    context.setLineWidth(1);
    context.beginPath();
    context.moveTo(firstSegEndX, paddingTop);
    context.lineTo(firstSegEndX, h - paddingBottom - 8);
    context.stroke();
  }

  // 中间网格线（绘制所有网格点）- 细线
  context.setStrokeStyle("rgba(0, 0, 0, 0.1)");
  context.setLineWidth(1);

  for (const label of middleLabels) {
    const gridX = label.gridX;
    context.beginPath();
    context.moveTo(gridX, paddingTop);
    context.lineTo(gridX, h - paddingBottom - 8);
    context.stroke();
  }

  // 绘制时间标签区域的底线
  const timeLineY = h - paddingBottom - 8;
  context.setStrokeStyle("#EEEEEE");
  context.setLineWidth(1);
  context.beginPath();
  context.moveTo(0, timeLineY);
  context.lineTo(w, timeLineY);
  context.stroke();

  console.log('绘制网格线和时间标签完成:', { leftLabel, rightLabel, gridCount: middleLabels.length });

  // 保存睡眠段位置信息到响应式状态
  _hitRects.value = rects;

  // 绘制到屏幕 (旧版 Canvas API 需要)
  context.draw();
}

// ============================================================================
// 监听 Props 变化
// ============================================================================

// 监听 segments 数据变化，自动重新渲染
watch(() => props.segments, () => {
  if (_ready.value) render(_progress.value ?? 1);
});

// 监听起始时间变化，自动重新渲染
watch(() => props.startClock, () => {
  if (_ready.value) render(_progress.value ?? 1);
});

// ============================================================================
// 生命周期钩子
// ============================================================================

// 组件挂载后初始化 Canvas 并播放入场动画
onMounted(() => {
  setTimeout(async () => {
    await initCanvas();
    playIn();
  }, 0);
});
</script>

<style scoped>
.sleep-timeline-wrapper {
  width: 100%;
}

.header-info {
  height: 40rpx;
  margin-bottom: 8rpx;
  display: flex;
  align-items: center;
  padding: 0 24rpx;
}

.info-content {
  display: flex;
  align-items: baseline;
  gap: 12rpx;
}

.info-stage {
  font-size: 28rpx;
  font-weight: bold;
  color: #333;
}

.info-time {
  font-size: 24rpx;
  color: #888;
  margin-left: 16rpx;
  font-family: Arial, sans-serif;
}

.info-duration {
  font-size: 28rpx;
  font-weight: bold;
  margin-left: 20rpx;
  color: #333;
}

.info-placeholder {
  font-size: 24rpx;
  color: #aaa;
}

.canvas-wrapper {
  width: 100%;
}

.canvas {
  width: 100%;
  height: 100%;
  border-radius: 16rpx;
}

.legend-row {
  display: flex;
  justify-content: center;
  gap: 24rpx;
  padding-top: 12rpx;
  margin-top: 8rpx;
  border-top: 1rpx solid #F8F8F8;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 10rpx;
}

.legend-color {
  width: 32rpx;
  height: 16rpx;
  border-radius: 4rpx;
}

.legend-text {
  font-size: 26rpx;
  color: #666;
}
</style>
