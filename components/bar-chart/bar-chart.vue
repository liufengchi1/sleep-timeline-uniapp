<template>
  <view class="chart-container">
    <view class="chart-header">
      <view class="title">{{ title }}</view>
      <view v-if="averageDisplay" class="average-display">
        <text class="average-line">——</text>
        <text class="average-value">{{ averageDisplay }}</text>
      </view>
      <view v-if="type === 'stacked' && legend" class="legend-box">
        <view v-for="(item, index) in legend" :key="index" class="legend-item">
          <view class="dot" :style="{ backgroundColor: colors[index] }"></view>
          <view class="label">{{ item }}</view>
        </view>
      </view>
    </view>

    <!-- Canvas 绘制柱状图 -->
    <canvas
      :canvas-id="canvasId"
      :id="canvasId"
      class="echarts-canvas"
    />
  </view>
</template>

<script setup>
import { onMounted, watch, onUnmounted, getCurrentInstance, nextTick, ref, computed } from 'vue';

const props = defineProps({
  title: { type: String, required: true },
  type: { type: String, default: 'single' },
  colors: { type: Array, default: () => ['#2491FF'] },
  legend: { type: Array, default: () => [] },
  chartData: { type: Array, required: true },
  // 是否显示平均值虚线
  showAverage: { type: Boolean, default: false },
  // 平均值,不传则自动计算
  average: { type: Number, default: null },
  // 高亮配置 - 只需要传递柱子颜色,其他自动高亮
  highlight: {
    type: Object,
    default: () => ({
      barColor: '#4DA6FF',        // 单柱模式下今天的高亮柱子颜色
      barColors: null             // 堆叠模式下今天的高亮柱子颜色数组,可选
    })
  }
});

// 计算平均值显示
const averageDisplay = computed(() => {
  // 如果不显示平均值,直接返回null
  if (!props.showAverage) {
    return null;
  }

  let avgValue = null;

  if (props.average !== null) {
    // 手动指定了平均值
    avgValue = props.average;
  } else {
    // 自动计算平��值 - 所有数据的总和除以数据个数
    const total = props.chartData.reduce((sum, item) => {
      return sum + item.values.reduce((a, b) => a + b, 0);
    }, 0);

    const count = props.chartData.length;

    if (count > 0) {
      avgValue = total / count;
    }
  }

  return avgValue !== null ? avgValue.toFixed(1) : null;
});

const instance = getCurrentInstance();
const canvasId = `bar_chart_${Math.random().toString(36).slice(2)}`;
let canvasContext = null;
const canvasWidth = ref(0);
const canvasHeight = ref(220);

// 配置参数
const config = {
  paddingTop: 40,
  paddingBottom: 50,
  paddingLeft: 10,
  paddingRight: 10,
  barWidth: 12,
  barGap: 20,
  maxValue: 0
};

// 计算最大值
function calculateMaxValue() {
  let max = 0;
  props.chartData.forEach(item => {
    const sum = item.values.reduce((a, b) => a + b, 0);
    if (sum > max) max = sum;
  });
  return max > 0 ? max * 1.2 : 10;
}

// 判断是否是今天
function isToday(item, index) {
  return item.date === '今天' || index === props.chartData.length - 1;
}

