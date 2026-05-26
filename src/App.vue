<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import { ElMessage } from 'element-plus'

/** @typedef {'measure' | 'calculate'} MeasureMode */

const mode = ref(/** @type {MeasureMode} */ ('measure'))
const points = ref(/** @type {{ x: number; y: number }[]} */ ([]))
const pairCompleted = ref(false)
const meterPerPixel = ref(/** @type {number | null} */ (null))
/** @type {import('vue').Ref<string>} */
const segmentLabel = ref('')

const canvasRef = ref(/** @type {HTMLCanvasElement | null} */ (null))

const COLORS = {
  pointFill: 'rgba(0, 230, 255, 0.55)',
  pointStroke: 'rgba(255, 220, 80, 0.95)',
  line: 'rgba(0, 255, 220, 0.85)',
  textFill: 'rgba(255, 200, 60, 0.95)',
  textStroke: 'rgba(0, 40, 50, 0.65)',
}

function syncCanvasSize() {
  const c = canvasRef.value
  if (!c) return
  c.width = window.innerWidth
  c.height = window.innerHeight
}

/**
 * @param {boolean} resetPoints
 * @param {boolean} resetPairFlag
 */
function clearCanvas(resetPoints = true, resetPairFlag = true) {
  const c = canvasRef.value
  const ctx = c?.getContext('2d')
  if (ctx && c) {
    ctx.clearRect(0, 0, c.width, c.height)
  }
  segmentLabel.value = ''
  if (resetPoints) points.value = []
  if (resetPairFlag) pairCompleted.value = false
}

/**
 * @param {MeasureMode} newMode
 */
function setMode(newMode) {
  mode.value = newMode
  clearCanvas(true, true)
  if (newMode === 'measure') {
    meterPerPixel.value = null
  }
  drawCanvas()
}

function drawCanvas() {
  const c = canvasRef.value
  if (!c) return
  const ctx = c.getContext('2d')
  if (!ctx) return

  ctx.clearRect(0, 0, c.width, c.height)
  const pts = points.value
  if (pts.length === 0) return

  const pointRadius = 3.5
  const pointStrokeWidth = 1
  const segmentLineWidth = 1

  const drawPoint = (/** @type {{ x: number; y: number }} */ p) => {
    ctx.beginPath()
    ctx.arc(p.x, p.y, pointRadius, 0, Math.PI * 2)
    ctx.fillStyle = COLORS.pointFill
    ctx.fill()
    ctx.lineWidth = pointStrokeWidth
    ctx.strokeStyle = COLORS.pointStroke
    ctx.stroke()
  }

  drawPoint(pts[0])

  if (pts.length < 2) return

  drawPoint(pts[1])
  ctx.beginPath()
  ctx.moveTo(pts[0].x, pts[0].y)
  ctx.lineTo(pts[1].x, pts[1].y)
  ctx.lineWidth = segmentLineWidth
  ctx.strokeStyle = COLORS.line
  ctx.stroke()

  if (pairCompleted.value && segmentLabel.value) {
    const mx = (pts[0].x + pts[1].x) / 2
    const my = (pts[0].y + pts[1].y) / 2
    ctx.font = 'bold 16px system-ui, sans-serif'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'bottom'
    const padX = 8
    const padY = 4
    const text = segmentLabel.value
    const metrics = ctx.measureText(text)
    const tw = metrics.width
    const th = 18
    ctx.fillStyle = 'rgba(0, 0, 0, 0.45)'
    ctx.fillRect(mx - tw / 2 - padX, my - th - padY - 6, tw + padX * 2, th + padY * 2)
    ctx.lineWidth = 1
    ctx.strokeStyle = COLORS.textStroke
    ctx.strokeText(text, mx, my - 8)
    ctx.lineWidth = 1
    ctx.fillStyle = COLORS.textFill
    ctx.fillText(text, mx, my - 8)
  }
}

/**
 * @param {number} x
 * @param {number} y
 */
function addPoint(x, y) {
  if (pairCompleted.value) {
    clearCanvas(true, true)
    points.value.push({ x, y })
    console.log('点已标记', Math.round(x), Math.round(y))
    drawCanvas()
    return
  }

  if (points.value.length === 2) {
    clearCanvas(true, true)
    points.value.push({ x, y })
    console.log('点已标记', Math.round(x), Math.round(y))
    drawCanvas()
    return
  }

  if (points.value.length === 0) {
    points.value.push({ x, y })
    console.log('点已标记', Math.round(x), Math.round(y))
    drawCanvas()
    return
  }

  if (points.value.length === 1) {
    points.value.push({ x, y })
    const p0 = points.value[0]
    const p1 = points.value[1]
    const pxDist = Math.hypot(p1.x - p0.x, p1.y - p0.y)

    if (pxDist < 1e-3) {
      points.value.pop()
      ElMessage.warning('两点距离过近，请重新选择第二个点')
      drawCanvas()
      return
    }

    if (mode.value === 'measure') {
      meterPerPixel.value = 100 / pxDist
      segmentLabel.value = '100 m (标准)'
      pairCompleted.value = true
    } else {
      if (meterPerPixel.value == null) {
        points.value.pop()
        ElMessage.warning('尚未设定100米标准，请先点击【度量长度】并标记两个点')
        drawCanvas()
        return
      }
      const realDist = pxDist * meterPerPixel.value
      segmentLabel.value = `${realDist.toFixed(1)} 米`
      pairCompleted.value = true
    }

    console.log('点已标记', Math.round(x), Math.round(y))
    drawCanvas()
  }
}

