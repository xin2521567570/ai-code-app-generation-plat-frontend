<template>
  <a-layout-header class="header">
    <div class="logo-section">
      <img src="@/assets/logo.png" alt="logo" class="logo" />
      <span class="title">AI 代码生成平台</span>
    </div>
    <a-menu
      v-model:selectedKeys="selectedKeys"
      mode="horizontal"
      :items="menuItems"
      class="menu"
      @click="handleMenuClick"
    />
    <div class="user-section">
      <a-button type="primary">登录</a-button>
    </div>
  </a-layout-header>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

const selectedKeys = ref<string[]>([(route.name as string) || 'home'])

const menuItems = [
  { key: 'home', label: '首页', title: '首页' },
  { key: 'about', label: '关于', title: '关于我们' },
]

const handleMenuClick = ({ key }: { key: string }) => {
  router.push({ name: key })
}

watch(
  () => route.name,
  (newName) => {
    if (newName) {
      selectedKeys.value = [newName as string]
    }
  },
)
</script>

<style scoped>
.header {
  display: flex;
  align-items: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 0 40px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.15);
  height: 64px;
  width: 100%;
  position: relative;
  z-index: 100;
}

.logo-section {
  display: flex;
  align-items: center;
  margin-right: 40px;
}

.logo {
  height: 40px;
  margin-right: 12px;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.1));
}

.title {
  font-size: 20px;
  font-weight: 700;
  white-space: nowrap;
  color: #ffffff;
  letter-spacing: 0.5px;
}

.menu {
  flex: 1;
  border: none;
  background: transparent;
}

.menu :deep(.ant-menu-item) {
  color: rgba(255, 255, 255, 0.85);
  font-weight: 500;
}

.menu :deep(.ant-menu-item:hover) {
  color: #ffffff;
  background: rgba(255, 255, 255, 0.1);
}

.menu :deep(.ant-menu-item-selected) {
  color: #ffffff;
  background: rgba(255, 255, 255, 0.2);
}

.user-section {
  margin-left: 20px;
}

.user-section :deep(.ant-btn-primary) {
  background: #ffffff;
  color: #667eea;
  border: none;
  font-weight: 600;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.user-section :deep(.ant-btn-primary:hover) {
  background: #f0f0f0;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
}
</style>