// 绘制柱状图
function drawChart() {
  if (!canvasContext) {
    canvasContext = uni.createCanvasContext(canvasId, instance?.proxy);
  }

  const ctx = canvasContext;
  const width = canvasWidth.value;
  const height = canvasHeight.value;

  // 清空画布
  ctx.clearRect(0, 0, width, height);

  // 计算绘图区域
  const chartWidth = width - config.paddingLeft - config.paddingRight;
  const chartHeight = height - config.paddingTop - config.paddingBottom;
  const maxValue = calculateMaxValue();

  // 如果有平均值,先绘制平均值虚线
  if (averageDisplay.value && props.type === 'single') {
    const averageValue = parseFloat(averageDisplay.value);
    const averageY = config.paddingTop + chartHeight - (averageValue / maxValue) * chartHeight;

    // 绘制虚线
    ctx.beginPath();
    ctx.setLineDash([5, 5]); // 虚线模式:5px实线,5px空白
    ctx.setStrokeStyle('#888');
    ctx.setLineWidth(1);
    ctx.moveTo(config.paddingLeft, averageY);
    ctx.lineTo(config.paddingLeft + chartWidth, averageY);
    ctx.stroke();
    ctx.setLineDash([]); // 重置为实线
  }

  // 计算每个数据点的 x 坐标
  const dataCount = props.chartData.length;
  const itemWidth = chartWidth / dataCount;

  // 绘制数据
  props.chartData.forEach((item, index) => {
    const x = config.paddingLeft + itemWidth * index + (itemWidth - config.barWidth) / 2;
    const today = isToday(item, index);

    if (props.type === 'single') {
      // 单柱模式
      const value = item.values[0];
      let barHeight = (value / maxValue) * chartHeight;

      // 当值为0时,显示一个最小高度的柱子(小头)
      const minBarHeight = 6; // 0值的最小显示高度
      const minNonZeroHeight = 10; // 非0值的最小显示高度

      if (value === 0) {
        barHeight = minBarHeight;
      } else if (barHeight < minNonZeroHeight) {
        // 如果计算出来的高度太小,使用最小显示高度
        barHeight = minNonZeroHeight;
      }

      const y = config.paddingTop + chartHeight - barHeight;

      // 绘制圆角矩形 - 今天用高亮柱子颜色
      // 所有柱子都是顶部圆角,底部平的
      const barColor = today ? props.highlight.barColor : props.colors[0];
      drawRoundedRect(ctx, x, y, config.barWidth, barHeight, [6, 6, 0, 0], barColor);

      // 绘制数值标签 - 今天用白色,其他用���色
      // 根据数值大小动态调整字体大小
      const valueStr = value.toFixed(1);
      let fontSize = today ? 14 : 12;

      // 如果数值大于1000(4位数),减小字体
      if (value >= 1000) {
        fontSize = today ? 11 : 10;
      } else if (value >= 100) {
        fontSize = today ? 12 : 11;
      }

      ctx.setFillStyle(today ? '#FFFFFF' : '#888');
      ctx.setFontSize(fontSize);
      ctx.setTextAlign('center');
      ctx.fillText(valueStr, x + config.barWidth / 2, y - 5);
    } else {
      // 堆叠模式 - 需要反转数组顺序来绘制,让第一个值在上面
      let currentY = config.paddingTop + chartHeight;
      const reversedValues = [...item.values].reverse();

      reversedValues.forEach((value, reverseIndex) => {
        // 计算原始索引(反转前)
        const originalIndex = item.values.length - 1 - reverseIndex;
        // 原始索引用于获取颜色和判断0值
        let barHeight = (value / maxValue) * chartHeight;

        // 当值为0时,只在最下方的柱子(最后一个原始值)显示小头,其他的跳过
        if (value === 0) {
          if (originalIndex === 0) {
            // 最后���个柱子(下方),显示小头
            barHeight = 6; // 0值的最小显示高度
          } else {
            // 其他柱子跳过不绘制
            return;
          }
        }

        const y = currentY - barHeight;

        // 圆角设置 - 堆叠柱子只有最上方的柱子头部是圆的,其他都是平的
        let radius = [0, 0, 0, 0]; // 默认全部平的
        if (originalIndex === 0) {
          radius = [6, 6, 0, 0]; // 第一个值(最上方) - 顶部圆角,底部平
        }

        // 绘制圆角矩形 - 今天用高亮柱子颜色
        let barColor;
        if (today && props.highlight.barColors && props.highlight.barColors[originalIndex]) {
          barColor = props.highlight.barColors[originalIndex];
        } else if (today && props.highlight.barColor) {
          barColor = props.highlight.barColor;
        } else {
          barColor = props.colors[originalIndex];
        }
        drawRoundedRect(ctx, x, y, config.barWidth, barHeight, radius, barColor);

        currentY = y;
      });

      // 绘制总数值标签 - 今天用白色,其他用灰色
      const total = item.values.reduce((a, b) => a + b, 0);
      const labelY = currentY - 5;
      ctx.setFillStyle(today ? '#FFFFFF' : '#888');
      ctx.setFontSize(today ? 14 : 12);
      ctx.setTextAlign('center');
      ctx.fillText(total.toFixed(1), x + config.barWidth / 2, labelY);
    }

    // 绘制 X 轴标签 - 今天高亮
    drawXAxisLabel(ctx, item, x + config.barWidth / 2, config.paddingTop + chartHeight + 20, today);
  });

  ctx.draw();
}

