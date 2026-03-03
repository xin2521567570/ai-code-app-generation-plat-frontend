<template>
  <a-layout class="layout">
    <GlobalHeader />
    <a-layout-content class="content">
      <router-view />
    </a-layout-content>
    <GlobalFooter />
  </a-layout>
</template>

<script setup lang="ts">
import GlobalHeader from '@/components/GlobalHeader/index.vue'
import GlobalFooter from '@/components/GlobalFooter/index.vue'
</script>

<style scoped>
.layout {
  height: 100vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.content {
  flex: 1;
  width: 100%;
  padding: 24px;
  background: #f0f2f5;
  overflow-y: auto;
}
</style>
