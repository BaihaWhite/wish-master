<script setup>
import { ref, computed, onMounted, nextTick } from 'vue';
import { animate } from 'animejs';
import { snapdom } from '@zumer/snapdom';

const props = defineProps({
  signData: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['restart']);

const cardRef = ref(null);
const sealRef = ref(null);
const posterRef = ref(null);

const isDownloading = ref(false);
const isCopied = ref(false);
const toastMessage = ref('');
let toastTimer = null;

// 基于愿望与实现场景生成确定性短哈希编号（无状态、不带年份）
function computeShortHash(input) {
  let hash = 0x811c9dc5;
  for (let i = 0; i < input.length; i++) {
    hash ^= input.charCodeAt(i);
    hash = Math.imul(hash, 0x01000193);
  }
  return (hash >>> 0).toString(16).toUpperCase().padStart(8, '0').slice(0, 6);
}

const contractId = computed(() => {
  const seed = `${props.signData.confirmed_wish || ''}|${props.signData.realization_scenario || ''}`;
  return `NO.${computeShortHash(seed)}`;
});

const contractDate = ref('');

function initContractDate() {
  const now = new Date();
  const y = now.getFullYear();
  const m = String(now.getMonth() + 1).padStart(2, '0');
  const d = String(now.getDate()).padStart(2, '0');
  contractDate.value = `${y}.${m}.${d}`;
}

initContractDate();

// 3D 视差倾斜状态
const tilt = ref({ rx: 0, ry: 0, gx: 50, gy: 50, hovering: false });

const cardTiltStyle = computed(() => {
  if (!tilt.value.hovering) {
    return {
      transform: 'perspective(1100px) rotateX(0deg) rotateY(0deg)',
      '--gx': '50%',
      '--gy': '50%'
    };
  }
  return {
    transform: `perspective(1100px) rotateX(${tilt.value.rx}deg) rotateY(${tilt.value.ry}deg)`,
    '--gx': `${tilt.value.gx}%`,
    '--gy': `${tilt.value.gy}%`
  };
});

function handleCardMove(e) {
  const el = cardRef.value;
  if (!el) return;
  const rect = el.getBoundingClientRect();
  const x = (e.clientX - rect.left) / rect.width;
  const y = (e.clientY - rect.top) / rect.height;
  tilt.value = {
    rx: Number(((0.5 - y) * 7).toFixed(2)),
    ry: Number(((x - 0.5) * 7).toFixed(2)),
    gx: Number((x * 100).toFixed(1)),
    gy: Number((y * 100).toFixed(1)),
    hovering: true
  };
}

function handleCardLeave() {
  tilt.value = { rx: 0, ry: 0, gx: 50, gy: 50, hovering: false };
}

function showToast(msg) {
  toastMessage.value = msg;
  if (toastTimer) clearTimeout(toastTimer);
  toastTimer = setTimeout(() => {
    toastMessage.value = '';
  }, 2600);
}

function handleRestart() {
  emit('restart');
}

async function handleCopyText() {
  const text = [
    `【完美许愿器 · 契约裁决 ${contractId.value}】`,
    `原定愿望：「${props.signData.confirmed_wish}」`,
    `实现场景：${props.signData.realization_scenario}`,
    `—— 所有的愿望都已在暗中标好了代价 (wish.closeai.moe)`
  ].join('\n\n');

  try {
    await navigator.clipboard.writeText(text);
    isCopied.value = true;
    showToast('契约文案已复制到剪贴板');
    setTimeout(() => {
      isCopied.value = false;
    }, 2000);
  } catch (err) {
    console.error('复制失败:', err);
    showToast('复制失败，请手动选中文字复制');
  }
}

async function handleDownload() {
  if (!posterRef.value || isDownloading.value) return;
  isDownloading.value = true;

  try {
    await nextTick();
    const result = await snapdom(posterRef.value, {
      scale: 2,
      backgroundColor: '#09070f'
    });

    const filename = `PerfectWish_${contractId.value.replace('.', '_')}_${Date.now()}`;
    await result.download({ format: 'png', filename });
    showToast('典藏契约图已保存，快去分享你的“好运”吧');
  } catch (error) {
    console.error('保存契约失败:', error);
    showToast('保存失败，请直接截屏留存契约');
  } finally {
    isDownloading.value = false;
  }
}

onMounted(async () => {
  await nextTick();
  if (cardRef.value) {
    animate(cardRef.value, {
      opacity: [0, 1],
      translateY: [28, 0],
      scale: [0.95, 1],
      duration: 750,
      ease: 'outExpo'
    });
  }
  if (sealRef.value) {
    animate(sealRef.value, {
      opacity: [0, 1],
      scale: [2.4, 1],
      rotate: [-36, -16],
      delay: 420,
      duration: 680,
      ease: 'outElastic(1, .65)'
    });
  }
});
</script>

<template>
  <div class="result-stage">
    <!-- 1. 网页端交互契约卡（支持 3D 视差 + 金属流光 + 印章砸落动效） -->
    <div
      ref="cardRef"
      class="contract-card"
      :class="{ hovering: tilt.hovering }"
      :style="cardTiltStyle"
      @pointermove="handleCardMove"
      @pointerleave="handleCardLeave"
    >
      <!-- 光标高光反光层 -->
      <div class="card-glare" aria-hidden="true"></div>

      <!-- 顶部烫金仪式条 -->
      <div class="card-topbar">
        <span class="topbar-id">{{ contractId }}</span>
        <span class="topbar-badge">✦ 因果律裁决书 ✦</span>
        <span class="topbar-date">{{ contractDate }}</span>
      </div>

      <div class="card-inner">
        <!-- 原定愿望区 -->
        <div class="wish-block">
          <div class="section-eyebrow">THE DESIRE // 甲方原定愿望</div>
          <h2 class="wish-quote">「 {{ props.signData.confirmed_wish }} 」</h2>
        </div>

        <!-- 菱形分割线 -->
        <div class="ornate-divider" aria-hidden="true">
          <span class="div-line"></span>
          <span class="div-label">契约达成情况</span>
          <span class="div-line"></span>
        </div>

        <!-- 反转实现场景区 -->
        <div class="realization-block">
          <div class="verdict-pill">
            <span class="verdict-dot"></span>
            <span>实现场景 · 逻辑检查通过</span>
          </div>

          <p class="scenario-text">{{ props.signData.realization_scenario }}</p>

          <!-- 动态砸落的矢量猩红火漆印章 -->
          <div ref="sealRef" class="wax-seal" aria-hidden="true">
            <svg viewBox="0 0 120 120" width="108" height="108" fill="none">
              <circle cx="60" cy="60" r="54" stroke="#e11d48" stroke-width="2.5" stroke-dasharray="4 3" opacity="0.88" />
              <circle cx="60" cy="60" r="48" stroke="#e11d48" stroke-width="1.8" opacity="0.92" />
              <circle cx="60" cy="60" r="36" stroke="#e11d48" stroke-width="1" opacity="0.55" />
              <path d="M60 15L62.5 21L60 23L57.5 21L60 15Z" fill="#e11d48" opacity="0.85" />
              <path d="M60 105L62.5 99L60 97L57.5 99L60 105Z" fill="#e11d48" opacity="0.85" />
              <text x="60" y="57" text-anchor="middle" fill="#fb7185" font-size="18" font-weight="900" letter-spacing="3" font-family="serif">
                已达成
              </text>
              <text x="60" y="73" text-anchor="middle" fill="#e11d48" font-size="8.5" font-weight="700" letter-spacing="2.2" font-family="monospace">
                EXECUTED
              </text>
            </svg>
          </div>
        </div>

        <div class="card-disclaimer">
          警告：本系统遵循严格的逻辑演绎，任何利益受损均由许愿者逻辑不严密引起。
        </div>
      </div>
    </div>

    <!-- 2. 操作按钮栏 -->
    <div class="action-bar">
      <button
        type="button"
        class="action-btn primary"
        :disabled="isDownloading"
        @click="handleDownload"
      >
        <span class="btn-shimmer" aria-hidden="true"></span>
        <span class="btn-content">
          <svg v-if="!isDownloading" viewBox="0 0 24 24" width="17" height="17" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
            <polyline points="7 10 12 15 17 10" />
            <line x1="12" y1="15" x2="12" y2="3" />
          </svg>
          <span v-else class="mini-spinner"></span>
          <span>{{ isDownloading ? '正在铸造契约图...' : '保存典藏契约图' }}</span>
        </span>
      </button>

      <button type="button" class="action-btn secondary" @click="handleCopyText">
        <span>{{ isCopied ? '✓ 已复制文案' : '复制契约文案' }}</span>
      </button>

      <button type="button" class="action-btn ghost" @click="handleRestart">
        <span>重新修正愿望 w</span>
      </button>
    </div>

    <!-- 轻提示 Toast -->
    <Transition name="fade">
      <div v-if="toastMessage" class="inline-toast" role="status">
        ✦ {{ toastMessage }}
      </div>
    </Transition>

    <!-- 底部统计提示 -->
    <div class="stats-hint">
      <p>
        完美许愿器已经处理超过 <span class="num">151万</span> 个愿望。
      </p>
      <p>
        如果你因此感到“快乐”，可以点击页面下方的按钮支持我 w
      </p>
    </div>

    <!-- ==================================================================
         3. 专用离屏高定分享海报节点（固定 540px 宽，2x 导出 = 1080px 超清）
            不改变在屏卡片尺寸，彻底消除截图闪烁与移动端拉伸变形
         ================================================================== -->
    <div class="poster-offscreen-host" aria-hidden="true">
      <div ref="posterRef" class="poster-canvas">
        <!-- 背景几何星芒水印（内联 SVG，100% 无损渲染） -->
        <svg class="poster-bg-sigil" viewBox="0 0 540 540" fill="none">
          <circle cx="270" cy="270" r="240" stroke="#d4af37" stroke-width="0.8" stroke-dasharray="5 9" opacity="0.16" />
          <circle cx="270" cy="270" r="195" stroke="#a855f7" stroke-width="0.8" opacity="0.14" />
          <polygon points="270,40 469,385 71,385" stroke="#d4af37" stroke-width="0.7" opacity="0.1" />
          <polygon points="270,500 469,155 71,155" stroke="#a855f7" stroke-width="0.7" opacity="0.1" />
        </svg>

        <!-- 双层烫金典藏边框 -->
        <div class="poster-frame">
          <span class="p-corner tl"></span>
          <span class="p-corner tr"></span>
          <span class="p-corner bl"></span>
          <span class="p-corner br"></span>

          <!-- 海报页眉元数据 -->
          <div class="poster-meta">
            <span>{{ contractId }}</span>
            <span>PERFECT WISH CONTRACT</span>
            <span>{{ contractDate }}</span>
          </div>

          <!-- 品牌头图区（完整保留必留文案） -->
          <div class="poster-brand">
            <div class="poster-star-row">
              <span class="p-line"></span>
              <span class="p-star">✦</span>
              <span class="p-line"></span>
            </div>
            <div class="poster-title">完美许愿器</div>
            <div class="poster-subtitle">" So tell me, what is it you truly desire? "</div>
          </div>

          <!-- 原定愿望匾额 -->
          <div class="poster-wish-box">
            <div class="poster-label">THE DESIRE · 原定愿望</div>
            <div class="poster-wish-text">「 {{ props.signData.confirmed_wish }} 」</div>
          </div>

          <!-- 裁决分隔符 -->
          <div class="poster-divider">
            <span class="pd-line"></span>
            <span class="pd-text">✦ CAUSALITY VERDICT · 因果律裁决 ✦</span>
            <span class="pd-line"></span>
          </div>

          <!-- 反转剧情正文卡 -->
          <div class="poster-verdict-box">
            <div class="poster-verdict-head">
              <span class="pv-dot"></span>
              <span>实现场景 · 逻辑检查通过</span>
            </div>

            <div class="poster-scenario">
              {{ props.signData.realization_scenario }}
            </div>

            <!-- 高清矢量火漆印章 -->
            <div class="poster-seal">
              <svg viewBox="0 0 120 120" width="98" height="98" fill="none">
                <circle cx="60" cy="60" r="54" stroke="#e11d48" stroke-width="2.6" stroke-dasharray="4 3" opacity="0.92" />
                <circle cx="60" cy="60" r="47" stroke="#e11d48" stroke-width="1.8" opacity="0.95" />
                <circle cx="60" cy="60" r="35" stroke="#e11d48" stroke-width="1" opacity="0.6" />
                <text x="60" y="57" text-anchor="middle" fill="#fb7185" font-size="18" font-weight="900" letter-spacing="3" font-family="serif">
                  已达成
                </text>
                <text x="60" y="73" text-anchor="middle" fill="#e11d48" font-size="8.5" font-weight="700" letter-spacing="2.2" font-family="monospace">
                  EXECUTED
                </text>
              </svg>
            </div>
          </div>

          <!-- 底部警告与典藏铭牌 -->
          <div class="poster-footer">
            <div class="poster-warning">
              所有的愿望都已在暗中标好了代价 · 任何利益受损均由许愿者逻辑不严密引起
            </div>
            <div class="poster-brand-bar">
              <span class="pb-url">wish.closeai.moe</span>
              <span class="pb-dot">·</span>
              <span class="pb-author">@阿尼亚是安妮亞</span>
              <span class="pb-dot">·</span>
              <span class="pb-engine">DeepSeek</span>
            </div>
            <div class="poster-latin">CAVEAT EMPTOR</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.result-stage {
  width: 100%;
  max-width: 620px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 22px;
}

/* =========================================
   网页端 3D 视差契约卡
   ========================================= */
.contract-card {
  position: relative;
  width: 100%;
  opacity: 0;
  background: linear-gradient(160deg, rgba(24, 18, 39, 0.94) 0%, rgba(12, 9, 21, 0.97) 100%);
  border: 1px solid rgba(212, 175, 55, 0.45);
  border-radius: var(--radius-lg);
  box-shadow:
    0 28px 70px rgba(0, 0, 0, 0.78),
    0 0 42px rgba(168, 85, 247, 0.16),
    inset 0 1px 0 rgba(243, 220, 146, 0.24);
  overflow: hidden;
  transition: transform 0.22s ease-out, box-shadow 0.35s ease;
  transform-style: preserve-3d;
}

.contract-card.hovering {
  box-shadow:
    0 34px 80px rgba(0, 0, 0, 0.85),
    0 0 54px rgba(212, 175, 55, 0.22),
    inset 0 1px 0 rgba(243, 220, 146, 0.35);
}

.card-glare {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: radial-gradient(
    360px circle at var(--gx, 50%) var(--gy, 50%),
    rgba(243, 220, 146, 0.11),
    rgba(168, 85, 247, 0.05) 38%,
    transparent 70%
  );
  opacity: 0;
  transition: opacity 0.3s ease;
}

.contract-card.hovering .card-glare {
  opacity: 1;
}

.card-topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 22px;
  background: linear-gradient(90deg, rgba(212, 175, 55, 0.12), rgba(168, 85, 247, 0.14), rgba(225, 29, 72, 0.12));
  border-bottom: 1px solid rgba(212, 175, 55, 0.25);
  font-family: var(--font-mono);
  font-size: 0.72rem;
  letter-spacing: 1.5px;
  color: var(--gold-bright);
}