/**
 * @param {MouseEvent} event
 */
function handleContextMenu(event) {
  event.preventDefault()
  const t = event.target
  if (
    t instanceof Element &&
    (t.closest('.toolbar') || t.closest('.el-popper') || t.closest('.el-overlay'))
  ) {
    return
  }
  const c = canvasRef.value
  if (!c) return
  const rect = c.getBoundingClientRect()
  const x = event.clientX - rect.left
  const y = event.clientY - rect.top
  addPoint(x, y)
}

function handleResize() {
  syncCanvasSize()
  clearCanvas(true, true)
  drawCanvas()
  ElMessage.info('窗口尺寸已变化，已清空标点，请重新标点。')
}

onMounted(() => {
  window.addEventListener('contextmenu', handleContextMenu, true)
  window.addEventListener('resize', handleResize)
  nextTick(() => {
    syncCanvasSize()
    drawCanvas()
  })
})

onUnmounted(() => {
  window.removeEventListener('contextmenu', handleContextMenu, true)
  window.removeEventListener('resize', handleResize)
})
</script>

<template>
  <div class="app-root">
    <canvas ref="canvasRef" class="overlay-canvas" />

    <div class="toolbar toolbar--tl">
      <div class="toolbar__row">
        <el-button
          :type="mode === 'measure' ? 'primary' : 'default'"
          size="small"
          @click="setMode('measure')"
        >
          度量长度
        </el-button>
        <el-button
          :type="mode === 'calculate' ? 'primary' : 'default'"
          size="small"
          @click="setMode('calculate')"
        >
          计算长度
        </el-button>
      </div>
    </div>

    <div class="hud hud--br">
      <p class="hud__line">
        当前模式：<strong>{{ mode === 'measure' ? '度量长度' : '计算长度' }}</strong>
      </p>
      <p class="hud__line">
        比例尺状态：<strong>{{ meterPerPixel != null ? '已记录' : '未记录' }}</strong>
      </p>
    </div>
  </div>
</template>

<style scoped>
.app-root {
  position: fixed;
  inset: 0;
  margin: 0;
  padding: 0;
  background: transparent;
  pointer-events: none;
}

.overlay-canvas {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  display: block;
  background: transparent;
  pointer-events: none;
}

.toolbar {
  pointer-events: auto;
  padding: 10px 12px;
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.52);
  backdrop-filter: blur(4px);
  box-shadow: 0 4px 18px rgba(0, 0, 0, 0.35);
}

.toolbar--tl {
  position: fixed;
  top: 12px;
  left: 12px;
  z-index: 10;
}

.toolbar__row {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

/* 工具栏内未选中按钮：白字 + 半透明描边，与深色底更协调 */
.toolbar :deep(.el-button--default) {
  --el-button-text-color: rgba(255, 255, 255, 0.96);
  --el-button-bg-color: rgba(255, 255, 255, 0.1);
  --el-button-border-color: rgba(255, 255, 255, 0.38);
  --el-button-hover-text-color: #fff;
  --el-button-hover-bg-color: rgba(255, 255, 255, 0.18);
  --el-button-hover-border-color: rgba(255, 255, 255, 0.55);
  --el-button-active-text-color: #fff;
  --el-button-active-bg-color: rgba(255, 255, 255, 0.22);
  --el-button-active-border-color: rgba(255, 255, 255, 0.6);
  color: rgba(255, 255, 255, 0.96);
}

.toolbar :deep(.el-button--primary) {
  font-weight: 600;
}

.hud {
  pointer-events: none;
  padding: 10px 14px;
  border-radius: 10px;
  background: rgba(0, 0, 0, 0.45);
  backdrop-filter: blur(3px);
  color: rgba(255, 255, 255, 0.92);
  font-size: 13px;
  line-height: 1.5;
  max-width: min(420px, calc(100vw - 24px));
}

.hud--br {
  position: fixed;
  right: 12px;
  bottom: 12px;
  z-index: 10;
}

.hud__line {
  margin: 0;
}

.hud__line + .hud__line {
  margin-top: 4px;
}
</style>
