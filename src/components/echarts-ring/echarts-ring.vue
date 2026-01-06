<template>
  <view class="echarts-ring-wrapper" :style="{ width: size + 'px', height: size + 'px' }">
    <canvas
      type="2d"
      :canvas-id="canvasId"
      :id="canvasId"
      class="echarts-canvas"
      :style="{ width: size + 'px', height: size + 'px' }"
    />
  </view>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch, getCurrentInstance, nextTick } from 'vue';
import * as echarts from 'echarts-for-weixin';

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
    default: 8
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
const canvasId = `echarts_ring_${Math.random().toString(36).slice(2)}`;
const chartInstance = ref(null);

// 计算百分比
const percentage = computed(() => {
  if (props.target === 0) return 0;
  const pct = (props.value / props.target) * 100;
  return Math.min(Math.max(pct, 0), 100);
});

function initChart() {
  const query = uni.createSelectorQuery().in(instance);

  query
    .select(`#${canvasId}`)
    .fields({ node: true, size: true })
    .exec((res) => {
      if (!res || !res[0]) {
        console.error('Canvas 节点未找到');
        return;
      }

      const canvas = res[0].node;
      if (!canvas) {
        console.error('Canvas node 为 null');
        return;
      }

      const ctx = canvas.getContext('2d');
      if (!ctx) {
        console.error('无法获取 Canvas 2d 上下文');
        return;
      }

      // 设置 canvas 实际尺寸
      const dpr = uni.getSystemInfoSync().pixelRatio || 1;
      canvas.width = props.size * dpr;
      canvas.height = props.size * dpr;
      ctx.scale(dpr, dpr);

      console.log('Canvas 初始化成功', {
        width: canvas.width,
        height: canvas.height,
        dpr
      });

      // 初始化 ECharts (使用 echarts-for-weixin)
      try {
        chartInstance.value = echarts.init(canvas, null, {
          width: props.size,
          height: props.size,
          renderer: 'canvas'
        });
        console.log('ECharts 初始化成功');
        updateChart();
      } catch (error) {
        console.error('ECharts 初始化失败', error);
      }
    });
}

function updateChart() {
  if (!chartInstance.value) {
    console.log('ECharts 实例不存在,跳过更新');
    return;
  }

  const pct = percentage.value;
  const radius = props.size / 2 * 0.8;

  const option = {
    backgroundColor: props.backgroundColor,
    animation: props.animation,
    animationDuration: props.animationDuration,
    animationEasing: 'cubicOut',
    series: []
  };

  // 1. 外圈虚线圆环
  if (props.showOuterRing) {
    option.series.push({
      type: 'pie',
      radius: [radius - 5, radius - 3],
      center: ['50%', '50%'],
      silent: true,
      label: { show: false },
      labelLine: { show: false },
      data: [{
        value: 100,
        itemStyle: {
          color: props.outerColor,
          borderWidth: 0,
          borderColor: 'transparent'
        }
      }],
      emphasis: { disabled: true }
    });
  }

  // 2. 进度条背景环(灰色底)
  option.series.push({
    type: 'pie',
    radius: [radius - props.progressWidth - 5, radius - 5],
    center: ['50%', '50%'],
    silent: true,
    label: { show: false },
    labelLine: { show: false },
    data: [{
      value: 100,
      itemStyle: {
        color: 'rgba(255, 255, 255, 0.1)',
        borderWidth: 0
      }
    }],
    emphasis: { disabled: true },
    z: 1
  });

  // 3. 进度条(彩色)
  option.series.push({
    type: 'pie',
    radius: [radius - props.progressWidth - 5, radius - 5],
    center: ['50%', '50%'],
    silent: false,
    startAngle: 90,
    label: { show: false },
    labelLine: { show: false },
    data: [{
      value: pct,
      itemStyle: {
        color: props.color,
        borderWidth: 0,
        shadowColor: props.color,
        shadowBlur: 10
      }
    }, {
      value: 100 - pct,
      itemStyle: {
        color: 'transparent',
        borderWidth: 0
      }
    }],
    emphasis: { disabled: true },
    z: 2
  });

  // 4. 中心文字(数值 + 单位)
  option.graphic = [
    // 数值
    {
      type: 'text',
      left: '50%',
      top: '45%',
      style: {
        text: Math.round(props.value).toString(),
        textAlign: 'center',
        fill: '#FFFFFF',
        fontSize: Math.floor(props.size * 0.14),
        fontWeight: 'bold',
        fontFamily: 'Arial, sans-serif'
      },
      z: 10
    },
    // 单位
    {
      type: 'text',
      left: '50%',
      top: '60%',
      style: {
        text: props.unit,
        textAlign: 'center',
        fill: 'rgba(255, 255, 255, 0.6)',
        fontSize: Math.floor(props.size * 0.05),
        fontWeight: 'normal',
        fontFamily: 'Arial, sans-serif'
      },
      z: 10
    }
  ];

  try {
    chartInstance.value.setOption(option, true);
    console.log('图表更新成功', { pct, value: props.value });
  } catch (error) {
    console.error('图表更新失败', error);
  }
}

onMounted(async () => {
  await nextTick();
  // 延迟初始化,确保 DOM 渲染完成
  setTimeout(() => {
    console.log('开始初始化 ECharts 组件');
    initChart();
  }, 300);
});

onUnmounted(() => {
  if (chartInstance.value) {
    chartInstance.value.dispose();
    chartInstance.value = null;
  }
});

// 监听属性变化
watch(
  () => [props.value, props.target, props.color, props.size],
  async () => {
    await nextTick();
    if (chartInstance.value) {
      updateChart();
    }
  }
);
</script>

<style scoped>
.echarts-ring-wrapper {
  display: inline-block;
  position: relative;
}

.echarts-canvas {
  display: block;
  width: 100%;
  height: 100%;
}
</style>
