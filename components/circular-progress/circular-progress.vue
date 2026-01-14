<template>
  <view class="ability-ring" :style="{ height: wrapHeight + 'px' }">
    <canvas
      :canvas-id="canvasId"
      :id="canvasId"
      class="cvs"
      :style="{ width: size + 'px', height: size + 'px' }"
    />
  </view>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch, getCurrentInstance, nextTick } from "vue";

const props = defineProps({
  percent: { type: Number, default: 30 },
  color: { type: String, default: "#FFA21A" },
  rightText: { type: String, default: "机能水平0%-30%" },
  size: { type: Number, default: 300 },

  // 外圈
  outerThinWidth: { type: Number, default: 4 },
  trackColor: { type: String, default: "rgba(255,255,255,0.10)" },
  dottedColor: { type: String, default: "rgba(255,255,255,0.22)" },

  // 第二层胖环（交叉，内圆外方）
  fatScale: { type: Number, default: 0.255 },      // 0.22~0.27
  fatN: { type: Number, default: 4.2 },            // 越大越方、角越宽
  fatSteps: { type: Number, default: 280 },        // 220~320
  fatCrossAngle: { type: Number, default: Math.PI / 4 }, // 45°
  fatDarkAlpha: { type: Number, default: 0.20 },
  fatLightAlpha: { type: Number, default: 0.95 },

  // 动效
  enableFx: { type: Boolean, default: true },
  fxFps: { type: Number, default: 28 },
});

const instance = getCurrentInstance();
const canvasId = `ability_ring_${Math.random().toString(36).slice(2)}`;
const wrapHeight = computed(() => Math.max(props.size, 140));

const orbitRot = ref(0);
const breathe = ref(0);
let fxTimer = null;
let canvasContext = null; // Canvas 上下文

function clamp(v, min, max) {
  return Math.max(min, Math.min(max, v));
}

function hexToRgba(hex, alpha = 1) {
  let h = (hex || "").replace("#", "").trim();
  if (h.length === 3) h = h.split("").map((c) => c + c).join("");
  if (h.length !== 6) return `rgba(255,255,255,${alpha})`;
  const r = parseInt(h.slice(0, 2), 16);
  const g = parseInt(h.slice(2, 4), 16);
  const b = parseInt(h.slice(4, 6), 16);
  return `rgba(${r},${g},${b},${alpha})`;
}

/**
 * 内层：圆形遮罩 + 实心圆环 + 斜中心线 + 椭圆轨道点 + 能量球
 */
