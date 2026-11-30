<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const props = defineProps({
  // 'idle' | 'processing' | 'result' | 'danger'
  mood: {
    type: String,
    default: 'idle'
  }
});

const canvasRef = ref(null);
const pointer = ref({ x: 0.5, y: 0.35, active: false });

let rafId = null;
let particles = [];
let width = 0;
let height = 0;

function createParticles(count) {
  const list = [];
  for (let i = 0; i < count; i++) {
    const isGold = Math.random() > 0.45;
    list.push({
      x: Math.random() * width,
      y: Math.random() * height,
      r: Math.random() * 1.8 + 0.6,
      vx: (Math.random() - 0.5) * 0.28,
      vy: -(Math.random() * 0.38 + 0.12),
      alpha: Math.random() * 0.55 + 0.15,
      twinkleSpeed: Math.random() * 0.02 + 0.008,
      phase: Math.random() * Math.PI * 2,
      color: isGold ? '212, 175, 55' : '168, 85, 247'
    });
  }
  return list;
}

function handleResize() {
  const canvas = canvasRef.value;
  if (!canvas) return;
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  width = window.innerWidth;
  height = window.innerHeight;
  canvas.width = width * dpr;
  canvas.height = height * dpr;
  const ctx = canvas.getContext('2d');
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

  const targetCount = width < 640 ? 34 : 62;
  if (particles.length !== targetCount) {
    particles = createParticles(targetCount);
  }
}

function handlePointerMove(e) {
  pointer.value = {
    x: e.clientX / Math.max(window.innerWidth, 1),
    y: e.clientY / Math.max(window.innerHeight, 1),
    active: true
  };
}

function renderLoop() {
  const canvas = canvasRef.value;
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, width, height);

  const cx = width * 0.5;
  const cy = height * 0.42;
  const px = pointer.value.x * width;
  const py = pointer.value.y * height;
  const isProcessing = props.mood === 'processing';
  const isDanger = props.mood === 'danger';

  for (const p of particles) {
    p.phase += p.twinkleSpeed;

    if (isProcessing) {
      // 仪式演算期间：余烬粒子向祭坛中心轻微涡旋聚拢
      const dx = cx - p.x;
      const dy = cy - p.y;
      const dist = Math.hypot(dx, dy) + 1;
      const pull = 0.015;
      p.x += (dx / dist) * 1.15 - (dy / dist) * 0.85 + p.vx;
      p.y += (dy / dist) * 1.15 + (dx / dist) * 0.85 + p.vy;
      if (dist < 26) {
        const angle = Math.random() * Math.PI * 2;
        const radius = Math.max(width, height) * (0.45 + Math.random() * 0.2);
        p.x = cx + Math.cos(angle) * radius;
        p.y = cy + Math.sin(angle) * radius;
      }
      void pull;
    } else {
      // 常态：缓慢升腾的魔法余烬 + 鼠标微妙引力
      p.x += p.vx;
      p.y += p.vy * (isDanger ? 1.8 : 1);

      if (pointer.value.active) {
        const dx = px - p.x;
        const dy = py - p.y;
        const dist = Math.hypot(dx, dy);
        if (dist > 10 && dist < 190) {
          p.x += (dx / dist) * 0.25;
          p.y += (dy / dist) * 0.25;
        }
      }

      if (p.y < -10) {
        p.y = height + 10;
        p.x = Math.random() * width;
      }
      if (p.x < -10) p.x = width + 10;
      if (p.x > width + 10) p.x = -10;
    }

    const alpha = Math.max(0.05, Math.min(0.85, p.alpha + Math.sin(p.phase) * 0.22));
    const rgb = isDanger ? '225, 29, 72' : p.color;

    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fillStyle = `rgba(${rgb}, ${alpha})`;
    ctx.shadowBlur = p.r * 5;
    ctx.shadowColor = `rgba(${rgb}, ${alpha * 0.9})`;
    ctx.fill();
  }

  ctx.shadowBlur = 0;
  rafId = requestAnimationFrame(renderLoop);
}

onMounted(() => {
  handleResize();
  window.addEventListener('resize', handleResize);
  window.addEventListener('pointermove', handlePointerMove, { passive: true });

  const reduceMotion = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches;
  if (!reduceMotion) {
    rafId = requestAnimationFrame(renderLoop);
  }
});

onUnmounted(() => {
  if (rafId) cancelAnimationFrame(rafId);
  window.removeEventListener('resize', handleResize);
  window.removeEventListener('pointermove', handlePointerMove);
});
</script>

