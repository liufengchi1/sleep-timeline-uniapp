<template>
  <view class="chart-container" :style="{ width: '100%', height: height + 'px' }">
    <canvas
      type="2d"
      :canvas-id="canvasId"
      :id="canvasId"
      class="echarts-canvas"
      :style="{ width: '100%', height: height + 'px' }"
    />
  </view>
</template>

<script setup>
import { ref, onMounted, onUnmounted, getCurrentInstance, nextTick, watch, markRaw } from 'vue';
import * as echarts from 'echarts';

const props = defineProps({
  height: {
    type: Number,
    default: 300
  },
  // 外部传入的数据
  // 格式: [{ date: '2024-01-01', value: 50, month: 1 }, ...]
  data: {
    type: Array,
    default: () => []
  }
});

const instance = getCurrentInstance();
const canvasId = `month_avg_chart_${Math.random().toString(36).slice(2)}`;
const chartInstance = ref(null); // 可以保持 ref，但内部对象建议非响应式

// --- 适配器代码 Start ---
// 解决 el.addEventListener is not a function 问题
// 小程序的 Canvas 2D 对象没有实现完整的 DOM EventListener 接口
// ECharts 默认是为 Web 环境设计的，所以需要这个适配器来欺骗 ECharts
function wrapTouch(event) {
  for (let i = 0; i < event.touches.length; ++i) {
    const touch = event.touches[i];
    touch.offsetX = touch.x;
    touch.offsetY = touch.y;
  }
  return event;
}

// 简单的事件模拟类，用于欺骗 ECharts 认为这是一个 DOM 元素
class CanvasEventAdapter {
  constructor(canvasNode) {
    this.canvasNode = canvasNode;
    this.eventHandlers = {};
  }
  
  // 代理 canvas 属性
  // ECharts 在初始化和更新时会读取 canvas 的宽高
  get width() { return this.canvasNode ? this.canvasNode.width : 0; }
  set width(w) { if(this.canvasNode) this.canvasNode.width = w; }
  get height() { return this.canvasNode ? this.canvasNode.height : 0; }
  set height(h) { if(this.canvasNode) this.canvasNode.height = h; }
  
  // 增加 clientWidth/clientHeight 代理，ECharts 可能会用到这些 DOM 属性
  get clientWidth() { return this.canvasNode ? this.canvasNode.width : 0; }
  get clientHeight() { return this.canvasNode ? this.canvasNode.height : 0; }

  // 增加 style 代理，防止 ECharts 访问 style.width 报错
  // 小程序的 canvas 对象可能没有 style 属性
  get style() {
    return {
      width: (this.canvasNode ? this.canvasNode.width : 0) + 'px',
      height: (this.canvasNode ? this.canvasNode.height : 0) + 'px',
    };
  }

  // 转发 getContext 调用到真实的 canvas 节点
  getContext(type) { return this.canvasNode.getContext(type); }

  // 模拟 getBoundingClientRect，ECharts 用它来处理鼠标坐标转换
  getBoundingClientRect() {
    return {
        left: 0, top: 0, 
        width: this.width, 
        height: this.height 
    };
  }
  
  // 模拟 DOM 事件监听方法
  // 只是把回调函数存起来，实际并没有真正的 DOM 事件触发（除非我们手动 dispatch）
  addEventListener(name, handler) {
    if (!this.eventHandlers[name]) this.eventHandlers[name] = [];
    this.eventHandlers[name].push(handler);
  }
  
  removeEventListener(name, handler) {
    if (!this.eventHandlers[name]) return;
    const index = this.eventHandlers[name].indexOf(handler);
    if (index > -1) this.eventHandlers[name].splice(index, 1);
  }
  
  // 触发事件
  dispatchEvent(name, event) {
    if (this.eventHandlers[name]) {
      this.eventHandlers[name].forEach(handler => handler(event));
    }
  }
}
// --- 适配器代码 End ---

