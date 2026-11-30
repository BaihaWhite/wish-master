<script setup>
import { computed } from 'vue';

const props = defineProps({
  currentStep: {
    type: Number,
    required: true,
    validator: (value) => value >= 1 && value <= 3
  },
  wishText: {
    type: String,
    default: ''
  }
});

const steps = [
  {
    id: 1,
    code: 'PHASE 01',
    text: '正在扫描灵魂签署痕迹...',
    sub: 'VERIFYING_SOUL_SIGNATURE'
  },
  {
    id: 2,
    code: 'PHASE 02',
    text: '正在检索因果律漏洞...',
    sub: 'EXPLOITING_SEMANTIC_LOOPHOLE'
  },
  {
    id: 3,
    code: 'PHASE 03',
    text: '正在坍缩不可逆的现实...',
    sub: 'LOCKING_IRREVERSIBLE_REALITY'
  }
];

const currentMeta = computed(() => {
  return steps.find((s) => s.id === props.currentStep) || steps[0];
});
</script>

<template>
  <div class="ritual-stage">
    <!-- 顶部核心演算罗盘 -->
    <div class="compass-chamber">
      <div class="compass-rings" :class="`step-${currentStep}`" aria-hidden="true">
        <svg class="ring-outer" viewBox="0 0 220 220" fill="none">
          <circle cx="110" cy="110" r="102" stroke="currentColor" stroke-width="1" stroke-dasharray="6 6" opacity="0.55" />
          <circle cx="110" cy="110" r="90" stroke="currentColor" stroke-width="0.8" opacity="0.25" />
          <polygon points="110,16 192,158 28,158" stroke="currentColor" stroke-width="0.9" opacity="0.4" />
        </svg>
        <svg class="ring-inner" viewBox="0 0 220 220" fill="none">
          <circle cx="110" cy="110" r="68" stroke="currentColor" stroke-width="1.2" stroke-dasharray="14 8" opacity="0.7" />
          <polygon points="110,176 168,76 52,76" stroke="currentColor" stroke-width="0.9" opacity="0.55" />
        </svg>
        <div class="compass-core">
          <span class="core-phase">0{{ currentStep }}</span>
          <span class="core-label">/{{ steps.length }}</span>
        </div>
      </div>

      <div class="live-telemetry">
        <span class="telemetry-dot"></span>
        <span class="telemetry-text">{{ currentMeta.sub }}</span>
      </div>
    </div>

    <!-- 正在被审查/钻漏洞的愿望预览 -->
    <div v-if="wishText" class="wish-scan-box">
      <div class="scan-beam" aria-hidden="true"></div>
      <div class="scan-label">TARGET DESIRE // 逻辑解析对象</div>
      <p class="scan-wish">「 {{ wishText }} 」</p>
    </div>

    <!-- 三阶段仪式时间轴 -->
    <div class="steps-timeline">
      <div
        v-for="step in steps"
        :key="step.id"
        class="step-row"
        :class="{
          active: step.id === currentStep,
          completed: step.id < currentStep
        }"
      >
        <div class="step-node">
          <span v-if="step.id < currentStep" class="node-check">✓</span>
          <span v-else class="node-num">0{{ step.id }}</span>
        </div>

        <div class="step-info">
          <div class="step-top">
            <span class="step-text">{{ step.text }}</span>
            <span v-if="step.id === currentStep" class="step-pulse-tag">执行中</span>
            <span v-else-if="step.id < currentStep" class="step-done-tag">已锁定</span>
          </div>
          <div v-if="step.id === currentStep" class="step-bar">
            <div class="step-bar-glow"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.ritual-stage {
  width: 100%;
  max-width: 560px;
  margin: 0 auto;
  padding: 28px 26px;
  background: linear-gradient(165deg, rgba(22, 16, 38, 0.9) 0%, rgba(10, 8, 18, 0.94) 100%);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(168, 85, 247, 0.35);
  border-radius: var(--radius-lg);
  box-shadow:
    0 24px 64px rgba(0, 0, 0, 0.7),
    0 0 45px rgba(168, 85, 247, 0.16);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 22px;
}

.compass-chamber {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.compass-rings {
  position: relative;
  width: 148px;
  height: 148px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--gold-primary);
  transition: color 0.5s ease;
}

.compass-rings.step-2 {
  color: var(--arcane-purple);
}

.compass-rings.step-3 {
  color: var(--crimson-bright);
}

