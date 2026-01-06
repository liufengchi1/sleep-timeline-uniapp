<template>
  <view class="page">
    <view class="page-title">这里是整体模块</view>

    <!-- Canvas 圆形进度条演示 -->
    <view class="demo-card">
      <view class="demo-title">Canvas 机能水平演示</view>
      <view class="demo-content">
        <AbilityRing
          :percent="30"
          color="#FFA21A"
          right-text="1机能水平0%-30%"
          :size="160"
          :fat-n="2.5"
          :fat-scale="0.325"
          :fat-ring-width="8"
          :fat-dark-alpha="0.18"
          :fat-steps="300"
          :fat-cross-angle="Math.PI / 4"
          :enable-fx="false"
        />
      </view>
    </view>

    <!-- 原生 Canvas 环形进度演示 -->
    <view class="demo-card">
      <view class="demo-title">环形进度演示 (原生Canvas)</view>
      <view class="demo-content echarts-demo">
        <!-- 示例1: 步数 -->
        <view class="echarts-item">
          <RingProgress
            :value="3600"
            :target="10000"
            unit="步"
            color="#00C853"
            :size="120"
            :animation="false"
          />
          <text class="item-label">今日步数</text>
        </view>

        <!-- 示例2: 心率 -->
        <view class="echarts-item">
          <RingProgress
            :value="75"
            :target="120"
            unit="bpm"
            color="#F44336"
            :size="120"
            :animation="false"
          />
          <text class="item-label">心率</text>
        </view>

        <!-- 示例3: 消耗 -->
        <view class="echarts-item">
          <RingProgress
            :value="450"
            :target="800"
            unit="kcal"
            color="#2196F3"
            :size="120"
            :animation="false"
          />
          <text class="item-label">热量消耗</text>
        </view>
      </view>
    </view>

    <view class="card">
      <!-- 卡片标题 -->
      <view class="title">睡眠分布（连续阶梯）</view>

      <!-- 选中的睡眠段信息展示区域 -->
      <view class="selected-info" v-if="selectedSeg">
        <view class="info-row">
          <text class="info-label">阶段：</text>
          <text class="info-value">{{ selectedSeg.stageName }}</text>
        </view>
        <view class="info-row">
          <text class="info-label">时间：</text>
          <text class="info-value"
            >{{ selectedSeg.startClock }} - {{ selectedSeg.endClock }}</text
          >
        </view>
        <view class="info-row">
          <text class="info-label">持续：</text>
          <text class="info-value">{{ selectedSeg.duration }} 分钟</text>
        </view>
      </view>
      <!-- 未选中时的提示 -->
      <view class="hint" v-else>点击任意段查看阶段与时间</view>

      <!-- 睡眠时间线组件 -->
      <SleepTimeline2
        :segments="segments"
        :start-clock="startClock"
        :height="240"
        :autoplay="true"
        @change="onSegChange"
      />

      <!-- 颜色图例 -->
      <view class="legend">
        <view class="legend-item">
          <view class="legend-color" style="background: #420080"></view>
          <text class="legend-text">深睡</text>
        </view>
        <view class="legend-item">
          <view class="legend-color" style="background: #8400ff"></view>
          <text class="legend-text">浅睡</text>
        </view>
        <view class="legend-item">
          <view class="legend-color" style="background: #c1b1f8"></view>
          <text class="legend-text">快速眼动</text>
        </view>
        <view class="legend-item">
          <view class="legend-color" style="background: #ddeff7"></view>
          <text class="legend-text">清醒</text>
        </view>
      </view>
    </view>

    <!-- 睡眠分布 (原版 SleepTimeline) -->
    <view class="card">
      <!-- 卡片标题 -->
      <view class="title">睡眠分布</view>

      <!-- 睡眠时间线组件 -->
      <SleepTimeline
        :segments="segments"
        :start-clock="startClock"
        :height="260"
        :autoplay="true"
        @change="onSegChange"
      />
    </view>

    <view class="rating-card">
      <view class="rating-card-child">
        <RatingTest
          left-title="历史心率区间2-3"
          right-title="今日心率区间2-3"
          :history-value="8 * 60 + 48"
          :today-value="7 * 60 + 48"
          value-type="duration"
          unit="H"
          footer-text="心率区间2–3（80–120）"
        />
      </view>
      <view class="rating-card-child">
        <RatingTest
          left-title="历史心率区间4-5"
          right-title="今日心率区间4-5"
          :history-value="3 * 60 + 28"
          :today-value="3 * 60 + 48"
          value-type="duration"
          unit="H"
          footer-text="心率区间2–3（120–160）"
        />
      </view>
      <view class="rating-card-child">
        <RatingTest
          left-title="历史运动持续时间"
          right-title="今日运动持续时间"
          :history-value="3 * 60 + 48"
          :today-value="3 * 60 + 28"
          value-type="duration"
          unit="H"
        >
          <!-- <template #icon>
						<image src="/static/icon_sport.png" style="width:40rpx;height:40rpx;" />
					</template> -->
        </RatingTest>
      </view>
      <view class="rating-card-child">
        <RatingTest
          left-title="历史平均步数"
          right-title="今日平均步数"
          :history-value="3181"
          :today-value="5173"
          value-type="number"
          unit="步"
          footer-text=""
        >
          <!-- <template #icon>
						<image src="/static/icon_walk.png" style="width:40rpx;height:40rpx;" />
					</template> -->
        </RatingTest>
      </view>
    </view>
    <view class="app-container">
      <barChart
        title="运动表现"
        type="single"
        :colors="['#2491FF']"
        :chartData="singleData"
        :highlight="{
          barColor: '#4DA6FF',
        }"
      />

      <barChart
        title="心率区间2-3"
        type="stacked"
        :colors="['#2491FF', '#76C829']"
        :legend="['区间2', '区间3']"
        :chartData="stackedData"
        :highlight="{
          barColors: ['#4DA6FF', '#8FE045'],
        }"
      />

      <barChart
        title="消耗卡路里"
        type="single"
        :colors="['#FF9800']"
        :chartData="calorieData"
        :showAverage="true"
        :highlight="{
          barColor: '#FFB74D',
        }"
      />
    </view>
  </view>
