<template>
  <div class="app-container">
    <Toolbar @add-node="addNode" @clear-all="clearAll" />
    <div class="main-area" ref="containerRef"></div>
    <PropertyPanel :node="selectedNode" @update-node="updateNode" @delete-node="deleteNode" />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Graph, Selection, Transform } from '@antv/x6'
import Toolbar from './components/Toolbar.vue'
import PropertyPanel from './components/PropertyPanel.vue'

const containerRef = ref(null)
const selectedNode = ref(null)

let graph = null

const ZONE_TYPES = {
  workshop: { label: '车间', color: '#4A90D9', width: 200, height: 120 },
  warehouse: { label: '仓库', color: '#67C23A', width: 180, height: 140 },
  office: { label: '办公区', color: '#E6A23C', width: 160, height: 100 },
  corridor: { label: '通道', color: '#909399', width: 240, height: 40 },
  restroom: { label: '卫生间', color: '#F56C6C', width: 80, height: 80 },
  meeting: { label: '会议室', color: '#9B59B6', width: 120, height: 100 },
}

function addNode(type) {
  const zone = ZONE_TYPES[type]
  if (!zone) return

  const area = graph.getContentArea()
  const cx = area.x + area.width / 2 + (Math.random() - 0.5) * 100
  const cy = area.y + area.height / 2 + (Math.random() - 0.5) * 100
  const x = Math.max(10, cx - zone.width / 2)
  const y = Math.max(10, cy - zone.height / 2)

  graph.addNode({
    x,
    y,
    width: zone.width,
    height: zone.height,
    shape: 'rect',
    attrs: {
      body: {
        fill: zone.color,
        stroke: '#333',
        strokeWidth: 2,
        rx: 4,
        ry: 4,
      },
      label: {
        text: zone.label,
        fill: '#fff',
        fontSize: 14,
        fontWeight: 'bold',
      },
    },
    data: {
      type,
      label: zone.label,
      color: zone.color,
    },
  })
}

function updateNode(data) {
  if (!selectedNode.value) return
  const node = graph.getCellById(selectedNode.value.id)
  if (!node) return

  node.attr('body/fill', data.color)
  node.attr('label/text', data.label)
  node.setData({ ...node.getData(), label: data.label, color: data.color })
  selectedNode.value = { ...selectedNode.value, ...data }
}

function deleteNode(id) {
  graph.getCellById(id)?.remove()
  selectedNode.value = null
}

function clearAll() {
  graph.clearCells()
  selectedNode.value = null
}

function onToolbarAdd(e) {
  addNode(e.detail.type)
}

function selectNode(node) {
  const data = node.getData()
  const size = node.size()
  selectedNode.value = {
    id: node.id,
    type: data.type,
    label: data.label,
    color: data.color,
    width: size.width,
    height: size.height,
  }
}

onMounted(() => {
  window.addEventListener('toolbar-add', onToolbarAdd)

  graph = new Graph({
    container: containerRef.value,
    autoResize: true,
    grid: {
      visible: true,
      type: 'dot',
      args: { color: '#ddd', thickness: 1 },
    },
    panning: true,
    mousewheel: {
      enabled: true,
      modifiers: ['ctrl', 'meta'],
    },
    connecting: false,
  })

  // Selection plugin
  graph.use(
    new Selection({
      enabled: true,
      rubberband: false,
      showNodeSelectionBox: true,
    })
  )

  // Transform plugin (resize handles on selected nodes)
  graph.use(
    new Transform({
      resizable: true,
      orthogonalResizing: false,
      restrictedResizing: true,
      preserveAspectRatio: false,
    })
  )

  // Events
  graph.on('node:click', ({ node }) => {
    selectNode(node)
  })

  graph.on('blank:click', () => {
    selectedNode.value = null
  })

  graph.on('node:change:size', ({ node }) => {
    if (selectedNode.value?.id === node.id) {
      const size = node.size()
      selectedNode.value = { ...selectedNode.value, width: size.width, height: size.height }
    }
  })

  // Pre-populate demo data
  const demoData = [
    { type: 'workshop', x: 50, y: 50 },
    { type: 'warehouse', x: 300, y: 50 },
    { type: 'office', x: 300, y: 220 },
    { type: 'corridor', x: 50, y: 200 },
    { type: 'meeting', x: 520, y: 50 },
  ]
  demoData.forEach(d => {
    const zone = ZONE_TYPES[d.type]
    graph.addNode({
      x: d.x,
      y: d.y,
      width: zone.width,
      height: zone.height,
      shape: 'rect',
      attrs: {
        body: { fill: zone.color, stroke: '#333', strokeWidth: 2, rx: 4, ry: 4 },
        label: { text: zone.label, fill: '#fff', fontSize: 14, fontWeight: 'bold' },
      },
      data: { type: d.type, label: zone.label, color: zone.color },
    })
  })
})

onUnmounted(() => {
  window.removeEventListener('toolbar-add', onToolbarAdd)
  graph?.dispose()
})
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
html, body, #app {
  width: 100%;
  height: 100%;
  overflow: hidden;
  font-family: 'Microsoft YaHei', 'PingFang SC', sans-serif;
}
.app-container {
  display: flex;
  width: 100%;
  height: 100vh;
}
.main-area {
  flex: 1;
  overflow: hidden;
  background: #f5f5f5;
}
</style>