function drawInnerCore(ctx, cx, cy, S, color, breatheVal, orbitRotVal) {
  const b01 = 0.5 + 0.5 * Math.sin(breatheVal);

  // ====== 关键尺寸（你以后想调内层就调这几个）======
  const maskR = S * 0.22;           // 最外暗遮罩半径
  const ringR = S * 0.175;          // 实心圆环半径
  const ringW = S * 0.034;          // 实心圆环厚度
  const orbitLineR = S * 0.162;     // 圆环内部线半径（略小于 ringR）
  const innerBallR = S * 0.125;     // 能量球半径

  // 轨道倾斜/旋转
  const orbitTilt = 0.35;           // 0.35~0.55
  const a = orbitRotVal;

  // ========== 1) 圆形暗遮罩（柔边） ==========
  for (let i = 0; i < 9; i++) {
    const rr = maskR + i * 4;
    const alpha = 0.11 - i * 0.012;
    if (alpha <= 0) continue;
    ctx.save();
    ctx.beginPath();
    ctx.fillStyle = `rgba(0,0,0,${alpha})`;
    ctx.arc(cx, cy, rr, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }

  // ========== 2) 遮罩内部：实心圆环 ==========
  // 环的暗底（增加厚重感）
  ctx.save();
  ctx.beginPath();
  ctx.lineWidth = ringW + 8;
  ctx.lineCap = "round";
  ctx.strokeStyle = "rgba(0,0,0,0.22)";
  ctx.arc(cx, cy, ringR, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();

  // 主实心环
  ctx.save();
  ctx.beginPath();
  ctx.lineWidth = ringW;
  ctx.lineCap = "round";
  ctx.strokeStyle = hexToRgba(color, 0.95);
  ctx.arc(cx, cy, ringR, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();

  // 环的外发光（轻微呼吸）
  ctx.save();
  ctx.beginPath();
  ctx.lineWidth = ringW + 10;
  ctx.lineCap = "round";
  ctx.strokeStyle = hexToRgba(color, 0.10 + 0.12 * b01);
  ctx.arc(cx, cy, ringR, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();

  // ========== 3) 圆环内部：斜穿中心线 ==========
  ctx.save();
  ctx.lineWidth = 2;
  ctx.strokeStyle = hexToRgba(color, 0.35);
  ctx.beginPath();
  const lineAng = a + orbitTilt;
  const x1 = cx + orbitLineR * Math.cos(lineAng);
  const y1 = cy + orbitLineR * Math.sin(lineAng);
  const x2 = cx - orbitLineR * Math.cos(lineAng);
  const y2 = cy - orbitLineR * Math.sin(lineAng);
  ctx.moveTo(x1, y1);
  ctx.lineTo(x2, y2);
  ctx.stroke();
  ctx.restore();

  // ========== 4) 椭圆轨道点（不使用 ctx.ellipse，小程序兼容） ==========
  const rx = orbitLineR * 1.05;
  const ry = orbitLineR * 0.62;

  // 椭圆点（未旋转）
  const ex = rx * Math.cos(a);
  const ey = ry * Math.sin(a);

  // 旋转 orbitTilt
  const cosT = Math.cos(orbitTilt);
  const sinT = Math.sin(orbitTilt);

  const px = cx + ex * cosT - ey * sinT;
  const py = cy + ex * sinT + ey * cosT;

  // 小点 + 发光
  ctx.save();
  ctx.beginPath();
  ctx.fillStyle = hexToRgba(color, 0.9);
  ctx.arc(px, py, 3, 0, Math.PI * 2);
  ctx.fill();

  ctx.beginPath();
  ctx.fillStyle = hexToRgba(color, 0.18 + 0.18 * b01);
  ctx.arc(px, py, 10, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // ========== 5) 最里面：能量球 ==========
  // 球体渐变（多层叠加）
  for (let i = 0; i < 14; i++) {
    const t = i / 13;
    const rr = innerBallR * (1 - t * 0.95);
    const aFill = 0.14 + 0.30 * (1 - t) + 0.05 * b01;
    ctx.save();
    ctx.beginPath();
    ctx.fillStyle = hexToRgba(color, aFill);
    ctx.arc(cx, cy, rr, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }

  // 高光（左上）
  ctx.save();
  ctx.beginPath();
  ctx.fillStyle = "rgba(255,255,255,0.18)";
  ctx.arc(cx - innerBallR * 0.25, cy - innerBallR * 0.25, innerBallR * 0.55, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // 暗面（右下）
  ctx.save();
  ctx.beginPath();
  ctx.fillStyle = "rgba(0,0,0,0.22)";
  ctx.arc(cx + innerBallR * 0.22, cy + innerBallR * 0.25, innerBallR * 0.70, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

/**
 * 第二层：内圆 + 外方（squircle）胖环面
 */
function drawHybridFatRing(ctx, cx, cy, innerR, outerA, n, rotateRad, steps) {
  const pow = 2 / n;

  ctx.save();
  ctx.translate(cx, cy);
  ctx.rotate(rotateRad);
  ctx.beginPath();

  // 外轮廓（squircle）
  for (let i = 0; i <= steps; i++) {
    const t = (Math.PI * 2 * i) / steps;
    const ct = Math.cos(t);
    const st = Math.sin(t);
    const x = outerA * Math.sign(ct) * Math.pow(Math.abs(ct), pow);
    const y = outerA * Math.sign(st) * Math.pow(Math.abs(st), pow);
    if (i === 0) ctx.moveTo(x, y);
    else ctx.lineTo(x, y);
  }

  // 内轮廓（圆，反向）
  for (let i = steps; i >= 0; i--) {
    const t = (Math.PI * 2 * i) / steps;
    ctx.lineTo(innerR * Math.cos(t), innerR * Math.sin(t));
  }

  ctx.closePath();
  ctx.fill();
  ctx.restore();
}

function draw(val) {
  // 使用旧版 Canvas API
  if (!canvasContext) {
    canvasContext = uni.createCanvasContext(canvasId, instance?.proxy);
  }
  const ctx = canvasContext;

  const v = clamp(val, 0, 100);
  const S = props.size;
  const cx = S / 2;
  const cy = S / 2;

  const b01 = 0.5 + 0.5 * Math.sin(breathe.value);

  // 外圈
  const rOuterThin = S * 0.46;
  const outerW = props.outerThinWidth;
  const rDotted = rOuterThin - 6;

  // 第二层胖环（内圆外方）
  const fatOuterA = S * props.fatScale;
  const fatInnerR = S * (props.fatScale - 0.02); // 角“瘦”的关键
  const fatN = props.fatN;
  const fatSteps = props.fatSteps;

  // 进度角
  const startA = -Math.PI / 2;
  const endA = startA + Math.PI * 2 * (v / 100);

  // 清屏
  ctx.clearRect(0, 0, S, S);

  // 1) 外虚线圈
  ctx.save();
  ctx.lineWidth = 2;
  ctx.strokeStyle = props.dottedColor;
  ctx.setLineDash([2, 8]);
  ctx.beginPath();
  ctx.arc(cx, cy, rDotted, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();

  // 2) 第二层交叉胖环（不随 percent）
  ctx.save();
  ctx.fillStyle = hexToRgba(props.color, props.fatDarkAlpha);
  drawHybridFatRing(ctx, cx, cy, fatInnerR, fatOuterA, fatN, props.fatCrossAngle, fatSteps);
  ctx.restore();

  ctx.save();
  ctx.fillStyle = hexToRgba(props.color, props.fatLightAlpha);
  drawHybridFatRing(ctx, cx, cy, fatInnerR, fatOuterA, fatN, 0, fatSteps);
  ctx.restore();

  // 轻微能量叠加（不是阴影）
  ctx.save();
  ctx.fillStyle = hexToRgba(props.color, 0.08 + 0.08 * b01);
  drawHybridFatRing(ctx, cx, cy, fatInnerR, fatOuterA, fatN, 0, fatSteps);
  ctx.restore();

  // 3) 最外圈进度环（唯一跟 percent 走）
  // 暗轨道
  ctx.save();
  ctx.lineWidth = outerW;
  ctx.lineCap = "round";
  ctx.strokeStyle = props.trackColor;
  ctx.beginPath();
  ctx.arc(cx, cy, rOuterThin, 0, Math.PI * 2);
  ctx.stroke();
  ctx.restore();

  // 进度外发光
  ctx.save();
  ctx.lineWidth = outerW + 3;
  ctx.lineCap = "round";
  ctx.strokeStyle = hexToRgba(props.color, 0.12 + 0.10 * b01);
  ctx.beginPath();
  ctx.arc(cx, cy, rOuterThin, startA, endA);
  ctx.stroke();
  ctx.restore();

  // 进度实体
  ctx.save();
  ctx.lineWidth = outerW;
  ctx.lineCap = "round";
  ctx.strokeStyle = hexToRgba(props.color, 0.98);
  ctx.beginPath();
  ctx.arc(cx, cy, rOuterThin, startA, endA);
  ctx.stroke();
  ctx.restore();

  // 端点亮点
  const dx = cx + rOuterThin * Math.cos(endA);
  const dy = cy + rOuterThin * Math.sin(endA);
  ctx.save();
  ctx.fillStyle = hexToRgba(props.color, 0.95);
  ctx.beginPath();
  ctx.arc(dx, dy, 3, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // 4) 内层核心（按你的图：遮罩圆 + 实心圆环 + 线 + 能量球）
  drawInnerCore(ctx, cx, cy, S, props.color, breathe.value, orbitRot.value);

  // 5) 中心文字
  ctx.save();
  ctx.setFillStyle("#fff");
  ctx.setFontSize(Math.floor(S * 0.14));
  ctx.setTextAlign("center");
  ctx.setTextBaseline("middle");
  ctx.fillText(`${Math.round(v)}%`, cx, cy);
  ctx.restore();

  // 绘制到屏幕
  ctx.draw();
}

function startFxLoop() {
  stopFxLoop();
  if (!props.enableFx) return;
  // 降低 FPS 从 28 到 15,减少重绘频率
  const interval = Math.max(50, Math.floor(1000 / 15)); // 约 15 FPS
  fxTimer = setInterval(() => {
    orbitRot.value += 0.03;
    if (orbitRot.value > Math.PI * 2) orbitRot.value -= Math.PI * 2;

    breathe.value += 0.07;
    if (breathe.value > Math.PI * 2) breathe.value -= Math.PI * 2;

    draw(props.percent);
  }, interval);
}

function stopFxLoop() {
  if (fxTimer) {
    clearInterval(fxTimer);
    fxTimer = null;
  }
}

onMounted(async () => {
  await nextTick();
  // 延迟绘制,确保 Canvas 节点完全准备好
  setTimeout(() => {
    draw(props.percent);
    startFxLoop();
  }, 100);
});

onUnmounted(() => {
  stopFxLoop();
});

watch(
  () => [props.percent, props.color, props.size, props.fatScale, props.fatN, props.fatSteps, props.fatCrossAngle],
  async () => {
    await nextTick();
    draw(props.percent);
  }
);
</script>

<style scoped>
.ability-ring {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: flex-start;
}
.cvs {
  display: block;
}
.right {
  flex: 1;
  padding-left: 32rpx;
  display: flex;
  align-items: center;
}
.right-text {
  color: rgba(255, 255, 255, 0.92);
  font-size: 36rpx;
  font-weight: 600;
}
</style>