.ring-outer,
.ring-inner {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.ring-outer {
  animation: spinCompass 14s linear infinite;
}

.ring-inner {
  animation: spinCompassRev 8s linear infinite;
}

.compass-rings.step-3 .ring-outer {
  animation-duration: 5s;
}

.compass-rings.step-3 .ring-inner {
  animation-duration: 3.2s;
}

@keyframes spinCompass {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes spinCompassRev {
  from { transform: rotate(360deg); }
  to { transform: rotate(0deg); }
}

.compass-core {
  position: relative;
  z-index: 2;
  width: 68px;
  height: 68px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(24, 18, 42, 0.95), rgba(8, 6, 15, 0.98));
  border: 1px solid currentColor;
  box-shadow: 0 0 24px currentColor;
  display: flex;
  align-items: baseline;
  justify-content: center;
  padding-top: 18px;
  font-family: var(--font-mono);
}

.core-phase {
  font-size: 1.45rem;
  font-weight: 700;
  color: var(--text-primary);
}

.core-label {
  font-size: 0.72rem;
  color: var(--text-muted);
  margin-left: 2px;
}

.live-telemetry {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 4px 12px;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--border-subtle);
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 1.5px;
  color: var(--gold-bright);
}

.telemetry-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--crimson-bright);
  box-shadow: 0 0 8px var(--crimson-bright);
  animation: blinkDot 0.9s infinite ease-in-out;
}

@keyframes blinkDot {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 1; }
}

/* 扫描目标框 */
.wish-scan-box {
  position: relative;
  width: 100%;
  padding: 14px 18px;
  border-radius: var(--radius-md);
  background: rgba(6, 5, 11, 0.72);
  border: 1px solid rgba(225, 29, 72, 0.28);
  text-align: center;
  overflow: hidden;
}

.scan-beam {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 35%;
  background: linear-gradient(90deg, transparent, rgba(225, 29, 72, 0.22), transparent);
  animation: scanSweep 2.1s infinite ease-in-out;
  pointer-events: none;
}

@keyframes scanSweep {
  0% { left: -35%; }
  100% { left: 105%; }
}

.scan-label {
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 2px;
  color: var(--crimson-bright);
  opacity: 0.85;
  margin-bottom: 6px;
}

.scan-wish {
  position: relative;
  z-index: 1;
  font-family: var(--font-serif);
  font-size: 1.05rem;
  color: var(--text-primary);
  font-style: italic;
}

/* 步骤列表 */
.steps-timeline {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.step-row {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 12px 14px;
  border-radius: var(--radius-md);
  border: 1px solid rgba(244, 239, 230, 0.06);
  background: rgba(255, 255, 255, 0.02);
  transition: all 0.4s var(--ease-dramatic);
}

.step-row.active {
  border-color: rgba(212, 175, 55, 0.48);
  background: rgba(212, 175, 55, 0.07);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
}

.step-row.completed {
  border-color: rgba(168, 85, 247, 0.28);
  background: rgba(168, 85, 247, 0.06);
}

.step-node {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  border: 1.5px solid rgba(244, 239, 230, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: var(--font-mono);
  font-size: 0.74rem;
  color: var(--text-muted);
  flex-shrink: 0;
  transition: all 0.35s ease;
}

.step-row.active .step-node {
  border-color: var(--gold-bright);
  background: rgba(212, 175, 55, 0.2);
  color: var(--gold-bright);
  box-shadow: 0 0 12px rgba(212, 175, 55, 0.45);
}

.step-row.completed .step-node {
  border-color: var(--arcane-purple);
  background: var(--arcane-purple);
  color: #fff;
}

.step-info {
  flex: 1;
  min-width: 0;
}

.step-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.step-text {
  font-size: 0.94rem;
  color: var(--text-muted);
  transition: color 0.35s ease;
}

.step-row.active .step-text {
  color: var(--text-primary);
  font-weight: 600;
  letter-spacing: 0.5px;
}

.step-row.completed .step-text {
  color: #d8b4fe;
  text-decoration: line-through;
  opacity: 0.78;
}

.step-pulse-tag {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: var(--gold-bright);
  white-space: nowrap;
}

.step-done-tag {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: #c084fc;
  white-space: nowrap;
}

.step-bar {
  margin-top: 8px;
  height: 2px;
  width: 100%;
  background: rgba(255, 255, 255, 0.08);
  border-radius: 999px;
  overflow: hidden;
}

.step-bar-glow {
  height: 100%;
  width: 45%;
  background: linear-gradient(90deg, transparent, var(--gold-bright), var(--arcane-purple), transparent);
  animation: progressSlide 1.3s infinite ease-in-out;
}

@keyframes progressSlide {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(260%); }
}

@media (max-width: 640px) {
  .ritual-stage {
    padding: 22px 18px;
  }

  .step-text {
    font-size: 0.88rem;
  }
}
</style>
