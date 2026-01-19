<template>
    <view class="container">
        <view class="chart-box">
            <month-average-chart :height="200" :data="chartData" />
        </view>
    </view>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import MonthAverageChart from '@/components/month-average-chart/month-average-chart.vue';

const chartData = ref([]);

// 模拟数据生成 (这里可以替换为真实 API 调用)
function generateMockData() {
  const data = [];
  const startDate = new Date('2024-01-01');
  const endDate = new Date('2024-06-30');
  
  // 基础值
  let baseValue = 55;
  
  for (let d = new Date(startDate); d <= endDate; d.setDate(d.getDate() + 1)) {
    // 模拟真实数据的随机性，增加波动幅度
    // 有 30% 的概率发生较大的趋势变化
    if (Math.random() > 0.7) {
        const drift = (Math.random() - 0.5) * 5; // -2.5 到 +2.5 的趋势漂移
        baseValue += drift;
    }
    
    // 限制范围，但允许更大的波动空间
    if (baseValue > 75) baseValue = 75;
    if (baseValue < 45) baseValue = 45;
    
    // 增加高频噪音，模拟每日数据的剧烈抖动
    const noise = (Math.random() - 0.5) * 15; // 噪音范围扩大到 ±7.5
    const value = baseValue + noise;

    data.push({
      date: d.toISOString().split('T')[0], 
      value: Math.round(value),
      month: d.getMonth() + 1
    });
  }
  		data[23].value = 100

  return data;
}

onMounted(() => {
    // 模拟异步获取数据
    setTimeout(() => {
        chartData.value = generateMockData();
    }, 100);
});
</script>

<style>
.container {
    padding: 20px;
    background-color: #1a1a1a;
    min-height: 100vh;
}
.chart-box {
    width: 100%;
    margin-top: 50px;
}
</style>