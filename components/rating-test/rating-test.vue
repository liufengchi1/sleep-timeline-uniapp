<template>
  <view class="card">
    <view class="row">
      <!-- 左侧图标 -->
      <view class="icon-wrap">
        <slot name="icon">
          <view class="icon">♡</view>
        </slot>
      </view>

      <!-- 左侧：历史 -->
      <view class="left">
        <text class="title muted">{{ leftTitle }}</text>
        <view class="value-row">
          <text class="time muted">{{ historyText }}</text>
          <text v-if="unit" class="unit muted">{{ unit }}</text>
        </view>
      </view>

      <!-- 中间小折线 -->
      <view class="spark-wrap">
        <canvas
          class="spark"
          :canvas-id="sparkId"
          :id="sparkId"
          :style="{ width: sparkW + 'px', height: sparkH + 'px' }"
        />
      </view>

      <!-- 右侧：今日 + 变化 -->
      <view class="right">
        <text class="title">{{ rightTitle }}</text>
        <view class="today-row">
          <view class="value-row">
            <text class="time">{{ todayText }}</text>
            <text v-if="unit" class="unit">{{ unit }}</text>
          </view>

          <view class="badge" :class="trendClass" v-if="showBadge">
            <text class="badge-text">{{ badgeText }}</text>
            <text class="badge-arrow">{{ badgeArrow }}</text>
          </view>
        </view>
      </view>
    </view>

    <view class="dash"  v-if="footerText"></view>

    <view v-if="footerText" class="footer muted">
      {{ footerText }}
    </view>
  </view>
</template>

<script setup>
import { computed, onMounted, watch, getCurrentInstance, nextTick } from "vue";

// ==================== 组件属性定义 ====================
const props = defineProps({
  // 文案类属性
  leftTitle: { type: String, required: true },      // 左侧标题（如"历史心率区间2-3"）
  rightTitle: { type: String, required: true },     // 右侧标题（如"今日心率区间2-3"）
  footerText: { type: String, default: "" },       // 底部说明文字（如"心率区间2-3（80-120）"）

  // 数据值（必填）
  todayValue: { type: Number, required: true },    // 今日数值（分钟数或具体数值）
  historyValue: { type: Number, required: true },  // 历史数值（分钟数或具体数值）

  // 显示格式
  valueType: { type: String, default: "duration" }, // 值类型："duration"(时长，分钟转H:MM格式) 或 "number"(数字，带千分位)
  unit: { type: String, default: "" },              // 单位显示："H" / "步" / "cl" / "bpm" 等

  // 徽章(badge)设置
  showZeroBadge: { type: Boolean, default: false }, // 持平时是否显示徽章（默认不显示）
  percentDigits: { type: Number, default: 0 },      // 百分比小数位数：0=整数, 1=一位小数, 2=两位小数

  // 折线图设置
  sparkW: { type: Number, default: 60 },            // 折线图宽度（像素）
  sparkH: { type: Number, default: 24 },            // 折线图高度（像素）
  upColor: { type: String, default: "#39D98A" },    // 上升趋势颜色（绿色）
  downColor: { type: String, default: "#FF8A00" },  // 下降趋势颜色（橙色）
  flatColor: { type: String, default: "rgba(255,255,255,0.35)" }, // 持平颜色
  sparkTrend: { type: String, default: "auto" },    // 折线趋势："up"(上升) / "down"(下降) / "flat"(持平) / "auto"(自动根据数据计算)

  // 数值舍入策略
  rounding: { type: String, default: "round" },     // 舍入方式："round"(四舍五入) / "floor"(向下取整) / "ceil"(向上取整)
});

const instance = getCurrentInstance();              // 获取当前组件实例（用于 canvas 绘制）
const sparkId = `spark_${Math.random().toString(36).slice(2)}`; // 生成唯一的 canvas ID


/**
 * 将数值限制在指定范围内
 * @param {Number} v - 要限制的值
 * @param {Number} min - 最小值
 * @param {Number} max - 最大值
 * @returns {Number} 限制后的值
 */
function clamp(v, min, max) {
  return Math.max(min, Math.min(max, v));
}

/**
 * 将分钟数转换为 H:MM 格式
 * 例如：528分钟 -> "8:48"，68分钟 -> "1:08"
 * @param {Number} mins - 分钟数
 * @returns {String} 格式化后的时间字符串
 */
function minutesToText(mins) {
  const m = Math.max(0, Math.round(mins));  // 确保不为负数并四舍五入
  const h = Math.floor(m / 60);             // 计算小时数
  const r = m % 60;                         // 计算剩余分钟数
  return `${h}:${String(r).padStart(2, "0")}`;  // 格式化为 H:MM
}