// 计算月度统计数据
// 将每日数据聚合为月度平均值，用于绘制横线
function calculateMonthlyStats(dailyData) {
  const monthlyStats = [];
  let currentMonth = -1;
  let sum = 0;
  let count = 0;
  let startIndex = 0;

  // 辅助函数：添加一个月的数据
  const addMonthStat = (month, s, c, startIdx, endIdx) => {
    if (c > 0) {
      const avg = Math.round(s / c);
      monthlyStats.push({
        month: month,
        average: avg,
        startIndex: startIdx,
        endIndex: endIdx
      });
    }
  };

  dailyData.forEach((item, index) => {
    if (item.month !== currentMonth) {
      // 如果不是第一条数据，说明上一个月结束了
      if (currentMonth !== -1) {
        addMonthStat(currentMonth, sum, count, startIndex, index - 1);
      }
      // 新月份开始
      currentMonth = item.month;
      sum = 0;
      count = 0;
      startIndex = index;
    }
    sum += item.value;
    count++;
  });

  // 处理最后一个月
  addMonthStat(currentMonth, sum, count, startIndex, dailyData.length - 1);

  return monthlyStats;
}

function initChart(retryCount = 0) {
  if (retryCount > 5) {
    console.error('Canvas 初始化失败: 超过最大重试次数');
    return;
  }

  // 获取 Canvas 节点
  const query = uni.createSelectorQuery().in(instance);
  
  query
    .select(`#${canvasId}`)
    .fields({ node: true, size: true })
    .exec((res) => {
      // 检查节点是否存在以及宽度是否正常
      if (!res || !res[0] || !res[0].node || !res[0].width) {
        console.warn(`Canvas 节点未准备好，正在重试 (${retryCount + 1}/5)...`, res);
        setTimeout(() => initChart(retryCount + 1), 200);
        return;
      }
      
      console.log('Canvas 节点获取成功:', res[0]);

      const canvas = res[0].node;
      // 包装 Canvas 节点，使其拥有 addEventListener
      // 使用 markRaw 标记为非响应式，防止 Vue 代理导致的无限递归或访问异常
      // markRaw 是 Vue 3 的 API，告诉 Vue 不要追踪这个对象
      const canvasAdapter = markRaw(new CanvasEventAdapter(canvas));
      
      const ctx = canvas.getContext('2d');
      // 获取设备像素比，用于高清屏适配
      const dpr = uni.getSystemInfoSync().pixelRatio || 1;
      
      // 设置 Canvas 的物理尺寸 (乘以 dpr)
      canvas.width = res[0].width * dpr;
      canvas.height = res[0].height * dpr;
      // 缩放上下文，使绘图操作使用逻辑坐标
      ctx.scale(dpr, dpr);

      try {
        // 配置 ECharts，告知这是一个小程序环境
        // 这里的 createCanvas 告诉 ECharts 如何创建新的 Canvas 实例（如果有需要的话）
        echarts.setPlatformAPI({
          createCanvas: () => canvasAdapter
        });
        
        // 初始化 ECharts 实例
        // markRaw 同样用于避免 Vue 代理 ECharts 实例，提升性能并防止报错
        chartInstance.value = markRaw(echarts.init(canvasAdapter, null, {
          width: res[0].width,
          height: res[0].height,
          devicePixelRatio: dpr,
          renderer: 'canvas' // 强制使用 Canvas 渲染器
        }));
        console.log('ECharts 实例初始化成功');
        updateChart();
      } catch (e) {
        console.error('ECharts 初始化异常:', e);
      }
    });
}

