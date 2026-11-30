<script setup>
import { provide, ref, computed } from 'vue';
import { useRoute } from 'vue-router';
import AltarBackdrop from './components/AltarBackdrop.vue';

const route = useRoute();
const stageMood = ref('idle');

provide('setStageMood', (mood) => {
  stageMood.value = mood;
});

const effectiveMood = computed(() => {
  if (route.name === 'error') return 'danger';
  return stageMood.value;
});
</script>

<template>
  <div class="app">
    <AltarBackdrop :mood="effectiveMood" />
    <div class="content-wrapper">
      <router-view v-slot="{ Component }">
        <transition name="stage-fade" mode="out-in">
          <component :is="Component" />
        </transition>
      </router-view>
    </div>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  position: relative;
  display: flex;
  flex-direction: column;
}

.content-wrapper {
  flex: 1;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 1;
}
</style>
