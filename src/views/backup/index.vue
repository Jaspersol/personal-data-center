<script setup>
import { computed, onMounted, onUnmounted, reactive } from "vue";
import { ElMessage } from "element-plus";
import { loadSettingsFromIdb, subscribeSettingsChanges } from "../../db/settings-idb.js";

const state = reactive({
  backupSources: [],
  backupDestination: "",
  selectedForBackup: [],
  backupResult: null,
  loading: false,
  readingLog: false,
  logContent: "",
});

const hasApi = computed(() => typeof window !== "undefined" && !!window.backupApi);

async function loadSettings() {
  const data = await loadSettingsFromIdb();
  state.backupDestination = data.backupDestination || "";
  state.backupSources = data.backupSources || [];
  state.selectedForBackup = state.backupSources.map((s) => s.path);
}

function getSelectedSources() {
  const selectedSet = new Set(state.selectedForBackup);
  return state.backupSources
    .filter((item) => selectedSet.has(item.path))
    .map((item) => ({ name: item.name, path: item.path }));
}

async function readLog() {
  if (!hasApi.value) return;
  state.readingLog = true;
  try {
    state.logContent = await window.backupApi.readLog();
  } catch {
    ElMessage.error("读取日志失败");
  } finally {
    state.readingLog = false;
  }
}

async function runBackup() {
  if (!hasApi.value) return;
  const selectedSources = getSelectedSources();
  if (!state.backupDestination.trim()) {
    ElMessage.warning("请先在设置中配置备份存放路径");
    return;
  }
  if (selectedSources.length === 0) {
    ElMessage.warning("请至少勾选一个要备份的源路径");
    return;
  }

  state.loading = true;
  try {
    const result = await window.backupApi.runBackup({
      selectedSources,
      backupDestination: state.backupDestination,
    });
    state.backupResult = result;
    ElMessage.success(`备份完成：成功 ${result.successCount}，失败 ${result.failedCount}`);
    await readLog();
  } catch (error) {
    ElMessage.error(error.message || "备份失败");
  } finally {
    state.loading = false;
  }
}

function toggleSelected(path) {
  if (state.selectedForBackup.includes(path)) {
    state.selectedForBackup = state.selectedForBackup.filter((item) => item !== path);
  } else {
    state.selectedForBackup = [...state.selectedForBackup, path];
  }
}

async function openPath(pathValue) {
  if (!hasApi.value || !pathValue) return;
  const errorMessage = await window.backupApi.openPath(pathValue);
  if (errorMessage) ElMessage.error(`打开路径失败: ${errorMessage}`);
}

let unsubscribeSettings = () => {};

onMounted(async () => {
  unsubscribeSettings = subscribeSettingsChanges(loadSettings);
  await loadSettings();
  await readLog();
  if (!hasApi.value) ElMessage.warning("当前不是 Electron 环境，请启动客户端。");
});

onUnmounted(() => unsubscribeSettings());
</script>

<template>
  <div class="button-row">
    <el-button type="primary" :loading="state.loading" @click="runBackup">手动执行备份</el-button>
    <el-button
      :disabled="!hasApi || !state.backupDestination"
      @click="openPath(state.backupDestination)"
    >
      打开备份路径
    </el-button>
    <el-button :loading="state.readingLog" @click="readLog">刷新日志</el-button>
  </div>
  <div class="main-container">
    <div class="checkbox-container">
      <h4>选择执行备份:</h4>
      <el-card class="checkbox-card">
        <div v-if="state.backupSources.length === 0" class="empty-hint">
          尚未配置被备份项，请先在「设置」中添加要备份的文件夹。
        </div>
        <label v-for="s in state.backupSources" :key="s.id">
          <input
            type="checkbox"
            :checked="state.selectedForBackup.includes(s.path)"
            @change="toggleSelected(s.path)"
          />
          <span class="chk-label">{{ s.name }}</span>
          <el-button size="small" @click="openPath(s.path)">打开路径</el-button>
        </label>
      </el-card>
    </div>
    <div class="log-container">
      <h4>备份日志</h4>
      <el-card class="log-card">
        <pre class="log-content">{{ state.logContent }}</pre>
      </el-card>
    </div>
  </div>
</template>

<style scoped>
.button-row {
  display: flex;
  gap: 8px;
  align-items: center;
  flex-wrap: wrap;
  margin-bottom: 12px;
}

.main-container {
  display: flex;
  flex: 1;
  flex-direction: row;
  gap: 20px;
  min-width: 0;
  align-items: stretch;
  min-height: 0;
  overflow: hidden;
}

.checkbox-container {
  display: flex;
  flex-direction: column;
  width: 360px;
  flex: none;
  min-width: 0;
}

.checkbox-card {
  flex: 1;
  min-height: 0;
  overflow: auto;
}

.checkbox-card label {
  padding: 8px 0;
  display: flex;
  gap: 8px;
  align-items: center;
}

.checkbox-card .empty-hint {
  padding: 8px 0;
  color: #6b7280;
  font-size: 13px;
}

.checkbox-card span {
  flex: 1;
  min-width: 0;
  white-space: pre-wrap;
  word-wrap: break-word;
  margin-right: auto;
}

.log-container {
  display: flex;
  flex-direction: column;
  flex: 1;
  min-width: 0;
}

.log-card {
  padding: 10px;
  flex: 1;
  min-height: 0;
  overflow: auto;
}

.log-content {
  white-space: pre-wrap;
  word-wrap: break-word;
}
</style>