</template>

<script setup>
import { ref } from "vue";
import AbilityRing from "@/components/circular-progress/circular-progress.vue";
import RingProgress from "@/components/echarts-ring/ring-progress.vue";
import RatingTest from "../../components/rating-test/rating-test.vue";
import SleepTimeline from "../../components/sleep-timeline/sleep-timeline.vue";
import SleepTimeline2 from "../../components/sleep-timeline2/sleep- timeline2.vue";
import barChart from "../../components/bar-chart/bar-chart.vue";

// 响应式数据
// === 模拟数据 1: 运动表现 ===
const singleData = ref([
  { date: "9/12", status: "pending", values: [0.0] },
  { date: "9/13", status: "done", values: [5.5] },
  { date: "9/14", status: "pending", values: [0.0] },
  { date: "9/15", status: "pending", values: [2.5] },
  { date: "9/16", status: "done", values: [5.5] },
  { date: "昨天", status: "done", values: [2.5] },
  { date: "今天", status: "done", values: [5.5] },
]);
const calorieData = ref([
  { date: "9/12", status: "pending", values: [0.0] },
  { date: "9/13", status: "done", values: [2333] },
  { date: "9/14", status: "pending", values: [6778] },
  { date: "9/15", status: "pending", values: [0.0] },
  { date: "9/16", status: "done", values: [333] },
  { date: "昨天", status: "done", values: [222] },
  { date: "今天", status: "done", values: [0] },
]);

// === 模拟数据 2: 心率区间 ===
// status: 控制底部是对勾还是灰点
// values: [蓝色部分值, 绿色部分值]
const stackedData = ref([
  { date: "9/12", status: "pending", values: [0.0, 0.0] },
  { date: "9/13", status: "done", values: [3.0, 2.2] }, // 总和 5.2
  { date: "9/14", status: "pending", values: [0.0, 0.0] },
  { date: "9/15", status: "pending", values: [2.3, 2.5] }, // 总和 4.8
  { date: "9/16", status: "done", values: [3.0, 2.2] }, // 总和 5.2
  { date: "昨天", status: "done", values: [2.0, 2.8] }, // 总和 4.8
  { date: "今天", status: "done", values: [3.0, 2.5] }, // 总和 5.5
]);
const startClock = ref("00:20");
const segments = ref([
  { start: 0, end: 25, stage: "light" },
  { start: 25, end: 70, stage: "deep" },
  { start: 70, end: 120, stage: "light" },
  { start: 120, end: 180, stage: "rem" },
  { start: 180, end: 210, stage: "light" },
  { start: 210, end: 260, stage: "deep" },
  { start: 260, end: 310, stage: "light" },
  { start: 310, end: 380, stage: "rem" },
  { start: 380, end: 400, stage: "wake" },
  { start: 400, end: 420, stage: "light" },
  { start: 420, end: 480, stage: "rem" },
  { start: 480, end: 510, stage: "light" },
  { start: 510, end: 560, stage: "deep" },
  { start: 560, end: 610, stage: "light" },
  { start: 610, end: 680, stage: "rem" },
  { start: 680, end: 720, stage: "light" },
  { start: 720, end: 780, stage: "rem" },
  { start: 780, end: 810, stage: "light" },
  { start: 810, end: 860, stage: "deep" },
  { start: 860, end: 910, stage: "light" },
  { start: 910, end: 980, stage: "rem" },
]);
const selectedSeg = ref(null);

