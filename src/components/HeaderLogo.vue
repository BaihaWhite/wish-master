<script setup>
// HeaderLogo组件 - 完美许愿器品牌标志（黑曜石祭坛版）
</script>

<template>
  <header class="header-logo">
    <div class="emblem-row" aria-hidden="true">
      <span class="emblem-line"></span>
      <svg class="emblem-star" viewBox="0 0 24 24" width="16" height="16" fill="none">
        <path d="M12 1L14.6 9.4L23 12L14.6 14.6L12 23L9.4 14.6L1 12L9.4 9.4L12 1Z" fill="currentColor" />
      </svg>
      <span class="emblem-code">CAUSALITY ENGINE · V3</span>
      <svg class="emblem-star" viewBox="0 0 24 24" width="16" height="16" fill="none">
        <path d="M12 1L14.6 9.4L23 12L14.6 14.6L12 23L9.4 14.6L1 12L9.4 9.4L12 1Z" fill="currentColor" />
      </svg>
      <span class="emblem-line"></span>
    </div>

    <h1 class="logo-text" data-text="完美许愿器">完美许愿器</h1>

    <div class="subtitle-wrap">
      <span class="quote-ornament" aria-hidden="true">✦</span>
      <p class="logo-subtitle">" So tell me, what is it you truly desire? "</p>
      <span class="quote-ornament" aria-hidden="true">✦</span>
    </div>
  </header>
</template>

<style scoped>
.header-logo {
  text-align: center;
  padding: 14px 0 10px;
  margin-bottom: 4px;
  position: relative;
  flex-shrink: 0;
}

.emblem-row {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 8px;
  color: var(--gold-primary);
  opacity: 0.78;
}

.emblem-line {
  width: 36px;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--gold-primary), transparent);
}

.emblem-star {
  width: 11px;
  height: 11px;
  color: var(--gold-bright);
  filter: drop-shadow(0 0 6px rgba(212, 175, 55, 0.7));
}

.emblem-code {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  letter-spacing: 3px;
  color: var(--gold-bright);
  opacity: 0.85;
}

.logo-text {
  font-family: var(--font-serif);
  font-size: clamp(2.15rem, 4.6vw, 2.95rem);
  font-weight: 900;
  margin: 0;
  letter-spacing: 0.22em;
  padding-left: 0.22em;
  line-height: 1.12;
  background: linear-gradient(
    115deg,
    #b68d2e 0%,
    #f7e7b4 26%,
    #d4af37 50%,
    #f5d0fe 72%,
    #d4af37 100%
  );
  background-size: 220% auto;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  filter: drop-shadow(0 6px 24px rgba(168, 85, 247, 0.28)) drop-shadow(0 2px 6px rgba(0, 0, 0, 0.85));
  animation: goldShimmer 8s linear infinite;
}

@keyframes goldShimmer {
  0% { background-position: 0% center; }
  100% { background-position: 220% center; }
}

.subtitle-wrap {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  margin-top: 8px;
  max-width: 100%;
}

.quote-ornament {
  font-size: 0.7rem;
  color: var(--gold-primary);
  opacity: 0.6;
}

.logo-subtitle {
  font-family: var(--font-display-en);
  font-style: italic;
  font-size: clamp(0.92rem, 2.5vw, 1.12rem);
  color: var(--text-secondary);
  letter-spacing: 0.04em;
  font-weight: 400;
  text-shadow: 0 2px 12px rgba(0, 0, 0, 0.6);
}

@media (max-width: 640px) {
  .header-logo {
    padding: 18px 0 14px;
  }

  .emblem-line {
    width: 20px;
  }

  .quote-ornament {
    display: none;
  }
}
</style>