// 绘制圆角矩形
function drawRoundedRect(ctx, x, y, width, height, radius, color) {
  ctx.setFillStyle(color);

  // 如果 radius 是数字,所有角都是这个半径
  if (typeof radius === 'number') {
    radius = [radius, radius, radius, radius];
  }

  const [topLeft, topRight, bottomRight, bottomLeft] = radius;

  ctx.beginPath();
  ctx.moveTo(x + topLeft, y);
  ctx.lineTo(x + width - topRight, y);
  ctx.quadraticCurveTo(x + width, y, x + width, y + topRight);
  ctx.lineTo(x + width, y + height - bottomRight);
  ctx.quadraticCurveTo(x + width, y + height, x + width - bottomRight, y + height);
  ctx.lineTo(x + bottomLeft, y + height);
  ctx.quadraticCurveTo(x, y + height, x, y + height - bottomLeft);
  ctx.lineTo(x, y + topLeft);
  ctx.quadraticCurveTo(x, y, x + topLeft, y);
  ctx.closePath();
  ctx.fill();
}

// 绘制 X 轴标签
function drawXAxisLabel(ctx, item, x, y, today = false) {
  const status = item.status;
  const date = item.date;

  // 绘制状态图标 - 今天自动高亮
  if (status === 'done') {
    // 绿色对勾 - 今天更亮更大
    ctx.setFillStyle(today ? '#5DD17A' : '#41B75F');
    ctx.setFontSize(today ? 18 : 14);
    ctx.setTextAlign('center');
    ctx.fillText('✔', x, y);
  } else {
    // 灰色圆点 - 今天更亮
    ctx.setFillStyle(today ? '#5A5B5F' : '#38393d');
    ctx.setFontSize(today ? 14 : 12);
    ctx.setTextAlign('center');
    ctx.fillText('●', x, y);
  }

  // 绘制日期 - 今天用白色
  ctx.setFillStyle(today ? '#FFFFFF' : '#666');
  ctx.setFontSize(today ? 14 : 12);
  ctx.setTextAlign('center');
  ctx.fillText(date, x, y + 20);
}

onMounted(async () => {
  await nextTick();

  // 获取 canvas 宽度
  const query = uni.createSelectorQuery().in(instance);
  query.select(`#${canvasId}`)
    .boundingClientRect((res) => {
      if (res) {
        canvasWidth.value = res.width;
        setTimeout(() => {
          console.log('开始绘制柱状图');
          drawChart();
        }, 300);
      }
    })
    .exec();
});

watch(
  () => props.chartData,
  async () => {
    await nextTick();
    setTimeout(() => {
      drawChart();
    }, 100);
  },
  { deep: true }
);

onUnmounted(() => {
  // 清理资源
  canvasContext = null;
});
</script>

<style scoped>
.chart-container {
  background-color: #1a1b1e;
  border-radius: 12px;
  padding: 16px;
  width: 100%;
  box-sizing: border-box;
  color: white;
  margin-bottom: 20px;
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.title-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.title {
  font-size: 16px;
  font-weight: 500;
}

/* 平均值显示 */
.average-display {
  display: flex;
  align-items: center;
  gap: 6px;
}

.average-line {
  color: #888;
  font-size: 18px;
  font-weight: 300;
  letter-spacing: 2px;
  line-height: 1;
}

.average-value {
  color: #888;
  font-size: 16px;
  font-weight: 500;
}

.legend-box {
  display: flex;
  gap: 12px;
}

.legend-item {
  display: flex;
  align-items: center;
  font-size: 12px;
  color: #ccc;
}

.legend-item .dot {
  width: 8px;
  height: 4px;
  border-radius: 2px;
  margin-right: 4px;
  display: inline-block;
}

.echarts-canvas {
  width: 100%;
  height: 220px;
  display: block;
}
</style>
