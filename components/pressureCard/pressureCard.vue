<template>
  <view class="pressure-card">
    <view class="header-section">
      <view class="header-item left-col">
        <text class="label">{{ currentData.title }}</text>
        <view class="value-row">
          <text class="value">{{ currentData.overallPercent }}</text>
          <text class="unit">%</text>
        </view>
      </view>

      <view class="trend-canvas-wrap">
        <canvas canvas-id="trendCanvas" class="trend-canvas"></canvas>
      </view>

      <view class="header-item right-col align-right">
        <text class="label">{{ baselineData.title }}</text>
        <view class="value-row">
          <text class="value">{{ baselineData.overallPercent }}</text>
          <text class="unit">%</text>
          <view :class="['delta-tag', trendStatus]">
            <text>{{ Math.abs(deltaPercent) }}%</text>
            <text class="arrow">{{ trendArrow }}</text>
          </view>
        </view>
      </view>
    </view>

    <view class="pyramid-main-wrap">
      <canvas 
        canvas-id="pyramidCanvas" 
        class="pyramid-canvas" 
        :style="{ width: canvasW + 'px', height: canvasH + 'px' }"
        @touchstart="handleTouch"
      ></canvas>
      
      <view v-if="activeKey" class="indicator-labels">
        <view class="pop-txt" :style="{ top: (labelLeftY - 20) + 'px', left: (labelLeftX-5) + 'px' }">
          {{ getLabelName(activeKey) }}-{{ currentData.segments[activeKey].percent }}%
        </view>
        <view class="pop-txt" :style="{ top: (labelRightY - 20) + 'px', left: (labelRightX+10) + 'px' }">
          {{ getLabelName(activeKey) }}-{{ baselineData.segments[activeKey].percent }}%
        </view>
      </view>
    </view>

    <view class="footer-area">
      <view v-for="key in ['low', 'mid', 'high']" :key="key" class="footer-col">
        <text class="time">{{ formatDuration(currentData.segments[key].durationMin) }}</text>
        <view 
          class="tag"
          :style="{ 
            backgroundColor: `rgba(${segmentColors[key]}, 0.25)`, 
            color: `rgb(${segmentColors[key]})` 
          }"
        >
          <text>{{ getLabelName(key) }} {{ footerDiffs[key] }}%</text>
          <text>{{ currentData.segments[key].percent >= baselineData.segments[key].percent ? '↑' : '↓' }}</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, computed, onMounted, getCurrentInstance } from 'vue';

const props = defineProps({
  currentData: { type: Object, required: true },
  baselineData: { type: Object, required: true },
  segmentColors: {
    type: Object,
    default: () => ({
      low: '88, 189, 106',
      mid: '210, 142, 61',
      high: '178, 66, 90'
    })
  }
});

const instance = getCurrentInstance();
const activeKey = ref(null);
const labelLeftX = ref(0); const labelLeftY = ref(0);
const labelRightX = ref(0); const labelRightY = ref(0);
const canvasW = ref(375); const canvasH = ref(260);

let hitRegions = [];

const deltaPercent = computed(() => props.currentData.overallPercent - props.baselineData.overallPercent);

// [核心优化] 趋势状态判断逻辑
const trendStatus = computed(() => {
  if (deltaPercent.value > 0) return 'up';
  if (deltaPercent.value < 0) return 'down';
  return 'flat';
});

const trendArrow = computed(() => {
  if (trendStatus.value === 'up') return '↑';
  if (trendStatus.value === 'down') return '↓';
  return '—'; // 持平状态显示横杠
});

const footerDiffs = { low: '19', mid: '24', high: '10' };

const getLabelName = (k) => ({ low: '低', mid: '中', high: '高' }[k]);
const formatDuration = (m) => `${Math.floor(m/60)}:${(m%60).toString().padStart(2,'0')}H`;
const rpx2px = (rpx) => { const sys = uni.getSystemInfoSync(); return (rpx / 750) * sys.windowWidth; };