function updateChart() {
  if (!chartInstance.value) {
    console.warn('updateChart 失败: 实例不存在');
    return;
  }

  try {
    const dailyData = props.data && props.data.length > 0 ? props.data : [];
    
    if (dailyData.length === 0) {
      console.warn('暂无数据');
      // 可以清空图表或显示暂无数据提示
      chartInstance.value.clear();
      return;
    }
    
    const monthlyStats = calculateMonthlyStats(dailyData);
    console.log('月度统计数据:', monthlyStats);
    
    // 准备 X 轴数据
    const xData = dailyData.map(d => {
      const [_, month, day] = d.date.split('-');
      return `${parseInt(month)}月`; 
    });

    // 计算 Y 轴范围
    const allValues = dailyData.map(d => d.value);
    const maxValue = Math.max(...allValues);
    const minValue = Math.min(...allValues);
    
    // 算法：计算完美刻度
    // 1. 动态确定段数 (splitNumber)
    const range = maxValue - minValue;
    let splitNumber = 4;
    
    // 根据数据范围动态调整刻度数量
    if (range <= 10) {
      splitNumber = 3; // 范围很小时，刻度少一点，避免太密
    } else if (range > 10 && range <= 40) {
      splitNumber = 4; // 标准情况
    } else {
      splitNumber = 5; // 范围很大时，稍微多一点刻度
    }
    
    // 2. 计算原始间隔
    let rawInterval = range / splitNumber;
    // 3. 向上取整到最近的 5 或 10 的倍数
    // 例如：interval 算出来是 7，就取 10；算出来是 3，就取 5
    let interval = Math.ceil(rawInterval / 5) * 5;
    if (interval === 0) interval = 5;

    // 4. 根据 interval 反推 min 和 max
    // min 向下取整到 interval 的倍数
    let yMin = Math.floor(minValue / interval) * interval;
    // max 向上取整到 interval 的倍数
    let yMax = Math.ceil(maxValue / interval) * interval;

    // 5. 再次检查，如果 max - min 只有 1 个 interval，可能太挤了，上下各扩充一个 interval
    if (yMax - yMin <= interval) {
        yMax += interval;
        yMin -= interval;
    }
    // 确保不小于 0 (除非本来就有负数)
    if (minValue >= 0 && yMin < 0) yMin = 0;

    const option = {
      backgroundColor: '#2c2c34', // 深色背景
      grid: {
        left: '2%',   // 左边距
        right: '5%',  // 右边距
        top: '15%',   // 顶边距 (留出标题或文字空间)
        bottom: '5%', // 底边距
        containLabel: true // 防止坐标轴标签溢出
      },
      xAxis: {
        type: 'category',
        data: xData,
        show: true,
        boundaryGap: false, // 让数据点从坐标轴起始处开始绘制，而不是在区间中间
        axisLine: { show: false }, // 隐藏 X 轴线
        axisTick: { show: false }, // 隐藏 X 轴刻度
        axisLabel: {
          show: true,
          interval: 0, // 强制显示所有标签
          color: '#8e8e93', // 浅灰色字体
          fontSize: 12,
          margin: 15, // 标签距离轴线的距离
          formatter: function(value, index) {
            // 检查 index 是否是某个月份的中间位置
            // 我们希望月份标签显示在当月数据的正中间
            const monthStat = monthlyStats.find(m => Math.floor((m.startIndex + m.endIndex) / 2) === index);
            if (monthStat) {
              return `${monthStat.month}月`;
            }
            return '';
          }
        }
      },
      yAxis: {
        type: 'value',
        min: yMin, 
        max: yMax,
        interval: interval, // 强制使用计算好的间隔
        splitLine: {
          show: true,
          lineStyle: { 
            color: 'rgba(255, 255, 255, 0.05)', // 非常淡的背景网格线
            width: 1
          }
        },
        axisLabel: { 
          color: '#8e8e93',
          fontSize: 12,
          margin: 10
        }
      },
      series: [
        // 1. 底层折线图 (显示每日数据趋势)
        {
          type: 'line',
          data: dailyData.map(d => d.value),
          // 移除 step 属性，恢复为标准折线图（点对点直接连接）
          // step: 'start', 
          symbol: 'none', // 不显示数据点，保持画面整洁
          smooth: false, // 必须关闭平滑，确保是直线连接
          lineStyle: {
            color: '#3d5a6c', // 灰蓝色
            width: 1, // 变细一点，让背景更低调
            opacity: 0.3 // 再次降低不透明度，让月均线更突出
          },
          z: 1 
        },
        // 2. 月均线（Custom Series - 自定义系列）
        // 这是实现“断开的横线”的核心
        {
          type: 'custom',
          renderItem: function(params, api) {
            // renderItem 会为 data 中的每一项数据调用一次
            
            // 数据结构: [startIndex, endIndex, average, prevAverage, month]
            // 直接使用真实的 average，不做任何“视觉放大”欺骗
            
            const startIndex = api.value(0);
            const endIndex = api.value(1);
            const average = api.value(2);
            const prevAverage = api.value(3);
            
            // 坐标映射异常保护
            if (isNaN(startIndex) || isNaN(endIndex) || isNaN(average)) return;

            // 计算坐标 (使用真实 average 计算 y 坐标)
            // api.coord 将数据坐标转换为画布像素坐标 [x, y]
            const startPoint = api.coord([startIndex, average]);
            const endPoint = api.coord([endIndex, average]);
            
            // 颜色逻辑：根据与上个月的对比决定颜色
            let color = '#FFFFFF'; // 默认白色 (首月或无变化)
            let diff = 0;
            let diffText = '';
            let diffColor = '#FFFFFF';

            // 只有当有上个月数据时才计算颜色
            if (!isNaN(prevAverage) && prevAverage !== null) {
              diff = average - prevAverage;
              if (diff > 0) {
                color = '#FF7A00'; // 橙色 (增长)
                diffText = `+${diff}`;
                diffColor = '#FF7A00';
              } else if (diff < 0) {
                color = '#4CAF50'; // 绿色 (下降)
                diffText = `${diff}`;
                diffColor = '#4CAF50';
              }
            }

            const shapes = [];

            // 绘制横线
            shapes.push({
              type: 'line',
              shape: {
                x1: startPoint[0],
                y1: startPoint[1],
                x2: endPoint[0],
                y2: endPoint[1]
              },
              style: {
                stroke: color,
                lineWidth: 3
              }
            });

            // 绘制平均值文字 (上方) - 显示真实的 average
            shapes.push({
              type: 'text',
              style: {
                text: Math.round(average).toString(),
                x: startPoint[0], 
                y: startPoint[1] - 15,
                fill: '#FFFFFF',
                fontSize: 14,
                fontWeight: 'bold'
              }
            });

            // 绘制增减值文字 (下方)
            if (diffText) {
              shapes.push({
                type: 'text',
                style: {
                  text: diffText,
                  x: startPoint[0], 
                  y: startPoint[1] + 15, 
                  fill: diffColor,
                  fontSize: 12,
                  fontWeight: 'bold'
                }
              });
            }

            return {
              type: 'group',
              children: shapes
            };
          },
          data: monthlyStats.map((item, index) => {
            const prevAvg = index > 0 ? monthlyStats[index - 1].average : null;
            // 移除所有视觉放大逻辑，直接传递真实值
            return [item.startIndex, item.endIndex, item.average, prevAvg, item.month];
          }),
          z: 2
        }
      ]
    };

    chartInstance.value.setOption(option);
    console.log('setOption 完成');
  } catch (e) {
    console.error('updateChart 异常:', e);
  }
}

onMounted(async () => {
  await nextTick();
  // 增加延迟，确保视图渲染
  setTimeout(() => {
    console.log('开始初始化图表...');
    initChart();
  }, 500);
});

onUnmounted(() => {
  if (chartInstance.value) {
    chartInstance.value.dispose();
  }
});

// 监听数据变化，自动更新图表
watch(() => props.data, (newVal) => {
  if (newVal && newVal.length > 0 && chartInstance.value) {
    updateChart();
  }
}, { deep: true });
</script>

<style scoped>
.chart-container {
  width: 100%;
  position: relative;
}
.echarts-canvas {
  width: 100%;
  height: 100%;
}
</style>