.topbar-badge {
  font-family: var(--font-serif);
  font-weight: 700;
  letter-spacing: 3px;
}

.topbar-id,
.topbar-date {
  opacity: 0.72;
}

.card-inner {
  padding: 26px 26px 22px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.wish-block {
  text-align: center;
  padding: 14px 16px;
  border-radius: var(--radius-md);
  background: rgba(255, 255, 255, 0.025);
  border: 1px solid rgba(212, 175, 55, 0.16);
}

.section-eyebrow {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 2px;
  color: var(--gold-primary);
  opacity: 0.85;
  margin-bottom: 10px;
}

.wish-quote {
  font-family: var(--font-serif);
  font-size: clamp(1.22rem, 3.2vw, 1.5rem);
  font-weight: 800;
  font-style: italic;
  color: var(--gold-bright);
  line-height: 1.5;
  text-shadow: 0 2px 14px rgba(212, 175, 55, 0.22);
}

.ornate-divider {
  display: flex;
  align-items: center;
  gap: 12px;
}

.div-line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.38), transparent);
}

.div-label {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  letter-spacing: 2.5px;
  color: var(--text-muted);
}

.realization-block {
  position: relative;
  padding: 22px 22px 28px;
  border-radius: var(--radius-md);
  background: rgba(6, 5, 11, 0.66);
  border: 1px solid rgba(225, 29, 72, 0.25);
  min-height: 165px;
}

