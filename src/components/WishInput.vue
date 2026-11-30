<script setup>
import { ref, computed, nextTick } from 'vue';
import { useWishEnergy } from '../composables/useWishEnergy';

const emit = defineEmits(['submit']);

const { count, stability, countdownStr, consumeEnergy, MAX_ENERGY, MAX_STABILITY } = useWishEnergy();

const wishInput = ref('');
const textareaRef = ref(null);
const isFocused = ref(false);
const isSubmitting = ref(false);
const burstActive = ref(false);
const maxLength = 80;

const allExampleWishes = [
  '想要永远不用工作',
  '希望变身亿万富翁',
  '想让大家都听我的',
  '希望每天都能睡到自然醒',
  '想拥有花不完的钱和健康的身体',
  '希望讨厌的人立刻消失在我眼前',
  '想变成世界上最聪明的人',
  '希望时光倒流回到十年前',
  '想让我喜欢的人立刻爱上我'
];

const examplePage = ref(0);
const visibleExamples = computed(() => {
  const start = (examplePage.value * 3) % allExampleWishes.length;
  return allExampleWishes.slice(start, start + 3);
});

function shuffleExamples() {
  examplePage.value = (examplePage.value + 1) % Math.ceil(allExampleWishes.length / 3);
}

const remainingChars = computed(() => maxLength - wishInput.value.length);
const lengthProgress = computed(() => Math.min(100, (wishInput.value.length / maxLength) * 100));
const canSubmit = computed(
  () => Boolean(wishInput.value.trim()) && wishInput.value.length <= maxLength && !isSubmitting.value && count.value > 0
);

const statusLabel = computed(() => {
  if (count.value <= 0) return '魔力枯竭';
  if (wishInput.value.trim()) return '契约就绪';
  return '等待铭刻';
});

function autoResize() {
  const el = textareaRef.value;
  if (!el) return;
  el.style.height = 'auto';
  el.style.height = `${Math.min(el.scrollHeight, 150)}px`;
}

function handleKeydown(e) {
  if (e.key === 'Enter' && !e.shiftKey && !e.isComposing) {
    e.preventDefault();
    handleSubmit();
  }
}

function handleSubmit() {
  if (!canSubmit.value) return;

  if (consumeEnergy()) {
    isSubmitting.value = true;
    burstActive.value = true;
    const text = wishInput.value.trim();

    setTimeout(() => {
      emit('submit', text);
      isSubmitting.value = false;
      burstActive.value = false;
    }, 360);
  }
}

async function fillExampleWish(wish) {
  wishInput.value = wish;
  await nextTick();
  autoResize();
  textareaRef.value?.focus();
}
</script>

