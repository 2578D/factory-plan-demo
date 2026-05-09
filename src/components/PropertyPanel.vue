<template>
  <div class="panel" v-if="node">
    <div class="panel-title">属性编辑</div>
    <div class="field">
      <label>类型</label>
      <span class="type-badge">{{ typeLabel }}</span>
    </div>
    <div class="field">
      <label>名称</label>
      <input v-model="form.label" @input="emitUpdate" />
    </div>
    <div class="field">
      <label>颜色</label>
      <div class="color-row">
        <input type="color" v-model="form.color" @input="emitUpdate" class="color-picker" />
        <span class="color-value">{{ form.color }}</span>
      </div>
    </div>
    <div class="field">
      <label>尺寸</label>
      <div class="size-row">
        <span>{{ node.width?.toFixed(0) }} × {{ node.height?.toFixed(0) }}</span>
      </div>
    </div>
    <div class="field">
      <label>ID</label>
      <span class="id-text">{{ node.id?.slice(0, 8) }}…</span>
    </div>
    <button class="delete-btn" @click="$emit('delete-node', node.id)">删除此区域</button>
  </div>
  <div class="panel panel-empty" v-else>
    <div class="panel-title">属性</div>
    <p>点击画布中的区域以编辑属性</p>
  </div>
</template>

<script setup>
import { reactive, watch, computed } from 'vue'

const props = defineProps({
  node: Object,
})
const emit = defineEmits(['update-node', 'delete-node'])

const form = reactive({
  label: '',
  color: '',
})

const TYPE_LABELS = {
  workshop: '车间',
  warehouse: '仓库',
  office: '办公区',
  corridor: '通道',
  restroom: '卫生间',
  meeting: '会议室',
}

const typeLabel = computed(() => TYPE_LABELS[props.node?.type] || props.node?.type || '')

watch(
  () => props.node,
  (n) => {
    if (n) {
      form.label = n.label || ''
      form.color = n.color || '#4A90D9'
    }
  },
  { immediate: true }
)

function emitUpdate() {
  emit('update-node', {
    label: form.label,
    color: form.color,
  })
}
</script>

<style scoped>
.panel {
  width: 220px;
  background: #fff;
  border-left: 1px solid #e0e0e0;
  padding: 16px 14px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  overflow-y: auto;
}
.panel-title {
  font-size: 14px;
  font-weight: bold;
  color: #333;
}
.panel-empty p {
  font-size: 12px;
  color: #999;
  margin-top: 8px;
}
.field {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.field label {
  font-size: 12px;
  color: #888;
}
.field input[type="text"],
.field input {
  padding: 6px 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 13px;
  outline: none;
  transition: border-color 0.15s;
}
.field input:focus {
  border-color: #4A90D9;
}
.type-badge {
  display: inline-block;
  padding: 2px 8px;
  background: #f0f0f0;
  border-radius: 3px;
  font-size: 12px;
  color: #555;
}
.color-row {
  display: flex;
  align-items: center;
  gap: 8px;
}
.color-picker {
  width: 32px;
  height: 32px;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  padding: 2px;
}
.color-value {
  font-size: 12px;
  color: #666;
  font-family: monospace;
}
.size-row {
  font-size: 13px;
  color: #333;
}
.id-text {
  font-size: 11px;
  color: #aaa;
  font-family: monospace;
}
.delete-btn {
  margin-top: 12px;
  padding: 8px;
  background: #fef0f0;
  border: 1px solid #fbc4c4;
  border-radius: 4px;
  color: #f56c6c;
  cursor: pointer;
  font-size: 13px;
  transition: all 0.15s;
}
.delete-btn:hover {
  background: #f56c6c;
  color: #fff;
}
</style>