.verdict-pill {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 3px 10px;
  border-radius: 999px;
  background: rgba(225, 29, 72, 0.14);
  border: 1px solid rgba(225, 29, 72, 0.35);
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 1px;
  color: #fda4af;
  margin-bottom: 14px;
}

.verdict-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--crimson-bright);
  box-shadow: 0 0 8px var(--crimson-bright);
}

.scenario-text {
  position: relative;
  z-index: 2;
  font-size: 1.06rem;
  line-height: 1.9;
  color: var(--text-primary);
  white-space: pre-wrap;
  text-align: justify;
  letter-spacing: 0.02em;
}

.wax-seal {
  position: absolute;
  right: 12px;
  bottom: 8px;
  pointer-events: none;
  user-select: none;
  opacity: 0;
  filter: drop-shadow(0 0 12px rgba(225, 29, 72, 0.35));
}

.card-disclaimer {
  text-align: center;
  font-size: 0.73rem;
  color: var(--text-muted);
  padding-top: 12px;
  border-top: 1px solid var(--border-subtle);
}

/* =========================================
   操作按钮栏
   ========================================= */
.action-bar {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
}

.action-btn {
  position: relative;
  padding: 13px 22px;
  border-radius: var(--radius-md);
  font-size: 0.92rem;
  font-weight: 700;
  letter-spacing: 1px;
  overflow: hidden;
  transition: all 0.3s var(--ease-dramatic);
}

