<script setup>
import router from "../router/index.js";

defineProps({
  // 侧边菜单默认选中项，取当前视图的主路由
  defaultActive: {
    type: String,
    required: true,
  },
});

function handleSelectMenu(index) {
  router.push(index);
}
</script>

<template>
  <div class="page">
    <el-menu
      :default-active="defaultActive"
      class="el-menu-vertical-demo"
      @select="handleSelectMenu"
    >
      <slot></slot>
    </el-menu>
    <div class="view">
      <router-view></router-view>
    </div>
  </div>
</template>

<style scoped>
.page {
  display: flex;
  width: 100%;
  height: 100vh;
  background: #f5f7fa;
  overflow: hidden;
}

.view {
  flex: 1;
  min-width: 0;
  padding: 20px;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}
</style>