<template>
  <div class="altar-container">
    <!-- 主黑曜石铭刻祭坛 -->
    <section class="altar-panel" :class="{ 'is-focused': isFocused, 'is-ready': canSubmit, 'is-bursting': burstActive }">
      <!-- 四角炼金装饰角标 -->
      <span class="corner tl" aria-hidden="true"></span>
      <span class="corner tr" aria-hidden="true"></span>
      <span class="corner bl" aria-hidden="true"></span>
      <span class="corner br" aria-hidden="true"></span>

      <div class="altar-header">
        <div class="altar-title-group">
          <span class="clause-tag">CLAUSE I</span>
          <h2 class="input-title">契约内容</h2>
        </div>
        <div class="status-pill" :class="{ ready: canSubmit, empty: count <= 0 }">
          <span class="status-dot"></span>
          <span>{{ statusLabel }}</span>
        </div>
      </div>

      <!-- 铭刻输入区 -->
      <div class="input-wrapper">
        <textarea
          ref="textareaRef"
          v-model="wishInput"
          rows="2"
          class="wish-textarea"
          placeholder="在此写下你内心最真实的渴望……越贪婪，越有趣。"
          :maxlength="maxLength"
          @focus="isFocused = true"
          @blur="isFocused = false"
          @input="autoResize"
          @keydown="handleKeydown"
        ></textarea>

        <div class="input-meta">
          <span class="shortcut-hint">Enter 直接缔约 · Shift+Enter 换行</span>
          <span class="char-counter" :class="{ warning: remainingChars < 10 }">
            剩余 <strong>{{ remainingChars }}</strong> 字
          </span>
        </div>

        <!-- 动态能量进度细条 -->
        <div class="progress-track" aria-hidden="true">
          <div
            class="progress-fill"
            :class="{ warning: remainingChars < 10 }"
            :style="{ width: `${lengthProgress}%` }"
          ></div>
        </div>
      </div>

      <!-- 契约仪表盘：魔力与灵魂稳定度 -->
      <div class="meters-bar">
        <div class="meter-group" title="每次许愿消耗 1 点魔力，每 10 分钟自动恢复 1 点">
          <span class="meter-label">魔力结晶</span>
          <div class="crystals">
            <span
              v-for="i in MAX_ENERGY"
              :key="'e' + i"
              class="crystal"
              :class="{ active: i <= count }"
            ></span>
          </div>
          <span v-if="count < MAX_ENERGY && countdownStr" class="cd-badge">
            {{ countdownStr }}
          </span>
        </div>

        <div class="meter-divider" aria-hidden="true"></div>

        <div class="meter-group" title="触发禁忌内容会损毁灵魂稳定度；完成一次合规许愿即可重塑">
          <span class="meter-label">灵魂稳定</span>
          <div class="stability-bars">
            <span
              v-for="i in MAX_STABILITY"
              :key="'s' + i"
              class="s-bar"
              :class="{ active: i <= stability, low: stability <= 2 && i <= stability }"
            ></span>
          </div>
        </div>
      </div>

      <!-- 灵魂耗尽警示 -->
      <Transition name="fade">
        <div v-if="stability <= 0" class="stability-alert">
          <div class="alert-title">「 灵魂已支离破碎…… 」</div>
          <p>因果律已拒绝你的连接。唯有完成一次纯粹的愿望，方可重塑灵魂。</p>
        </div>
      </Transition>

      <!-- 押印缔约主按钮 -->
      <div class="submit-stage">
        <button
          type="button"
          class="seal-button"
          :class="{ unlocked: canSubmit, bursting: burstActive }"
          :disabled="!canSubmit"
          @click="handleSubmit"
        >
          <span class="btn-shimmer" aria-hidden="true"></span>
          <span class="btn-ripple" aria-hidden="true"></span>
          <span class="btn-inner">
            <svg v-if="!isSubmitting" class="seal-icon" viewBox="0 0 24 24" width="18" height="18" fill="none">
              <path
                d="M12 2L14.8 8.6L22 9.3L16.5 14L18.2 21L12 17.3L5.8 21L7.5 14L2 9.3L9.2 8.6L12 2Z"
                stroke="currentColor"
                stroke-width="1.6"
                stroke-linejoin="round"
              />
            </svg>
            <span v-if="isSubmitting" class="submitting-text">契约封印开启中...</span>
            <span v-else-if="count <= 0">魔力充能中 ({{ countdownStr || '请稍候' }})</span>
            <span v-else-if="!wishInput.trim()">铭刻愿望以解封</span>
            <span v-else>押印 · 签订契约</span>
          </span>
        </button>
      </div>
    </section>

    <!-- 恶魔低语：示例愿望 -->
    <div class="whispers-section">
      <div class="whispers-header">
        <span class="whispers-title">✦ 常见欲望低语</span>
        <button type="button" class="shuffle-btn" @click="shuffleExamples">
          换一批 ↻
        </button>
      </div>

      <div class="whispers-grid">
        <button
          v-for="wish in visibleExamples"
          :key="wish"
          type="button"
          class="whisper-chip"
          @click="fillExampleWish(wish)"
        >
          <span class="chip-quote">“</span>
          <span class="chip-text">{{ wish }}</span>
          <span class="chip-quote">”</span>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.altar-container {
  width: 100%;
  max-width: 580px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.altar-panel {
  position: relative;
  background: linear-gradient(160deg, rgba(22, 18, 36, 0.88) 0%, rgba(11, 9, 19, 0.92) 100%);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(212, 175, 55, 0.24);
  border-radius: var(--radius-lg);
  padding: 18px 22px 20px;
  box-shadow:
    0 24px 60px rgba(0, 0, 0, 0.65),
    inset 0 1px 0 rgba(255, 255, 255, 0.06);
  transition: border-color 0.4s ease, box-shadow 0.4s ease, transform 0.35s var(--ease-dramatic);
}

.altar-panel.is-focused {
  border-color: rgba(168, 85, 247, 0.62);
  box-shadow:
    0 24px 70px rgba(0, 0, 0, 0.72),
    0 0 38px rgba(168, 85, 247, 0.22),
    inset 0 1px 0 rgba(243, 220, 146, 0.14);
}

.altar-panel.is-ready {
  border-color: rgba(212, 175, 55, 0.55);
}

.altar-panel.is-bursting {
  transform: scale(0.985);
  box-shadow:
    0 0 60px rgba(168, 85, 247, 0.45),
    0 0 110px rgba(225, 29, 72, 0.22);
}

/* 四角装饰 */
.corner {
  position: absolute;
  width: 12px;
  height: 12px;
  border-color: var(--gold-primary);
  border-style: solid;
  opacity: 0.65;
  pointer-events: none;
  transition: opacity 0.3s ease, border-color 0.3s ease;
}
.altar-panel.is-focused .corner {
  opacity: 1;
  border-color: var(--gold-bright);
}
.corner.tl { top: 8px; left: 8px; border-width: 1.5px 0 0 1.5px; border-top-left-radius: 4px; }
.corner.tr { top: 8px; right: 8px; border-width: 1.5px 1.5px 0 0; border-top-right-radius: 4px; }
.corner.bl { bottom: 8px; left: 8px; border-width: 0 0 1.5px 1.5px; border-bottom-left-radius: 4px; }
.corner.br { bottom: 8px; right: 8px; border-width: 0 1.5px 1.5px 0; border-bottom-right-radius: 4px; }

.altar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.altar-title-group {
  display: flex;
  align-items: baseline;
  gap: 10px;
}

.clause-tag {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 2px;
  color: var(--gold-primary);
  opacity: 0.85;
}

.input-title {
  font-family: var(--font-serif);
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: 2px;
}

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 0.72rem;
  font-family: var(--font-mono);
  color: var(--text-muted);
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--border-subtle);
  transition: all 0.3s ease;
}

