<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const showSupport = ref(false);

const toggleSupport = () => {
  showSupport.value = !showSupport.value;
};

const closeSupport = () => {
  showSupport.value = false;
};

function handleKeydown(e) {
  if (e.key === 'Escape' && showSupport.value) {
    closeSupport();
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown);
});
</script>

<template>
  <footer class="app-footer">
    <div class="footer-rule" aria-hidden="true">
      <span class="rule-line"></span>
      <span class="rule-diamond">◆</span>
      <span class="rule-line"></span>
    </div>

    <button type="button" class="hidden-protocol" @click="toggleSupport" title="建立连接">
      <span class="protocol-pulse"></span>
      <span>建立神经连接 / 支持作者</span>
      <span class="protocol-arrow">↗</span>
    </button>

    <div class="disclaimer">
      所有的愿望都已在暗中标好了代价。本系统基于逻辑推演，不承担任何因果责任。<br>
      智慧来源：DeepSeek-V4-flash
    </div>

    <div class="copyright">
      © 2026 完美许愿器
      <span class="sep">·</span>
      <a href="https://github.com/senzi/wish-master" target="_blank" rel="noopener noreferrer">
        GitHub Source
      </a>
      <span class="sep">·</span>
      <a href="https://weibo.com/u/7402396589" target="_blank" rel="noopener noreferrer">
        @阿尼亚是安妮亞
      </a>
    </div>

    <div class="warning-text">CAVEAT EMPTOR</div>

    <Teleport to="body">
      <Transition name="fade">
        <div
          v-if="showSupport"
          class="support-modal-mask"
          role="dialog"
          aria-modal="true"
          aria-label="建立神经连接"
          @click.self="closeSupport"
        >
          <div class="support-modal">
            <div class="modal-header">
              <div class="modal-header-top">
                <span class="modal-tag">SIGNAL // UPLINK</span>
                <button type="button" class="modal-close" @click="closeSupport" aria-label="关闭窗口">
                  ✕
                </button>
              </div>
              <h3>/// 建立神经连接 ///</h3>
              <p class="modal-intro">
                无需契约，也没有灵魂交易。<br>
                只是为了在庞大的数据洪流中，找到同频的信号 w<br>
                如果你觉得“完美许愿器”有趣，欢迎通过以下方式接入终端：
              </p>
            </div>

            <div class="support-options">
              <a
                href="https://vipclub.weibo.com/vmember/gfopend?F=profile&vuid=7402396589"
                target="_blank"
                rel="noopener noreferrer"
                class="option-card highlight"
              >
                <div class="card-icon">🌀</div>
                <div class="card-content">
                  <div class="card-title">潜入内部圈子 <span class="link-arrow">↗</span></div>
                  <div class="card-desc">加入微博专属社群，与更多有趣的灵魂闲聊，或许能发现系统的后门 w</div>
                  <div class="card-meta">ACCESS: YEARLY PASS</div>
                </div>
              </a>

              <div class="option-card donation-complex">
                <a
                  href="https://weibo.com/7402396589/QlQNWszJ0"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="donation-link-part"
                >
                  <div class="card-icon">☕</div>
                  <div class="card-content">
                    <div class="card-title">
                      投喂单次补给
                      <span class="link-arrow">↗</span>
                    </div>
                    <div class="card-desc">点击前往微博打赏，或向下查看二维码 w</div>
                    <div class="card-meta">DONATION: OPEN</div>
                  </div>
                </a>

                <div class="donation-divider"></div>

                <div class="donation-qr-part">
                  <div class="qr-frame">
                    <img src="/sponsor.png" alt="微信打赏二维码" class="mini-qr">
                  </div>
                  <span class="qr-hint">WeChat Scan / 微信扫码</span>
                </div>
              </div>

              <a
                href="https://weibo.com/u/7402396589"
                target="_blank"
                rel="noopener noreferrer"
                class="option-card"
              >
                <div class="card-icon">👁️</div>
                <div class="card-content">
                  <div class="card-title">成为观测者 <span class="link-arrow">↗</span></div>
                  <div class="card-desc">关注本身就是一种量子纠缠。你的注视能让这个不稳定的系统更加“存在”。</div>
                  <div class="card-meta">STATUS: FOLLOW</div>
                </div>
              </a>
            </div>

            <div class="modal-footer">
              按 ESC 或点击任意空白处断开连接...
            </div>
          </div>
        </div>
      </Transition>
    </Teleport>
  </footer>
</template>

<style scoped>
.app-footer {
  margin-top: auto;
  padding: 12px 0 10px;
  color: var(--text-muted);
  font-size: 11.5px;
  text-align: center;
  width: 100%;
  position: relative;
  flex-shrink: 0;
}

.footer-rule {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  margin-bottom: 10px;
}

.rule-line {
  flex: 1;
  max-width: 180px;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(212, 175, 55, 0.25), transparent);
}

.rule-diamond {
  font-size: 8px;
  color: var(--gold-primary);
  opacity: 0.45;
}

.hidden-protocol {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin: 0 auto 8px;
  padding: 4px 12px;
  font-size: 11px;
  font-family: var(--font-mono);
  letter-spacing: 1.2px;
  color: var(--gold-bright);
  background: rgba(212, 175, 55, 0.06);
  border: 1px solid rgba(212, 175, 55, 0.25);
  border-radius: 999px;
  transition: all 0.3s var(--ease-dramatic);
}

.hidden-protocol:hover {
  background: rgba(168, 85, 247, 0.14);
  border-color: var(--arcane-purple);
  color: #fff;
  box-shadow: 0 0 18px rgba(168, 85, 247, 0.28);
  transform: translateY(-1px);
}

