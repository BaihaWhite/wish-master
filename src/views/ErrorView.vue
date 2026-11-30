<script setup>
import { useRouter } from 'vue-router';

const router = useRouter();

function goHome() {
  router.push('/');
}
</script>

<template>
  <div class="error-container">
    <section class="taboo-card">
      <div class="taboo-tag">TABOO DETECTED // 禁忌触发</div>

      <div class="taboo-emblem" aria-hidden="true">
        <svg viewBox="0 0 80 80" width="76" height="76" fill="none">
          <circle cx="40" cy="40" r="36" stroke="#e11d48" stroke-width="1.5" stroke-dasharray="5 4" opacity="0.7" />
          <circle cx="40" cy="40" r="28" stroke="#e11d48" stroke-width="2" />
          <line x1="40" y1="24" x2="40" y2="44" stroke="#fb7185" stroke-width="3" stroke-linecap="round" />
          <circle cx="40" cy="53" r="2.2" fill="#fb7185" />
        </svg>
      </div>

      <h1 class="taboo-title">契约遭因果律驳回</h1>

      <p class="taboo-message">
        你的愿望触碰了不可逾越的绝对禁忌，<br>
        祭坛已拒绝签署此份契约，灵魂稳定度已下降。
      </p>

      <p class="taboo-hint">
        请确保愿望内容符合社区安全规范，不要包含暴力、违法、极端或违规内容。<br>
        （已返还本次消耗的魔力结晶）
      </p>

      <button type="button" class="return-button" @click="goHome">
        返回许愿祭坛
      </button>
    </section>
  </div>
</template>

<style scoped>
.error-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 24px 18px;
}

.taboo-card {
  width: 100%;
  max-width: 500px;
  padding: 36px 30px;
  text-align: center;
  background: linear-gradient(165deg, rgba(30, 12, 20, 0.92) 0%, rgba(12, 7, 13, 0.96) 100%);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(225, 29, 72, 0.55);
  border-radius: var(--radius-lg);
  box-shadow:
    0 28px 70px rgba(0, 0, 0, 0.8),
    0 0 48px rgba(225, 29, 72, 0.22);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}

.taboo-tag {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 2.2px;
  color: #fda4af;
  padding: 4px 12px;
  border-radius: 999px;
  background: rgba(225, 29, 72, 0.16);
  border: 1px solid rgba(225, 29, 72, 0.42);
}

.taboo-emblem {
  margin: 4px 0;
  filter: drop-shadow(0 0 18px rgba(225, 29, 72, 0.45));
}

.taboo-title {
  font-family: var(--font-serif);
  font-size: 1.55rem;
  font-weight: 800;
  letter-spacing: 2px;
  color: #fff1f2;
}

.taboo-message {
  font-size: 0.96rem;
  color: #fecdd3;
  line-height: 1.75;
}

.taboo-hint {
  font-size: 0.82rem;
  color: var(--text-muted);
  line-height: 1.65;
  padding: 12px 14px;
  border-radius: var(--radius-md);
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border-subtle);
}

.return-button {
  margin-top: 6px;
  width: 100%;
  max-width: 240px;
  padding: 13px 24px;
  border-radius: var(--radius-md);
  border: 1px solid rgba(243, 220, 146, 0.5);
  background: linear-gradient(125deg, #9f1239 0%, #581c87 100%);
  color: #fff9eb;
  font-size: 0.95rem;
  font-weight: 700;
  letter-spacing: 2px;
  box-shadow: 0 12px 28px rgba(159, 18, 57, 0.35);
  transition: all 0.3s var(--ease-dramatic);
}

.return-button:hover {
  transform: translateY(-2px);
  border-color: var(--gold-bright);
  box-shadow: 0 16px 36px rgba(159, 18, 57, 0.5);
}

@media (max-width: 640px) {
  .taboo-card {
    padding: 28px 20px;
  }

  .taboo-title {
    font-size: 1.35rem;
  }
}
</style>
