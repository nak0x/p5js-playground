<template>
  <div ref="canvasContainer" class="sketch-container">
    <!-- Hidden file input triggered by the GUI button -->
    <input
      ref="fileInput"
      type="file"
      accept="audio/mpeg,audio/flac,audio/wav,audio/x-wav,.mp3,.flac,.wav"
      style="display: none"
      @change="onFileSelected"
    />
  </div>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'

const canvasContainer = ref(null)
const fileInput = ref(null)
let p5Instance = null
let gui = null

// Web Audio nodes
let audioCtx = null
let analyser = null
let sourceNode = null   // AudioBufferSourceNode for the loaded file
let audioBuffer = null  // decoded audio data
let startedAt = 0       // audioCtx.currentTime when playback started
let pausedAt = 0        // how far into the track we paused
let isPlaying = false

// Expose to GUI callbacks
const onFileSelected = async (event) => {
  const file = event.target.files?.[0]
  if (!file || !audioCtx) return

  // Stop current playback
  stopAudio()

  const arrayBuf = await file.arrayBuffer()
  audioBuffer = await audioCtx.decodeAudioData(arrayBuf)
  pausedAt = 0
  settings.fileName = file.name
  settings.duration = audioBuffer.duration
  fileNameController?.updateDisplay()
  playAudio()
}

// Mutable settings object (lil-gui mutates it directly)
const settings = {
  fileName: 'No file loaded',
  duration: 0,
  sensitivity: 2.0,
  barCount: 64,
  colorHue: 200,
  colorSaturation: 80,
  strokeWeight: 2,
  mirrorX: true,
  showWaveform: true,
  waveColor: '#ffffff',
  bgAlpha: 30,
}

let fileNameController = null

async function playAudio () {
  if (!audioCtx || !audioBuffer || isPlaying) return
  // Browsers suspend AudioContext until a user gesture — resume it first
  if (audioCtx.state === 'suspended') await audioCtx.resume()
  sourceNode = audioCtx.createBufferSource()
  sourceNode.buffer = audioBuffer
  sourceNode.connect(analyser)
  sourceNode.start(0, pausedAt)
  startedAt = audioCtx.currentTime - pausedAt
  isPlaying = true
  sourceNode.onended = () => {
    isPlaying = false
    pausedAt = 0
  }
}

function stopAudio () {
  if (!isPlaying || !sourceNode) return
  sourceNode.onended = null
  sourceNode.stop()
  sourceNode.disconnect()
  pausedAt = 0
  isPlaying = false
}

function pauseAudio () {
  if (!isPlaying || !sourceNode) return
  pausedAt = audioCtx.currentTime - startedAt
  sourceNode.onended = null
  sourceNode.stop()
  sourceNode.disconnect()
  isPlaying = false
}