// 方法
function onSegChange(e) {
  console.log("选中睡眠段:", e);
  selectedSeg.value = {
    ...e,
    duration: e.seg.end - e.seg.start,
  };
}
</script>

<style scoped lang="scss">
/* 简单的页面背景，模拟深色模式 */
.app-container {
  background-color: #000;
  min-height: 100vh;
  padding: 20px;
  font-family: sans-serif;
  width: 100%;
}

.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: #f6f7fb;
  padding: 24rpx;
  box-sizing: border-box;
}

.page-title {
  margin-top: 40rpx;
  margin-bottom: 24rpx;
  font-size: 36rpx;
  font-weight: 600;
  color: #333;
  text-align: center;
}

.card {
  width: 100%;
  max-width: 700rpx;
  background: #fff;
  border-radius: 16rpx;
  padding: 24rpx;
  box-shadow: 0 10rpx 24rpx rgba(0, 0, 0, 0.08);
  box-sizing: border-box;
}

.title {
  font-size: 30rpx;
  font-weight: 600;
  margin-bottom: 12rpx;
}

.selected-info {
  background: #f8f9fc;
  border-radius: 12rpx;
  padding: 20rpx 24rpx;
  margin-bottom: 20rpx;
}

.info-row {
  display: flex;
  align-items: center;
  margin-bottom: 12rpx;
}

.info-row:last-child {
  margin-bottom: 0;
}

.info-label {
  color: #888;
  font-size: 28rpx;
  margin-right: 12rpx;
  min-width: 80rpx;
}

.info-value {
  color: #333;
  font-size: 28rpx;
  font-weight: 500;
}

.hint {
  margin-bottom: 20rpx;
  color: #888;
  font-size: 26rpx;
  text-align: center;
  padding: 16rpx 0;
}

.legend {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
  gap: 20rpx;
  margin-top: 0;
  padding-top: 12rpx;
  border-top: 1rpx solid #eee;
}

.legend-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 12rpx;
}

.legend-color {
  width: 32rpx;
  height: 32rpx;
  border-radius: 6rpx;
  flex-shrink: 0;
}

.legend-text {
  font-size: 26rpx;
  color: #666;
}

.demo-card {
  width: 100%;
  max-width: 680rpx;
  background: #121212;
  border-radius: 20rpx;
  padding: 40rpx 24rpx;
  box-shadow: 0 10rpx 24rpx rgba(0, 0, 0, 0.08);
  box-sizing: border-box;
  margin-bottom: 24rpx;
}

.demo-title {
  font-size: 34rpx;
  font-weight: 600;
  margin-bottom: 32rpx;
  color: #ffffff;
  text-align: center;
}

.demo-content {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20rpx 0;
}

.echarts-demo {
  flex-wrap: wrap;
  justify-content: space-around;
  gap: 20rpx;
}

.echarts-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16rpx;
}

.item-label {
  font-size: 26rpx;
  color: rgba(255, 255, 255, 0.8);
  text-align: center;
}

.rating-card {
  width: 100%;
  max-width: 680rpx;
  background: #121212;
  border-radius: 20rpx;
  padding: 40rpx 24rpx;
  box-shadow: 0 10rpx 24rpx rgba(0, 0, 0, 0.08);
  box-sizing: border-box;
  margin-bottom: 48rpx;

  .rating-card-child {
    margin-bottom: 24rpx;
  }
}
</style>