/**
 * 将数字格式化为带千分位的字符串
 * 例如：3181 -> "3,181"，5173 -> "5,173"
 * @param {Number} n - 要格式化的数字
 * @returns {String} 格式化后的字符串
 */
function formatNumber(n) {
  const v = Number.isFinite(n) ? n : 0;     // 确保是有效数字
  return Math.round(v).toLocaleString("en-US");  // 转为千分位格式
}

/**
 * 根据 valueType 格式化值
 * - duration 类型：调用 minutesToText 转为 H:MM
 * - number 类型：调用 formatNumber 添加千分位
 * @param {Number} v - 要格式化的值
 * @returns {String} 格式化后的字符串
 */
function formatValue(v) {
  if (props.valueType === "duration") return minutesToText(v);
  return formatNumber(v);
}


/**
 * 计算今日相对于历史的变化百分比
 * 例如：历史500，今日600 -> +20%
 *      历史500，今日400 -> -20%
 *      历史0，今日不为0 -> +100%（特殊情况处理）
 */
const deltaPercent = computed(() => {
  const t = props.todayValue;
  const h = props.historyValue;

  // 历史值为0的特殊处理
  if (h <= 0) {
    if (t <= 0) return 0;    // 两个都是0，变化为0
    return 100;              // 历史0，今日不为0，算作+100%
  }
  return ((t - h) / h) * 100;  // 正常计算百分比
});

/**
 * 判断趋势方向
 * - "up": 上涨（deltaPercent > 0）
 * - "down": 下降（deltaPercent < 0）
 * - "flat": 持平（deltaPercent ≈ 0）
 */
const trend = computed(() => {
  const p = deltaPercent.value;
  if (p > 0.000001) return "up";      // 上涨
  if (p < -0.000001) return "down";   // 下降
  return "flat";                       // 持平（使用很小的阈值避免浮点数误差）
});

/**
 * 判断是否显示徽章(badge)
 * - 持平时：根据 showZeroBadge 属性决定
 * - 有变化时：始终显示
 */
const showBadge = computed(() => {
  if (trend.value === "flat") return props.showZeroBadge;
  return true;  // 有变化就显示
});

/**
 * 应用舍入策略
 * - "floor": 向下取整（Math.floor）
 * - "ceil": 向上取整（Math.ceil）
 * - "round": 四舍五入（Math.round，默认）
 */
function applyRounding(x) {
  if (props.rounding === "floor") return Math.floor(x);
  if (props.rounding === "ceil") return Math.ceil(x);
  return Math.round(x);
}

/**
 * 生成徽章显示的文字（百分比）
 * 例如：15%、15.5%、15.55%（根据 percentDigits 控制）
 */
const badgeText = computed(() => {
  const p = Math.abs(deltaPercent.value);           // 取绝对值
  const d = clamp(props.percentDigits, 0, 2);       // 限制小数位数为0-2位
  if (d === 0) return `${applyRounding(p)}%`;       // 整数：15%
  return `${p.toFixed(d)}%`;                        // 小数：15.5%
});

/**
 * 生成徽章显示的箭头符号
 * - 上涨：↑
 * - 下降：↓
 * - 持平：–
 */
const badgeArrow = computed(() => {
  if (trend.value === "up") return "↑";
  if (trend.value === "down") return "↓";
  return "–";
});

/**
 * 返回趋势对应的CSS类名
 * 用于控制徽章的颜色样式
 */
const trendClass = computed(() => {
  if (trend.value === "up") return "up";
  if (trend.value === "down") return "down";
  return "flat";
});

/**
 * 格式化今日数值（用于显示）
 */
const todayText = computed(() => formatValue(props.todayValue));

/**
 * 格式化历史数值（用于显示）
 */
const historyText = computed(() => formatValue(props.historyValue));


/**
 * 绘制小折线图（轻量级实现，适配小程序）
 * 使用原生 Canvas API，不依赖第三方图表库
 */
