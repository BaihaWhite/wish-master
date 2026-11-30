<script setup>
import { ref } from 'vue';

const props = defineProps({
  originalWish: {
    type: String,
    required: true
  },
  copyText: {
    type: String,
    required: true
  }
});

const emit = defineEmits(['restart']);

const isCopied = ref(false);

async function handleCopy() {
  try {
    await navigator.clipboard.writeText(props.copyText);
    isCopied.value = true;
    setTimeout(() => {
      isCopied.value = false;
    }, 2200);
  } catch (err) {
    console.error('Failed to copy: ', err);
  }
}
</script>

<template>
  <section class="quota-card">
    <div class="quota-header">
      <span class="status-badge">⚠ CAUSALITY OVERLOAD · 因果律超载</span>
      <h3 class="wish-title">「 {{ originalWish }} 」</h3>
    </div>

    <div class="quota-body">
      <p class="main-msg">
        由于实现了太多贪婪的愿望，许愿器（暂时）魔力额度耗尽，需等待管理员补充。
      </p>
      <p class="sub-msg">
        在主祭坛恢复之前，你可以点击下方按钮复制「备用引导指令」，然后粘贴给任意一个你喜欢的 AI 助手（DeepSeek / Kimi / 豆包 / 智谱等），即可继续完成这场逻辑审判。
      </p>
    </div>

    <div class="quota-footer">
      <button
        type="button"
        class="action-button copy-btn"
        :class="{ success: isCopied }"
        @click="handleCopy"
      >
        <span v-if="!isCopied">复制备用引导指令</span>
        <span v-else>✓ 已复制到剪贴板</span>
      </button>

      <button type="button" class="action-button restart-btn" @click="emit('restart')">
        返回许愿祭坛
      </button>
    </div>
  </section>
</template>

<style scoped>
.quota-card {
  width: 100%;
  max-width: 560px;
  margin: 0 auto;
  padding: 28px 26px;
  background: linear-gradient(160deg, rgba(28, 15, 28, 0.92) 0%, rgba(12, 8, 16, 0.96) 100%);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(225, 29, 72, 0.48);
  border-radius: var(--radius-lg);
  box-shadow:
    0 24px 64px rgba(0, 0, 0, 0.72),
    0 0 42px rgba(225, 29, 72, 0.18);
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.quota-header {
  text-align: center;
  padding-bottom: 18px;
  border-bottom: 1px solid var(--border-subtle);
}

.status-badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 999px;
  background: rgba(225, 29, 72, 0.16);
  border: 1px solid rgba(225, 29, 72, 0.45);
  color: #fda4af;
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 1.5px;
  margin-bottom: 12px;
}

.wish-title {
  font-family: var(--font-serif);
  font-size: 1.25rem;
  font-style: italic;
  color: var(--gold-bright);
  line-height: 1.5;
}

.quota-body {
  display: flex;
  flex-direction: column;
  gap: 10px;
  line-height: 1.75;
}

.main-msg {
  font-size: 0.96rem;
  font-weight: 600;
  color: #fecdd3;
}

.sub-msg {
  font-size: 0.88rem;
  color: var(--text-secondary);
}

.quota-footer {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 4px;
}

.action-button {
  padding: 13px 20px;
  border-radius: var(--radius-md);
  font-size: 0.94rem;
  font-weight: 700;
  letter-spacing: 1.2px;
  transition: all 0.28s var(--ease-dramatic);
}

.copy-btn {
  background: linear-gradient(125deg, #9f1239 0%, #be123c 55%, #7c3aed 100%);
  border: 1px solid rgba(243, 220, 146, 0.48);
  color: #fff;
  box-shadow: 0 10px 26px rgba(190, 18, 60, 0.32);
}

.copy-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 32px rgba(190, 18, 60, 0.45);
}

.copy-btn.success {
  background: linear-gradient(125deg, #059669, #10b981);
  border-color: #6ee7b7;
  box-shadow: 0 10px 26px rgba(16, 185, 129, 0.32);
}

.restart-btn {
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid var(--border-subtle);
  color: var(--text-secondary);
}

.restart-btn:hover {
  background: rgba(255, 255, 255, 0.09);
  border-color: rgba(244, 239, 230, 0.25);
  color: var(--text-primary);
}

@media (max-width: 640px) {
  .quota-card {
    padding: 22px 18px;
  }
}
</style>