onMounted(async () => {
  const [{ default: p5 }, { default: GUI }] = await Promise.all([
    import('p5'),
    import('lil-gui'),
  ])

  // ── Audio context ────────────────────────────────────────────────────────
  audioCtx = new (window.AudioContext || window.webkitAudioContext)()
  analyser = audioCtx.createAnalyser()
  analyser.fftSize = 2048
  analyser.smoothingTimeConstant = 0.8
  // Wire analyser → speakers once; sourceNode → analyser is done per play
  analyser.connect(audioCtx.destination)

  // ── lil-gui panel (flat — no nested folders) ────────────────────────────
  gui = new GUI({ title: 'Sound Reactive' })

  // File display
  fileNameController = gui.add(settings, 'fileName').name('File').disable()

  // Playback
  gui.add({ load: () => fileInput.value?.click() }, 'load').name('📂 Load File')
  gui.add({ play: playAudio }, 'play').name('▶ Play')
  gui.add({ pause: pauseAudio }, 'pause').name('⏸ Pause')
  gui.add({ stop: stopAudio }, 'stop').name('⏹ Stop')

  // Visualiser
  gui.add(settings, 'bgAlpha', 0, 255, 1).name('Trail Alpha')
  gui.add(settings, 'sensitivity', 0.1, 5, 0.05).name('Sensitivity')
  gui.add(settings, 'barCount', 4, 256, 1).name('Bar Count')
  gui.add(settings, 'strokeWeight', 0.5, 8, 0.5).name('Stroke Width')
  gui.add(settings, 'mirrorX').name('Mirror Bars')
  gui.add(settings, 'showWaveform').name('Show Waveform')

  // Color
  gui.add(settings, 'colorHue', 0, 360, 1).name('Hue')
  gui.add(settings, 'colorSaturation', 0, 100, 1).name('Saturation')
  gui.addColor(settings, 'waveColor').name('Waveform Color')

  // ── p5 sketch (instance mode) ────────────────────────────────────────────
  const sketch = (p) => {
    p.setup = () => {
      const cnv = p.createCanvas(
        canvasContainer.value.offsetWidth,
        canvasContainer.value.offsetHeight,
      )
      cnv.parent(canvasContainer.value)
      p.colorMode(p.HSB, 360, 100, 100, 255)
    }

    p.draw = () => {
      p.background(0, 0, 6, settings.bgAlpha)

      if (!isPlaying) {
        // Idle animation
        const t = p.frameCount * 0.01
        p.stroke(settings.colorHue, 50, 60, 180)
        p.strokeWeight(1)
        p.noFill()
        p.ellipse(p.width / 2, p.height / 2, 60 + Math.sin(t) * 20, 60 + Math.sin(t) * 20)
        p.fill(0, 0, 70)
        p.noStroke()
        p.textAlign(p.CENTER, p.CENTER)
        p.textSize(15)
        const msg = audioBuffer
          ? `⏸ Paused — "${settings.fileName}"`
          : 'Load a file via the Settings panel →'
        p.text(msg, p.width / 2, p.height / 2 + 60)
        return
      }

      const bufLen = analyser.frequencyBinCount
      const freqData = new Uint8Array(bufLen)
      const waveData = new Uint8Array(bufLen)
      analyser.getByteFrequencyData(freqData)
      analyser.getByteTimeDomainData(waveData)

      const w = p.width
      const h = p.height
      const barCount = Math.min(settings.barCount, bufLen)
      const step = Math.floor(bufLen / barCount)
      const barW = settings.mirrorX ? w / barCount / 2 : w / barCount

      // ── Frequency bars ─────────────────────────────────────────────────
      for (let i = 0; i < barCount; i++) {
        const bin = freqData[i * step] ?? 0
        const barH = (bin / 255) * h * settings.sensitivity
        const hue = (settings.colorHue + i * (360 / barCount)) % 360
        const bri = p.map(bin, 0, 255, 30, 100)
        p.stroke(hue, settings.colorSaturation, bri, 220)
        p.strokeWeight(settings.strokeWeight)

        if (settings.mirrorX) {
          const xR = w / 2 + i * barW + barW / 2
          const xL = w / 2 - i * barW - barW / 2
          p.line(xR, h, xR, h - barH)
          p.line(xL, h, xL, h - barH)
        } else {
          p.line(i * barW + barW / 2, h, i * barW + barW / 2, h - barH)
        }
      }

      // ── Waveform overlay ───────────────────────────────────────────────
      if (settings.showWaveform) {
        p.stroke(settings.waveColor)
        p.strokeWeight(1.5)
        p.noFill()
        p.beginShape()
        for (let i = 0; i < waveData.length; i++) {
          const x = p.map(i, 0, waveData.length - 1, 0, w)
          const y = p.map(waveData[i], 0, 255, h * 0.2, h * 0.8)
          p.vertex(x, y)
        }
        p.endShape()
      }

      // ── Central amplitude circle ───────────────────────────────────────
      const avg = freqData.reduce((a, b) => a + b, 0) / freqData.length
      const r = (avg / 255) * h * settings.sensitivity * 0.6
      p.stroke(settings.colorHue, settings.colorSaturation, 90, 150)
      p.strokeWeight(1)
      p.noFill()
      p.ellipse(w / 2, h / 2, r, r)
    }

    p.windowResized = () => {
      if (!canvasContainer.value) return
      p.resizeCanvas(canvasContainer.value.offsetWidth, canvasContainer.value.offsetHeight)
    }
  }

  p5Instance = new p5(sketch)
})

onBeforeUnmount(() => {
  stopAudio()
  gui?.destroy()
  p5Instance?.remove()
  audioCtx?.close()
})
</script>

<style scoped>
.sketch-container {
  width: 100%;
  height: 100%;
}

/* lil-gui theming — use its own CSS custom properties for spacing */
:global(.lil-gui) {
  z-index: 100;
  position: fixed !important;
  top: 16px !important;
  right: 16px !important;

  /* Increase row height and internal padding */
  --spacing: 8px;
  --widget-height: 24px;
  --title-height: 36px;
  --name-width: 50%;

  /* Slightly wider so labels don't get cut off */
  width: auto !important;
}


</style>
