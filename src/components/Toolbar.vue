<template>
  <div class="toolbar">
    <div class="toolbar-title">区域工具</div>
    <div class="toolbar-hint">点击添加到画布</div>
    <div
      v-for="zone in zones"
      :key="zone.type"
      class="tool-item"
      :style="{ borderLeftColor: zone.color }"
      @click="handleAdd(zone.type)"
    >
      <span class="color-dot" :style="{ background: zone.color }"></span>
      <span>{{ zone.label }}</span>
    </div>
    <div class="toolbar-section">
      <div class="toolbar-title">操作</div>
      <button class="action-btn" @click="$emit('clear-all')">清空画布</button>
    </div>
  </div>
</template>

<script setup>
defineEmits(['add-node', 'clear-all'])

const zones = [
  { type: 'workshop', label: '车间', color: '#4A90D9' },
  { type: 'warehouse', label: '仓库', color: '#67C23A' },
  { type: 'office', label: '办公区', color: '#E6A23C' },
  { type: 'corridor', label: '通道', color: '#909399' },
  { type: 'restroom', label: '卫生间', color: '#F56C6C' },
  { type: 'meeting', label: '会议室', color: '#9B59B6' },
]

function handleAdd(type) {
  // dispatch a custom event so App can add node at center
  const e = new CustomEvent('toolbar-add', { detail: { type } })
  window.dispatchEvent(e)
}
</script>

<style scoped>
.toolbar {
  width: 180px;
  background: #fff;
  border-right: 1px solid #e0e0e0;
  padding: 16px 12px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  overflow-y: auto;
}
.toolbar-title {
  font-size: 14px;
  font-weight: bold;
  color: #333;
  margin-bottom: 4px;
}
.toolbar-hint {
  font-size: 11px;
  color: #999;
  margin-bottom: 8px;
}
.tool-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 10px;
  border-radius: 4px;
  border-left: 3px solid;
  cursor: pointer;
  font-size: 13px;
  color: #333;
  transition: background 0.15s;
}
.tool-item:hover {
  background: #f0f0f0;
}
.color-dot {
  width: 12px;
  height: 12px;
  border-radius: 2px;
  flex-shrink: 0;
}
.toolbar-section {
  margin-top: 16px;
  border-top: 1px solid #eee;
  padding-top: 12px;
}
.action-btn {
  width: 100%;
  padding: 8px;
  background: #f5f5f5;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
  color: #666;
  transition: all 0.15s;
}
.action-btn:hover {
  background: #e8e8e8;
  color: #333;
}
</style>