function drawSpark() {
  const ctx = uni.createCanvasContext(sparkId, instance?.proxy); // 创建 canvas 绘图上下文
  const w = props.sparkW;  // canvas 宽度
  const h = props.sparkH;  // canvas 高度

  // 清空画布
  ctx.clearRect(0, 0, w, h);

  // 确定折线趋势方向
  let t = props.sparkTrend;
  if (t === "auto") t = trend.value;  // 如果设置为 auto，则根据实际数据趋势

  // 根据趋势选择颜色
  const color =
    t === "up" ? props.upColor :
    t === "down" ? props.downColor :
    props.flatColor;

  // 定义折线的4个关键点坐标 [x, y]
  // x: 0-1（0=最左，1=最右）
  // y: 0-1（0=最顶，1=最底）
  const pts = [];
  if (t === "up") {
    // 上升趋势：从左下到右上
    pts.push([0.00, 0.90], [0.32, 0.48], [0.65, 0.50], [0.98, 0.22]);
  } else if (t === "down") {
    // 下降趋势：从左上到右下
    pts.push([0.00, 0.18], [0.32, 0.48], [0.65, 0.46], [0.98, 0.75]);
  } else {
    // 持平：水平直线
    pts.push([0.00, 0.50], [0.32, 0.50], [0.65, 0.50], [0.98, 0.50]);
  }

  // 开始绘制
  ctx.save();                           // 保存当前状态
  ctx.setStrokeStyle(color);            // 设置线条颜色
  ctx.setLineWidth(3);                  // 设置线条宽度
  ctx.setLineCap("round");              // 线条端点圆角
  ctx.setLineJoin("round");             // 线条连接处圆角

  ctx.beginPath();                      // 开始路径
  pts.forEach((p, i) => {
    const x = p[0] * w;                 // 转换x坐标为实际像素
    const y = p[1] * h;                 // 转换y坐标为实际像素
    if (i === 0) ctx.moveTo(x, y);      // 第一个点：移动到起点
    else ctx.lineTo(x, y);              // 后续点：连线到该点
  });
  ctx.stroke();                         // 描边（绘制线条）
  ctx.restore();                        // 恢复状态

  ctx.draw();                           // 渲染到画布（小程序专用方法）
}

/**
 * 组件挂载后绘制折线图
 * 等待 DOM 更新完成后再绘制，确保 canvas 已渲染
 */
onMounted(async () => {
  await nextTick();
  drawSpark();
});

/**
 * 监听数据变化，重新绘制折线图
 * 当今日值、历史值、趋势或颜色变化时，自动更新折线
 */
watch(
  () => [props.todayValue, props.historyValue, props.sparkTrend, props.upColor, props.downColor, props.flatColor],
  async () => {
    await nextTick();
    drawSpark();
  }
);
</script>

<style scoped>
.card {
  width: 100%;
  background: rgba(255,255,255,0.06);
  border-radius: 18rpx;
  padding: 20rpx 24rpx;
  box-sizing: border-box;
}

.row {
  display: flex;
  align-items: center;
}

.icon-wrap {
  width: 48rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 12rpx;
}

.icon {
  width: 40rpx;
  height: 40rpx;
  border: 2rpx solid rgba(255,255,255,0.9);
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(255,255,255,0.9);
  font-size: 20rpx;
  line-height: 1;
}

.left, .right {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.left {
  flex: 1;
}

.right {
  flex: 1;
  align-items: flex-start;
}

.title {
  font-size: 22rpx;
  line-height: 32rpx;
  margin-bottom: 8rpx;
  color: rgba(255,255,255,0.92);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.muted {
  color: rgba(255,255,255,0.55);
}

.value-row {
  display: flex;
  align-items: flex-end;
}

.time {
  font-size: 24rpx;
  line-height: 30rpx;
  font-weight: 600;
  color: rgba(255,255,255,0.92);
}

.unit {
  margin-left: 6rpx;
  font-size: 20rpx;
  line-height: 26rpx;
  color: rgba(255,255,255,0.55);
}

/* ✅ 关键：中间折线固定列宽，左右对称 */
.spark-wrap {
  flex: 0 0 160rpx;       /* 你想更近就改小：140rpx */
  display: flex;
  justify-content: center;
  align-items: center;
}

.spark {
  display: block;
}

.today-row {
  display: flex;
  align-items: center;
  gap: 10rpx;
}

.badge {
  padding: 6rpx 12rpx;
  border-radius: 999rpx;
  border: 2rpx solid transparent;
  display: flex;
  align-items: center;
  gap: 6rpx;
}

.badge-text,
.badge-arrow {
  font-size: 20rpx;
  font-weight: 700;
}

/* 上涨 */
.badge.up {
  border-color: rgba(57,217,138,0.7);
  background: rgba(57,217,138,0.12);
  color: rgba(57,217,138,0.95);
}

/* 下降 */
.badge.down {
  border-color: rgba(255,138,0,0.7);
  background: rgba(255,138,0,0.12);
  color: rgba(255,138,0,0.95);
}

/* 持平 */
.badge.flat {
  border-color: rgba(255,255,255,0.25);
  background: rgba(255,255,255,0.08);
  color: rgba(255,255,255,0.75);
}

.dash {
  margin-top: 22rpx;
  height: 2rpx;
  width: 100%;
  background: rgba(255,255,255,0.10);
  border-radius: 999rpx;
}

.footer {
  margin-top: 16rpx;
  text-align: center;
  font-size: 20rpx;
  letter-spacing: 1rpx;
}
</style>