.status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--text-muted);
}

.status-pill.ready {
  color: var(--gold-bright);
  border-color: rgba(212, 175, 55, 0.45);
  background: rgba(212, 175, 55, 0.1);
}

.status-pill.ready .status-dot {
  background: var(--gold-bright);
  box-shadow: 0 0 8px var(--gold-primary);
}

.status-pill.empty {
  color: var(--crimson-bright);
  border-color: rgba(225, 29, 72, 0.4);
  background: rgba(225, 29, 72, 0.1);
}

.status-pill.empty .status-dot {
  background: var(--crimson-bright);
}

/* 输入框 */
.input-wrapper {
  position: relative;
  background: rgba(6, 5, 11, 0.65);
  border: 1px solid rgba(244, 239, 230, 0.12);
  border-radius: var(--radius-md);
  padding: 12px 16px 10px;
  margin-bottom: 14px;
  overflow: hidden;
  transition: border-color 0.3s ease, background-color 0.3s ease;
}

.altar-panel.is-focused .input-wrapper {
  border-color: rgba(168, 85, 247, 0.55);
  background: rgba(8, 6, 15, 0.85);
}

.wish-textarea {
  width: 100%;
  min-height: 46px;
  max-height: 96px;
  resize: none;
  border: none;
  outline: none;
  background: transparent;
  font-size: 1.04rem;
  line-height: 1.55;
  color: var(--text-primary);
  letter-spacing: 0.02em;
}