.action-btn.primary {
  flex: 1 1 200px;
  background: linear-gradient(125deg, #b68d2e 0%, #e4c15a 50%, #c89b32 100%);
  border: 1px solid #f7e7b4;
  color: #160f05;
  box-shadow: 0 10px 28px rgba(212, 175, 55, 0.28);
}

.action-btn.primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 14px 36px rgba(212, 175, 55, 0.44);
}

.action-btn.primary:disabled {
  opacity: 0.7;
  cursor: wait;
}

.btn-content {
  position: relative;
  z-index: 2;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.btn-shimmer {
  position: absolute;
  inset: 0;
  background: linear-gradient(105deg, transparent 25%, rgba(255, 255, 255, 0.45) 50%, transparent 75%);
  transform: translateX(-120%);
  animation: btnShine 3.6s infinite ease-in-out;
}

@keyframes btnShine {
  0% { transform: translateX(-120%); }
  45%, 100% { transform: translateX(130%); }
}

.mini-spinner {
  width: 15px;
  height: 15px;
  border: 2px solid rgba(22, 15, 5, 0.25);
  border-top-color: #160f05;
  border-radius: 50%;
  animation: spinMini 0.7s linear infinite;
}

@keyframes spinMini {
  to { transform: rotate(360deg); }
}

.action-btn.secondary {
  flex: 0 1 auto;
  background: rgba(168, 85, 247, 0.14);
  border: 1px solid rgba(168, 85, 247, 0.45);
  color: #e9d5ff;
}

.action-btn.secondary:hover {
  background: rgba(168, 85, 247, 0.26);
  border-color: #c084fc;
  color: #fff;
  transform: translateY(-2px);
}

.action-btn.ghost {
  flex: 0 1 auto;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--border-subtle);
  color: var(--text-secondary);
}