.protocol-pulse {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--arcane-purple);
  box-shadow: 0 0 8px var(--arcane-purple);
  animation: pulseDot 2.2s infinite ease-in-out;
}

@keyframes pulseDot {
  0%, 100% { opacity: 0.4; transform: scale(0.85); }
  50% { opacity: 1; transform: scale(1.2); }
}

.protocol-arrow {
  opacity: 0.7;
  font-size: 10px;
}

.disclaimer {
  margin-bottom: 0.45rem;
  line-height: 1.55;
  font-style: italic;
  color: var(--text-muted);
}

.copyright {
  line-height: 1.45;
  letter-spacing: 0.5px;
  color: var(--text-muted);
}

.copyright .sep {
  margin: 0 6px;
  opacity: 0.4;
}

.copyright a {
  color: var(--text-secondary);
  text-decoration: none;
  border-bottom: 1px solid rgba(212, 175, 55, 0.28);
  transition: color 0.25s ease, border-color 0.25s ease;
}

.copyright a:hover {
  color: var(--gold-bright);
  border-bottom-color: var(--gold-bright);
}

.warning-text {
  margin-top: 0.45rem;
  font-family: var(--font-mono);
  font-size: 9.5px;
  letter-spacing: 5px;
  color: rgba(212, 175, 55, 0.28);
  font-weight: 600;
}

/* 弹窗遮罩 */
.support-modal-mask {
  position: fixed;
  inset: 0;
  background: rgba(4, 3, 8, 0.76);
  backdrop-filter: blur(10px);
  z-index: 9999;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.support-modal {
  background: linear-gradient(165deg, #171226 0%, #0d0a16 100%);
  width: 100%;
  max-width: 420px;
  max-height: 90vh;
  overflow-y: auto;
  border-radius: var(--radius-lg);
  border: 1px solid rgba(212, 175, 55, 0.3);
  box-shadow: 0 24px 70px rgba(0, 0, 0, 0.75), 0 0 40px rgba(168, 85, 247, 0.14);
  animation: modalSlideUp 0.35s var(--ease-dramatic);
  text-align: left;
}

.modal-header {
  padding: 20px 22px 14px;
  border-bottom: 1px solid var(--border-subtle);
  background: radial-gradient(circle at 80% 0%, rgba(168, 85, 247, 0.14), transparent 65%);
}

.modal-header-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}

.modal-tag {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 2px;
  color: var(--gold-primary);
  opacity: 0.85;
}

.modal-close {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  border: 1px solid var(--border-subtle);
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-secondary);
  font-size: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.modal-close:hover {
  background: rgba(225, 29, 72, 0.2);
  border-color: var(--crimson-primary);
  color: #fff;
}

.modal-header h3 {
  margin: 0 0 10px 0;
  font-size: 16px;
  color: var(--text-primary);
  font-weight: 700;
  letter-spacing: 1.5px;
  font-family: var(--font-serif);
}

.modal-intro {
  font-size: 12px;
  color: var(--text-secondary);
  line-height: 1.65;
}

.support-options {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.option-card {
  display: flex;
  align-items: flex-start;
  padding: 13px 14px;
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  text-decoration: none;
  background: rgba(255, 255, 255, 0.03);
  transition: all 0.25s var(--ease-dramatic);
}

.option-card:hover {
  transform: translateY(-2px);
  border-color: rgba(212, 175, 55, 0.45);
  background: rgba(212, 175, 55, 0.06);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.35);
}

.option-card.highlight {
  border-color: rgba(168, 85, 247, 0.3);
  background: linear-gradient(135deg, rgba(168, 85, 247, 0.08), rgba(212, 175, 55, 0.04));
}

.card-icon {
  font-size: 20px;
  margin-right: 12px;
  line-height: 1.2;
}

.card-content {
  flex: 1;
}

.card-title {
  font-size: 14px;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 4px;
  display: flex;
  align-items: center;
  gap: 4px;
}

.link-arrow {
  font-size: 11px;
  color: var(--gold-primary);
  opacity: 0.75;
}

.card-desc {
  font-size: 11.5px;
  color: var(--text-secondary);
  line-height: 1.5;
  margin-bottom: 6px;
}

.card-meta {
  font-size: 10px;
  color: var(--gold-primary);
  font-family: var(--font-mono);
  letter-spacing: 0.8px;
  opacity: 0.85;
}

.option-card.donation-complex {
  display: flex;
  flex-direction: column;
  padding: 0;
  overflow: hidden;
  cursor: default;
}

.donation-link-part {
  display: flex;
  align-items: flex-start;
  padding: 13px 14px;
  text-decoration: none;
  width: 100%;
  transition: background-color 0.2s ease;
}

.donation-link-part:hover {
  background: rgba(255, 255, 255, 0.04);
}

.donation-divider {
  width: 90%;
  height: 1px;
  border-top: 1px dashed rgba(244, 239, 230, 0.12);
  margin: 0 auto;
}

.donation-qr-part {
  padding: 14px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.qr-frame {
  padding: 6px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
}

.mini-qr {
  display: block;
  width: 108px;
  height: 108px;
  object-fit: contain;
  border-radius: 4px;
  transition: transform 0.25s ease;
}

.donation-qr-part:hover .mini-qr {
  transform: scale(1.04);
}

.qr-hint {
  font-size: 10px;
  color: var(--text-muted);
  font-family: var(--font-mono);
  letter-spacing: 1px;
}

.modal-footer {
  padding: 12px;
  text-align: center;
  font-size: 10.5px;
  color: var(--text-muted);
  border-top: 1px solid var(--border-subtle);
  background: rgba(0, 0, 0, 0.2);
}

@keyframes modalSlideUp {
  from {
    opacity: 0;
    transform: translateY(20px) scale(0.96);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}
</style>