const drawGlassBlock = (ctx, cx, bY, bW, tW, h, rgb, isSelected) => {
  ctx.setLineDash([], 0); 
  const perspective = 0.16;
  const bDepth = bW * perspective; const tDepth = tW * perspective; const tY = bY - h;
  const bF = { x: cx, y: bY + bDepth }; const bB = { x: cx, y: bY - bDepth };
  const bL = { x: cx - bW/2, y: bY }; const bR = { x: cx + bW/2, y: bY };
  const tF = { x: cx, y: tY + tDepth }; const tB = { x: cx, y: tY - tDepth };
  const tL = { x: cx - tW/2, y: tY }; const tR = { x: cx + tW/2, y: tY };
  const aBack = isSelected ? 0.35 : 0.12; const aFront = isSelected ? 0.8 : 0.4; const aTop = isSelected ? 0.9 : 0.5;

  ctx.save(); 
  ctx.setLineWidth(1); ctx.setStrokeStyle(`rgba(255, 255, 255, ${isSelected ? 0.5 : 0.08})`);
  
  ctx.beginPath(); ctx.setFillStyle(`rgba(${rgb}, ${aBack})`);
  ctx.moveTo(bB.x, bB.y); ctx.lineTo(bL.x, bL.y); ctx.lineTo(tL.x, tL.y); ctx.lineTo(tB.x, tB.y);
  ctx.lineTo(tR.x, tR.y); ctx.lineTo(bR.x, bR.y); ctx.closePath(); ctx.fill();
  
  ctx.beginPath(); ctx.setFillStyle(`rgba(${rgb}, ${aFront})`);
  ctx.moveTo(bF.x, bF.y); ctx.lineTo(bL.x, bL.y); ctx.lineTo(tL.x, tL.y); ctx.lineTo(tF.x, tF.y);
  ctx.lineTo(tR.x, tR.y); ctx.lineTo(bR.x, bR.y); ctx.closePath(); ctx.fill(); ctx.stroke();
  
  if (tW > 0) {
    ctx.beginPath(); ctx.setFillStyle(`rgba(${rgb}, ${aTop})`);
    ctx.moveTo(tF.x, tF.y); ctx.lineTo(tL.x, tL.y); ctx.lineTo(tB.x, tB.y); ctx.lineTo(tR.x, tR.y);
    ctx.closePath(); ctx.fill(); ctx.stroke();
  }
  ctx.beginPath(); 
  ctx.setStrokeStyle(`rgba(255, 255, 255, ${isSelected ? 0.4 : 0.12})`);
  ctx.moveTo(tF.x, tF.y); ctx.lineTo(bF.x, bF.y); ctx.stroke();
  ctx.restore();
};

const drawAll = () => {
  const ctx = uni.createCanvasContext('pyramidCanvas', instance.proxy);
  const w = canvasW.value; const h = canvasH.value; const centerX = w / 2;
  const PY_W = rpx2px(210); const PY_H = rpx2px(150); const GAP = rpx2px(8);
  const topY = rpx2px(30); const bottomY = h - rpx2px(80);
  hitRegions = []; 

  ctx.setLineDash([4, 4], 0);
  ctx.setStrokeStyle('rgba(255, 255, 255, 0.04)'); 
  ctx.beginPath(); ctx.moveTo(centerX, topY); ctx.lineTo(centerX, bottomY); ctx.stroke(); 
  ctx.setStrokeStyle('rgba(255, 255, 255, 0.08)'); 
  ctx.beginPath(); ctx.moveTo(rpx2px(40), topY); ctx.lineTo(w - rpx2px(40), topY); ctx.stroke(); 
  ctx.beginPath(); ctx.moveTo(rpx2px(40), bottomY); ctx.lineTo(w - rpx2px(40), bottomY); ctx.stroke(); 

  const contentH = PY_H + (2 * GAP);
  const vPadding = (bottomY - topY - contentH) / 2;
  const D_RUN = rpx2px(25); const D_RISE = rpx2px(12); const F_LEN = rpx2px(35); 

  const renderPyramid = (data, isLeft) => {
    const x = isLeft ? centerX - rpx2px(210) : centerX + rpx2px(210);
    let currentY = bottomY - vPadding - rpx2px(35); 
    let accH = 0;

    const keys = ['low', 'mid', 'high'];
    const weights = keys.map(k => (data.segments[k].percent || 0) + 35); 
    const weightSum = weights.reduce((a, b) => a + b, 0);

    keys.forEach((key, index) => {
      const segH = (weights[index] / weightSum) * PY_H; 
      const isSelected = activeKey.value === key;
      const rgb = props.segmentColors[key];
      const bW = PY_W * (1 - accH / (PY_H * 1.1));
      let tW = PY_W * (1 - (accH + segH) / (PY_H * 1.1));
      if (key === 'high') tW = 0; 

      drawGlassBlock(ctx, x, currentY, bW, tW, segH, rgb, isSelected);
      hitRegions.push({ 
        key, zIndex: index, l: x - bW/2 - 40, t: currentY - segH - 10, r: x + bW/2 + 40, b: currentY + (bW * 0.16)
      });

      if (isSelected) {
        ctx.setLineDash([], 0); 
        ctx.setLineWidth(1.5); ctx.setStrokeStyle('rgba(255,255,255,0.7)');
        const anchorX = isLeft ? x + bW/2 - 2 : x - bW/2 + 2;
        const anchorY = currentY - segH / 2;
        ctx.beginPath(); ctx.arc(anchorX, anchorY, 2.5, 0, Math.PI*2); ctx.setFillStyle('#fff'); ctx.fill();
        const kneeX = isLeft ? anchorX + D_RUN : anchorX - D_RUN;
        const kneeY = anchorY - D_RISE;
        const endX = isLeft ? kneeX + F_LEN : kneeX - F_LEN;
        ctx.beginPath(); ctx.moveTo(anchorX, anchorY); ctx.lineTo(kneeX, kneeY); ctx.lineTo(endX, kneeY); ctx.stroke();
        if (isLeft) { labelLeftX.value = endX; labelLeftY.value = kneeY; }
        else { labelRightX.value = endX; labelRightY.value = kneeY; }
      }
      currentY -= (segH + GAP); accH += (segH + GAP);
    });
    ctx.setFontSize(rpx2px(22)); ctx.setFillStyle('#8e8e93'); ctx.setTextAlign('center');
    ctx.fillText(data.title + ' 8:49H', x, bottomY - rpx2px(35));
  };

  renderPyramid(props.currentData, true);
  renderPyramid(props.baselineData, false);
  ctx.draw();

  // 绘制趋势折线图
  const tCtx = uni.createCanvasContext('trendCanvas', instance.proxy);
  const TW = rpx2px(120); const TH = rpx2px(60); const PAD = rpx2px(6);
  
  // [修改点] 根据 trendStatus 设置颜色
  let trendColor = '#58BD6A'; // Green
  if (trendStatus.value === 'down') trendColor = '#E67E22'; // Orange
  if (trendStatus.value === 'flat') trendColor = '#8e8e93'; // Gray

  tCtx.setStrokeStyle(trendColor);
  tCtx.setLineWidth(3); tCtx.setLineCap('round'); tCtx.setLineJoin('round'); 
  tCtx.beginPath();
  
  if (trendStatus.value === 'up') {
    tCtx.moveTo(PAD, TH - PAD); 
    tCtx.lineTo(TW * 0.35, TH * 0.5); 
    tCtx.lineTo(TW * 0.65, TH * 0.5); 
    tCtx.lineTo(TW - PAD, PAD);
  } else if (trendStatus.value === 'down') {
    tCtx.moveTo(PAD, PAD); 
    tCtx.lineTo(TW * 0.35, TH * 0.5); 
    tCtx.lineTo(TW * 0.65, TH * 0.5); 
    tCtx.lineTo(TW - PAD, TH - PAD);
  } else {
    // [新增] 持平状态：绘制一条水平中线
    tCtx.moveTo(PAD, TH * 0.5); 
    tCtx.lineTo(TW - PAD, TH * 0.5);
  }
  tCtx.stroke(); tCtx.draw();
};