.action-btn.ghost:hover {
  background: rgba(255, 255, 255, 0.09);
  border-color: rgba(244, 239, 230, 0.28);
  color: var(--text-primary);
  transform: translateY(-2px);
}

.inline-toast {
  padding: 9px 18px;
  border-radius: 999px;
  background: rgba(20, 16, 34, 0.92);
  border: 1px solid rgba(212, 175, 55, 0.45);
  color: var(--gold-bright);
  font-size: 0.82rem;
  box-shadow: 0 10px 28px rgba(0, 0, 0, 0.5);
}

.stats-hint {
  text-align: center;
  font-size: 0.8rem;
  color: var(--text-muted);
  line-height: 1.7;
}

.stats-hint .num {
  color: var(--gold-bright);
  font-family: var(--font-mono);
  font-weight: 700;
  margin: 0 2px;
}

/* =========================================
   离屏高定分享海报（固定 540px 宽，黑金塔罗典藏风）
   ========================================= */
.poster-offscreen-host {
  position: fixed;
  left: -9999px;
  top: 0;
  pointer-events: none;
  z-index: -1;
}

.poster-canvas {
  position: relative;
  width: 540px;
  padding: 24px;
  background:
    radial-gradient(ellipse 85% 42% at 50% 0%, rgba(124, 58, 237, 0.28) 0%, transparent 65%),
    radial-gradient(ellipse 70% 35% at 50% 100%, rgba(212, 175, 55, 0.16) 0%, transparent 65%),
    linear-gradient(170deg, #0e0a1a 0%, #161026 48%, #09070f 100%);
  color: #f4efe6;
  font-family: var(--font-sans);
  overflow: hidden;
}

.poster-bg-sigil {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 480px;
  height: 480px;
  transform: translate(-50%, -50%);
  pointer-events: none;
}

.poster-frame {
  position: relative;
  z-index: 2;
  padding: 24px 26px 22px;
  border: 1.5px solid rgba(212, 175, 55, 0.52);
  border-radius: 10px;
  background: rgba(10, 8, 18, 0.55);
  box-shadow: inset 0 0 0 4px rgba(10, 8, 18, 0.7), inset 0 0 0 5px rgba(212, 175, 55, 0.18);
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.p-corner {
  position: absolute;
  width: 14px;
  height: 14px;
  border-color: #f3dc92;
  border-style: solid;
}
.p-corner.tl { top: 8px; left: 8px; border-width: 2px 0 0 2px; }
.p-corner.tr { top: 8px; right: 8px; border-width: 2px 2px 0 0; }
.p-corner.bl { bottom: 8px; left: 8px; border-width: 0 0 2px 2px; }
.p-corner.br { bottom: 8px; right: 8px; border-width: 0 2px 2px 0; }

.poster-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 1.6px;
  color: rgba(243, 220, 146, 0.72);
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(212, 175, 55, 0.18);
}

.poster-brand {
  text-align: center;
  padding: 4px 0 2px;
}

.poster-star-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-bottom: 8px;
}

