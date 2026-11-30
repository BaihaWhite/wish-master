<script setup>
import { ref, reactive, inject, watch } from 'vue';
import { useRouter } from 'vue-router';
import { useWishEnergy } from '../composables/useWishEnergy';
import HeaderLogo from '../components/HeaderLogo.vue';
import WishInput from '../components/WishInput.vue';
import StepFlow from '../components/StepFlow.vue';
import WishResultCard from '../components/WishResultCard.vue';
import WishQuotaErrorCard from '../components/WishQuotaErrorCard.vue';
import AppFooter from '../components/AppFooter.vue';

const router = useRouter();
const setStageMood = inject('setStageMood', () => {});

// 0: 输入愿望, 1: 扫描灵魂, 2: 检索因果漏洞, 3: 坍缩现实, 4: 展示审判结果, 5: 额度不足
const currentStep = ref(0);
const wishText = ref('');
const isLoading = ref(false);
const error = ref(null);
const quotaErrorPrompt = ref('');

const { refundEnergy, decreaseStability, recoverStability } = useWishEnergy();

const wishResult = reactive({
  confirmed_wish: '',
  realization_scenario: ''
});

watch(
  currentStep,
  (step) => {
    if (step >= 1 && step <= 3) {
      setStageMood('processing');
    } else if (step === 4) {
      setStageMood('result');
    } else if (step === 5) {
      setStageMood('danger');
    } else {
      setStageMood('idle');
    }
  },
  { immediate: true }
);

const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

/**
 * 并行请求 + 三阶段戏剧化仪式演出
 * 既保留压迫感，又消除白等，且完整点亮全部 3 个阶段
 */
async function handleWishSubmit(wish) {
  wishText.value = wish;
  currentStep.value = 1;
  isLoading.value = true;
  error.value = null;

  // 提交瞬间立即发出 API 请求，与阶段 1 仪式演出并行
  const fetchPromise = fetch('/api/validateWish', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ wish })
  }).then(async (response) => {
    if (response.status === 402) {
      const data = await response.json();
      return { kind: 'quota', prompt: data.prompt };
    }
    if (!response.ok) {
      throw new Error(`因果连接中断: ${response.status}`);
    }
    const data = await response.json();
    return { kind: 'ok', data };
  });

  try {
    // 阶段 1：扫描灵魂签署痕迹
    await wait(1350);
    currentStep.value = 2;

    // 阶段 2：检索因果律漏洞（至少停留 1.15 秒，并等待 API 返回）
    const [outcome] = await Promise.all([fetchPromise, wait(1150)]);

    if (outcome.kind === 'quota') {
      quotaErrorPrompt.value = outcome.prompt;
      refundEnergy();
      currentStep.value = 5;
      return;
    }

    const { data } = outcome;
    if (data.result && data.result.category === 'block') {
      refundEnergy();
      decreaseStability();
      router.push('/error');
      return;
    }

    recoverStability();
    wishResult.confirmed_wish = data.result.confirmed_wish;
    wishResult.realization_scenario = data.result.scenario;

    // 阶段 3：真正点亮第 3 步 —— 坍缩不可逆的现实
    currentStep.value = 3;
    await wait(900);

    // 揭示最终契约审判
    currentStep.value = 4;
  } catch (err) {
    console.error(err);
    error.value = '系统在窥探命运时遭遇了不可抗力……魔力已退还，请重试。';
    refundEnergy();
    currentStep.value = 0;
  } finally {
    isLoading.value = false;
  }
}

function handleRestart() {
  currentStep.value = 0;
  wishText.value = '';
  error.value = null;
  wishResult.confirmed_wish = '';
  wishResult.realization_scenario = '';
  quotaErrorPrompt.value = '';
}
</script>

<template>
  <div class="home-container" :class="{ 'desktop-single-screen': currentStep === 0 }">
    <HeaderLogo />

    <Transition name="fade">
      <div v-if="error" class="error-banner" role="alert">
        <span class="error-badge">⚠</span>
        <span>{{ error }}</span>
        <button type="button" class="error-dismiss" @click="error = null" aria-label="关闭提示">✕</button>
      </div>
    </Transition>

    <main class="stage-main">
      <Transition name="stage-fade" mode="out-in">
        <div v-if="currentStep === 0" class="stage-section" key="input">
          <WishInput @submit="handleWishSubmit" />
        </div>

        <div v-else-if="currentStep >= 1 && currentStep <= 3" class="stage-section" key="processing">
          <StepFlow :current-step="currentStep" :wish-text="wishText" />
        </div>

        <div v-else-if="currentStep === 4" class="stage-section" key="result">
          <WishResultCard :sign-data="wishResult" @restart="handleRestart" />
        </div>

        <div v-else-if="currentStep === 5" class="stage-section" key="quota-error">
          <WishQuotaErrorCard
            :original-wish="wishText"
            :copy-text="quotaErrorPrompt"
            @restart="handleRestart"
          />
        </div>
      </Transition>
    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.home-container {
  max-width: 820px;
  width: 100%;
  margin: 0 auto;
  padding: 12px 20px 8px;
  min-height: 100vh;
  min-height: 100dvh;
  display: flex;
  flex-direction: column;
}

@media (min-width: 769px) and (min-height: 620px) {
  .home-container.desktop-single-screen {
    height: 100vh;
    height: 100dvh;
    overflow: hidden;
  }
}

.error-banner {
  max-width: 580px;
  width: 100%;
  margin: 0 auto 18px;
  padding: 12px 16px;
  background: rgba(225, 29, 72, 0.14);
  border: 1px solid rgba(225, 29, 72, 0.5);
  border-radius: var(--radius-md);
  color: #fecdd3;
  font-size: 0.88rem;
  display: flex;
  align-items: center;
  gap: 10px;
  backdrop-filter: blur(8px);
}

.error-badge {
  color: var(--crimson-bright);
  font-size: 1rem;
}

.error-dismiss {
  margin-left: auto;
  background: transparent;
  border: none;
  color: #fda4af;
  font-size: 0.85rem;
  padding: 2px 6px;
}

.error-dismiss:hover {
  color: #fff;
}

.stage-main {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 4px 0 8px;
}

.stage-section {
  width: 100%;
}

@media (max-width: 640px) {
  .home-container {
    padding: 12px 14px 8px;
  }
}
</style>