const handleTouch = (e) => {
  const tx = e.touches[0].x; const ty = e.touches[0].y;
  const found = [...hitRegions].reverse().find(r => tx >= r.l && tx <= r.r && ty >= r.t && ty <= r.b);
  if (found) { activeKey.value = found.key; drawAll(); }
};

onMounted(() => {
  const sys = uni.getSystemInfoSync();
  canvasW.value = sys.windowWidth - rpx2px(40); 
  canvasH.value = rpx2px(460); 
  setTimeout(drawAll, 600);
});
</script>

<style lang="scss" scoped>
.pressure-card { background-color: #1c1c1e; padding: 40rpx; border-radius: 24rpx; color: #fff; margin: 20rpx; }
.header-section { position: relative; display: flex; justify-content: space-between; align-items: center; margin-bottom: 20rpx; height: 80rpx;
  .header-item { &.left-col { margin-left: 10rpx; } &.right-col { margin-right: 10rpx; } }
  .label { font-size: 24rpx; color: #8e8e93; } 
  .value-row { display: flex; align-items: baseline; margin-top: 6rpx; .value { font-size: 44rpx; font-weight: bold; } .unit { font-size: 22rpx; margin-left: 4rpx; color: #8e8e93; } } 
}
.trend-canvas-wrap { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); width: 120rpx; height: 60rpx; .trend-canvas { width: 100%; height: 100%; } }

.delta-tag { padding: 2rpx 12rpx; border-radius: 8rpx; font-size: 24rpx; display: flex; align-items: center; margin-left: 10rpx; margin-bottom: 8rpx; 
  &.up { color: #58BD6A; background: rgba(88,189,106,0.1); border: 1px solid #58BD6A; } 
  &.down { color: #E67E22; background: rgba(230,126,34,0.1); border: 1px solid #E67E22; }
  &.flat { color: #8e8e93; background: rgba(142,142,147,0.1); border: 1px solid #8e8e93; } // 持平样式
}

.pyramid-main-wrap { position: relative; width: 100%; .pyramid-canvas { display: block; margin: 0 auto; } }
.indicator-labels {
  position: absolute; inset: 0; pointer-events: none;
  .pop-txt { position: absolute; font-size: 21rpx; color: #fff; font-weight: bold; width: 140rpx; text-align: center; text-shadow: 0 1px 2px rgba(0,0,0,0.8); transform: translateX(-50%); }
}
.footer-area { display: flex; justify-content: space-between; margin-top: 40rpx; .footer-col { flex: 1; display: flex; flex-direction: column; align-items: center; .time { font-size: 26rpx; margin-bottom: 12rpx; } .tag { padding: 6rpx 18rpx; border-radius: 10rpx; font-size: 22rpx; display: flex; align-items: center; } } }
</style>