.wish-textarea::placeholder {
  color: rgba(181, 174, 194, 0.42);
  font-style: italic;
}

.input-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 8px;
  font-size: 0.74rem;
  color: var(--text-muted);
}

.shortcut-hint {
  opacity: 0.7;
}

.char-counter {
  font-family: var(--font-mono);
  color: var(--text-secondary);
}

.char-counter strong {
  color: var(--gold-bright);
  font-weight: 600;
}

.char-counter.warning,
.char-counter.warning strong {
  color: var(--crimson-bright);
}

.progress-track {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 2px;
  background: rgba(255, 255, 255, 0.05);
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--arcane-purple), var(--gold-primary));
  transition: width 0.25s ease, background 0.25s ease;
}

.progress-fill.warning {
  background: linear-gradient(90deg, #f97316, var(--crimson-bright));
}

/* 能量与稳定度仪表盘 */
.meters-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  padding: 9px 14px;
  margin-bottom: 14px;
  background: rgba(255, 255, 255, 0.025);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
}

.meter-group {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: help;
}

.meter-label {
  font-size: 0.74rem;
  color: var(--text-muted);
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.crystals {
  display: flex;
  align-items: center;
  gap: 8px;
}

.crystal {
  width: 10px;
  height: 10px;
  transform: rotate(45deg);
  border: 1.5px solid rgba(168, 85, 247, 0.38);
  background: rgba(168, 85, 247, 0.06);
  transition: all 0.35s var(--ease-bounce);
}

.crystal.active {
  background: linear-gradient(135deg, #c084fc, #7c3aed);
  border-color: #e9d5ff;
  box-shadow: 0 0 10px rgba(168, 85, 247, 0.85);
}

.cd-badge {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: #d8b4fe;
  background: rgba(168, 85, 247, 0.14);
  padding: 2px 7px;
  border-radius: 999px;
  border: 1px solid rgba(168, 85, 247, 0.28);
}

.meter-divider {
  width: 1px;
  height: 18px;
  background: var(--border-subtle);
}

.stability-bars {
  display: flex;
  align-items: center;
  gap: 4px;
}

.s-bar {
  width: 10px;
  height: 6px;
  border-radius: 2px;
  background: rgba(225, 29, 72, 0.12);
  border: 1px solid rgba(225, 29, 72, 0.28);
  transition: all 0.3s ease;
}

.s-bar.active {
  background: var(--crimson-primary);
  border-color: var(--crimson-bright);
  box-shadow: 0 0 8px rgba(225, 29, 72, 0.65);
}

.s-bar.low {
  animation: dangerBlink 1.2s infinite ease-in-out;
}

@keyframes dangerBlink {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}

.stability-alert {
  background: rgba(225, 29, 72, 0.12);
  border: 1px solid rgba(225, 29, 72, 0.5);
  border-radius: var(--radius-md);
  padding: 12px 16px;
  margin-bottom: 18px;
  text-align: center;
}

.alert-title {
  color: var(--crimson-bright);
  font-family: var(--font-serif);
  font-weight: 700;
  font-size: 0.92rem;
  margin-bottom: 4px;
}

.stability-alert p {
  font-size: 0.78rem;
  color: #fda4af;
}

/* 主按钮 */
.submit-stage {
  display: flex;
  justify-content: center;
}

.seal-button {
  position: relative;
  width: 100%;
  padding: 13px 24px;
  border-radius: var(--radius-md);
  border: 1px solid rgba(244, 239, 230, 0.12);
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-muted);
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 3px;
  overflow: hidden;
  transition: all 0.35s var(--ease-dramatic);
}

.seal-button.unlocked {
  background: linear-gradient(125deg, #2d124d 0%, #581c87 38%, #9f1239 100%);
  border-color: rgba(243, 220, 146, 0.6);
  color: #fff9eb;
  box-shadow:
    0 12px 32px rgba(159, 18, 57, 0.35),
    0 0 24px rgba(168, 85, 247, 0.25),
    inset 0 1px 0 rgba(255, 249, 235, 0.3);
}

.seal-button.unlocked:hover {
  transform: translateY(-2px);
  border-color: var(--gold-bright);
  box-shadow:
    0 16px 40px rgba(159, 18, 57, 0.5),
    0 0 36px rgba(168, 85, 247, 0.42),
    inset 0 1px 0 rgba(255, 249, 235, 0.45);
}

.seal-button.unlocked:active {
  transform: translateY(1px) scale(0.99);
}

.seal-button:disabled {
  cursor: not-allowed;
}

.btn-inner {
  position: relative;
  z-index: 2;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.seal-icon {
  color: var(--gold-bright);
  transition: transform 0.5s var(--ease-dramatic);
}

.seal-button.unlocked:hover .seal-icon {
  transform: rotate(72deg) scale(1.1);
}

.btn-shimmer {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    105deg,
    transparent 20%,
    rgba(243, 220, 146, 0.22) 48%,
    rgba(255, 255, 255, 0.32) 50%,
    rgba(243, 220, 146, 0.18) 52%,
    transparent 80%
  );
  transform: translateX(-120%);
  pointer-events: none;
}

.seal-button.unlocked .btn-shimmer {
  animation: shimmerSweep 3.4s infinite ease-in-out;
}

@keyframes shimmerSweep {
  0% { transform: translateX(-120%); }
  45%, 100% { transform: translateX(130%); }
}

.btn-ripple {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(243, 220, 146, 0.9), rgba(168, 85, 247, 0.4), transparent);
  transform: translate(-50%, -50%) scale(0);
  opacity: 0;
  pointer-events: none;
}

.seal-button.bursting .btn-ripple {
  animation: rippleBurst 0.45s ease-out forwards;
}

@keyframes rippleBurst {
  0% { transform: translate(-50%, -50%) scale(0.5); opacity: 1; }
  100% { transform: translate(-50%, -50%) scale(22); opacity: 0; }
}

/* 恶魔低语示例 */
.whispers-section {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.whispers-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 4px;
}

.whispers-title {
  font-size: 0.78rem;
  color: var(--text-muted);
  letter-spacing: 1.5px;
}

.shuffle-btn {
  background: transparent;
  border: none;
  color: var(--gold-primary);
  font-size: 0.76rem;
  letter-spacing: 0.5px;
  opacity: 0.8;
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.shuffle-btn:hover {
  opacity: 1;
  transform: translateX(1px);
}

.whispers-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.whisper-chip {
  flex: 1 1 160px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 2px;
  padding: 8px 12px;
  background: rgba(18, 15, 29, 0.65);
  border: 1px solid rgba(244, 239, 230, 0.09);
  border-radius: var(--radius-md);
  color: var(--text-secondary);
  font-size: 0.82rem;
  transition: all 0.25s var(--ease-dramatic);
}

.whisper-chip:hover {
  color: var(--gold-bright);
  border-color: rgba(212, 175, 55, 0.48);
  background: rgba(212, 175, 55, 0.08);
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
}

.chip-quote {
  color: var(--gold-primary);
  opacity: 0.6;
  font-family: var(--font-serif);
}

@media (max-width: 640px) {
  .altar-panel {
    padding: 20px 18px 22px;
  }

  .shortcut-hint {
    display: none;
  }

  .meters-bar {
    flex-direction: column;
    align-items: stretch;
    gap: 10px;
  }

  .meter-group {
    justify-content: space-between;
  }

  .meter-divider {
    width: 100%;
    height: 1px;
  }
}
</style>