.p-line {
  width: 44px;
  height: 1px;
  background: rgba(212, 175, 55, 0.45);
}

.p-star {
  font-size: 11px;
  color: #f3dc92;
}

.poster-title {
  font-family: var(--font-serif);
  font-size: 32px;
  font-weight: 900;
  letter-spacing: 8px;
  padding-left: 8px;
  color: #f0d37a;
  text-shadow: 0 2px 14px rgba(212, 175, 55, 0.32);
  line-height: 1.2;
}

.poster-subtitle {
  margin-top: 8px;
  font-family: var(--font-display-en);
  font-style: italic;
  font-size: 13px;
  color: #c2b8d4;
  letter-spacing: 0.4px;
}

.poster-wish-box {
  padding: 16px 20px;
  border-radius: 8px;
  background: rgba(109, 40, 217, 0.12);
  border: 1px solid rgba(212, 175, 55, 0.3);
  text-align: center;
}

.poster-label {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 2.2px;
  color: #d4af37;
  margin-bottom: 8px;
}

.poster-wish-text {
  font-family: var(--font-serif);
  font-size: 20px;
  font-weight: 800;
  font-style: italic;
  color: #fdf6e3;
  line-height: 1.5;
}

.poster-divider {
  display: flex;
  align-items: center;
  gap: 10px;
}

.pd-line {
  flex: 1;
  height: 1px;
  background: rgba(212, 175, 55, 0.28);
}

.pd-text {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 1.6px;
  color: rgba(243, 220, 146, 0.78);
  white-space: nowrap;
}

.poster-verdict-box {
  position: relative;
  padding: 20px 22px 26px;
  border-radius: 8px;
  background: rgba(7, 5, 13, 0.78);
  border: 1px solid rgba(225, 29, 72, 0.34);
  min-height: 170px;
}

.poster-verdict-head {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 3px 10px;
  border-radius: 999px;
  background: rgba(225, 29, 72, 0.16);
  border: 1px solid rgba(225, 29, 72, 0.4);
  font-size: 11px;
  font-weight: 600;
  color: #fda4af;
  letter-spacing: 1px;
  margin-bottom: 14px;
}

.pv-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #ff3366;
}

.poster-scenario {
  position: relative;
  z-index: 2;
  font-size: 16px;
  line-height: 1.9;
  color: #f4efe6;
  white-space: pre-wrap;
  text-align: justify;
}

.poster-seal {
  position: absolute;
  right: 12px;
  bottom: 8px;
  transform: rotate(-16deg);
  opacity: 0.92;
}

.poster-footer {
  padding-top: 12px;
  border-top: 1px solid rgba(212, 175, 55, 0.18);
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.poster-warning {
  font-size: 10.5px;
  color: #948ca6;
  line-height: 1.5;
}

.poster-brand-bar {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-family: var(--font-mono);
  font-size: 11.5px;
  color: #f3dc92;
  letter-spacing: 0.8px;
}

.pb-dot {
  opacity: 0.4;
}

.pb-author,
.pb-engine {
  color: #c2b8d4;
}

.poster-latin {
  font-family: var(--font-mono);
  font-size: 9.5px;
  letter-spacing: 4.5px;
  color: rgba(212, 175, 55, 0.45);
}

@media (max-width: 640px) {
  .card-topbar {
    padding: 10px 14px;
    font-size: 0.65rem;
  }

  .card-inner {
    padding: 18px 16px 16px;
  }

  .realization-block {
    padding: 16px 16px 24px;
  }

  .scenario-text {
    font-size: 0.98rem;
  }

  .action-bar {
    flex-direction: column;
  }

  .action-btn {
    width: 100%;
  }
}
</style>