<template>
  <div
    class="altar-backdrop"
    :class="`mood-${mood}`"
    :style="{
      '--mx': `${(pointer.x * 100).toFixed(2)}%`,
      '--my': `${(pointer.y * 100).toFixed(2)}%`
    }"
    aria-hidden="true"
  >
    <!-- 深渊基底层 -->
    <div class="abyss-gradient"></div>

    <!-- 鼠标跟随聚光灯 -->
    <div class="cursor-spotlight"></div>

    <!-- 巨型旋转契约法阵 -->
    <div class="arcane-sigil-layer">
      <svg class="sigil-svg outer" viewBox="0 0 800 800" fill="none">
        <defs>
          <path id="sigilRingText" d="M 400,400 m -345,0 a 345,345 0 1,1 690,0 a 345,345 0 1,1 -690,0" />
        </defs>
        <circle cx="400" cy="400" r="372" stroke="currentColor" stroke-width="0.8" stroke-dasharray="4 8" opacity="0.35" />
        <circle cx="400" cy="400" r="360" stroke="currentColor" stroke-width="1" opacity="0.22" />
        <circle cx="400" cy="400" r="326" stroke="currentColor" stroke-width="0.7" opacity="0.2" />
        <text fill="currentColor" font-size="11" letter-spacing="8" opacity="0.28" font-family="monospace">
          <textPath href="#sigilRingText">
            CAVEAT EMPTOR · OMNE DESIDERIUM PRETIUM HABET · CAUSALITY ENGINE · PACTUM SERVANDUM EST ·
          </textPath>
        </text>
        <!-- 八芒星几何骨架 -->
        <polygon points="400,76 629,171 724,400 629,629 400,724 171,629 76,400 171,171" stroke="currentColor" stroke-width="0.6" opacity="0.16" />
        <rect x="171" y="171" width="458" height="458" stroke="currentColor" stroke-width="0.6" opacity="0.14" />
        <rect x="171" y="171" width="458" height="458" transform="rotate(45 400 400)" stroke="currentColor" stroke-width="0.6" opacity="0.14" />
      </svg>

      <svg class="sigil-svg inner" viewBox="0 0 800 800" fill="none">
        <circle cx="400" cy="400" r="225" stroke="currentColor" stroke-width="0.9" stroke-dasharray="2 10" opacity="0.32" />
        <circle cx="400" cy="400" r="196" stroke="currentColor" stroke-width="0.6" opacity="0.18" />
        <polygon points="400,196 576,502 224,502" stroke="currentColor" stroke-width="0.7" opacity="0.2" />
        <polygon points="400,604 576,298 224,298" stroke="currentColor" stroke-width="0.7" opacity="0.2" />
      </svg>
    </div>

    <!-- 粒子余烬画布 -->
    <canvas ref="canvasRef" class="ember-canvas"></canvas>

    <!-- 细微暗角与扫描纹理 -->
    <div class="vignette-overlay"></div>
  </div>
</template>

<style scoped>
.altar-backdrop {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  overflow: hidden;
  background-color: var(--bg-abyss);
}

.abyss-gradient {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 70% 55% at 50% 15%, rgba(109, 40, 217, 0.22) 0%, transparent 65%),
    radial-gradient(ellipse 55% 45% at 50% 85%, rgba(212, 175, 55, 0.08) 0%, transparent 60%),
    radial-gradient(circle at 50% 45%, #120e1e 0%, #07060b 78%);
  transition: background 0.8s ease;
}

.mood-processing .abyss-gradient {
  background:
    radial-gradient(ellipse 75% 60% at 50% 42%, rgba(168, 85, 247, 0.28) 0%, transparent 62%),
    radial-gradient(ellipse 50% 40% at 50% 42%, rgba(225, 29, 72, 0.16) 0%, transparent 55%),
    radial-gradient(circle at 50% 45%, #160e24 0%, #06050a 78%);
}

.mood-danger .abyss-gradient {
  background:
    radial-gradient(ellipse 75% 55% at 50% 38%, rgba(225, 29, 72, 0.24) 0%, transparent 62%),
    radial-gradient(circle at 50% 45%, #1a0b12 0%, #070508 78%);
}

.cursor-spotlight {
  position: absolute;
  inset: 0;
  background: radial-gradient(
    420px circle at var(--mx, 50%) var(--my, 35%),
    rgba(212, 175, 55, 0.075),
    rgba(168, 85, 247, 0.04) 40%,
    transparent 72%
  );
  transition: opacity 0.4s ease;
}

.arcane-sigil-layer {
  position: absolute;
  top: 46%;
  left: 50%;
  width: min(920px, 130vw);
  height: min(920px, 130vw);
  transform: translate(-50%, -50%);
  color: var(--gold-primary);
  opacity: 0.55;
  transition: color 0.8s ease, opacity 0.8s ease, transform 0.8s var(--ease-dramatic);
}

.mood-processing .arcane-sigil-layer {
  color: var(--arcane-purple);
  opacity: 0.85;
  transform: translate(-50%, -50%) scale(1.06);
}

.mood-danger .arcane-sigil-layer {
  color: var(--crimson-primary);
  opacity: 0.72;
}

.sigil-svg {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.sigil-svg.outer {
  animation: spinSlow 95s linear infinite;
}

.sigil-svg.inner {
  animation: spinReverse 62s linear infinite;
}

.mood-processing .sigil-svg.outer {
  animation-duration: 18s;
}

.mood-processing .sigil-svg.inner {
  animation-duration: 11s;
}

@keyframes spinSlow {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes spinReverse {
  from { transform: rotate(360deg); }
  to { transform: rotate(0deg); }
}

.ember-canvas {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.vignette-overlay {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 45%, transparent 48%, rgba(3, 2, 6, 0.78) 100%);
}
</style>
