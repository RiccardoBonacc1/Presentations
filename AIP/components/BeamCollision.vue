<script setup lang="ts">
import { computed, onUnmounted, ref, useId, watch } from 'vue'
import { useIsSlideActive, useNav, useSlideContext } from '@slidev/client'

// Two protons (the same blue "pancakes" with partons inside as PartonCollision.vue)
// fly in along the beam line from either side and collide at (x, y). Charged
// tracks then leave the collision point: most go forward into LHCb's acceptance,
// a few go backward. It is drawn in the pixel coordinates of the picture it is
// laid over (viewBox `width` x `height`). It plays when `play` turns true; the
// overview and PDF export show the end state.

const props = defineProps({
  play: { type: Boolean, default: false },
  x: { type: Number, default: 118 },
  y: { type: Number, default: 438 },
  width: { type: Number, default: 1024 },
  height: { type: Number, default: 790 },
})

const uid = `bc${useId().replace(/[^\w-]/g, '-')}`

const RX = 18, RY = 78       // pancake half-thickness and half-height
const START = 300            // how far either side of (x, y) each proton starts
const STOP = 0.55 * RX       // they stop partly overlapped, as in PartonCollision
const T_HIT = 1.4            // s from play to the collision (same speed both sides)

// the partons inside each proton, from a fixed seed
function partons(seed: number) {
  let s = seed
  const rnd = () => ((s = (s * 16807) % 2147483647) / 2147483647)
  return Array.from({ length: 14 }, () => {
    const v = (rnd() * 2 - 1) * 0.86
    const u = (rnd() * 2 - 1) * Math.sqrt(1 - v * v) * 0.6
    return { x: u * RX, y: v * RY, r: 3.2 + rnd() * 2, ph: rnd() * 6.28 }
  })
}
const PARTONS = [partons(11), partons(29)]

// tracks: angle from the beam (degrees, y down) and length in picture pixels.
// Forward ones stay inside LHCb's acceptance (the thin lines in the drawing).
const TRACKS = [
  { deg: -11, len: 330 }, { deg: -7.5, len: 420 }, { deg: -4, len: 260 }, { deg: -1.5, len: 460 },
  { deg: 2.5, len: 380 }, { deg: 5.5, len: 300 }, { deg: 9, len: 440 }, { deg: 12, len: 280 },
  { deg: 168, len: 70 }, { deg: 174, len: 95 }, { deg: 187, len: 80 }, { deg: 193, len: 60 },
].map((t, i) => ({ ...t, dx: Math.cos(t.deg * Math.PI / 180), dy: Math.sin(t.deg * Math.PI / 180), delay: 0.03 * i }))

const active = useIsSlideActive()
const { $renderContext } = useSlideContext()
const reduced = typeof matchMedia === 'function' && matchMedia('(prefers-reduced-motion: reduce)').matches
// the PDF/PNG export photographs each slide straight away, so it gets the end state
const { isPrintMode } = useNav()
const live = computed(() => !reduced && !isPrintMode.value && ['slide', 'presenter'].includes($renderContext.value))

const clock = ref(0)
const playStart = ref<number | null>(null)
const running = ref(false)
let raf = 0, t0 = 0
function frame(now: number) {
  raf = requestAnimationFrame(frame)
  if (!t0) t0 = now
  clock.value = (now - t0) / 1000
}
function stop() {
  if (raf) cancelAnimationFrame(raf)
  raf = 0
  running.value = false
}
watch([active, live], ([a, l]) => {
  stop()
  if (a && l) {
    t0 = 0; clock.value = 0; running.value = true; raf = requestAnimationFrame(frame)
    if (props.play) playStart.value = 0
  }
}, { immediate: true })
onUnmounted(stop)
watch(() => props.play, (p) => { playStart.value = p ? clock.value : null }, { immediate: true })

// time since the collision started playing: < 0 waiting, large once finished
const tau = computed(() => {
  if (!props.play) return -1
  if (!running.value) return 99
  return clock.value - (playStart.value ?? clock.value)
})

const clamp01 = (v: number) => Math.min(1, Math.max(0, v))
const smooth = (a: number, b: number, v: number) => {
  const s = clamp01((v - a) / (b - a))
  return s * s * (3 - 2 * s)
}

const protons = computed(() => {
  const tt = tau.value
  const travel = (START - STOP) * clamp01(tt / T_HIT)
  // fade in as they fly in, fade out after the collision so the tracks stand out
  const opacity = smooth(0, 0.35, tt) * (1 - smooth(T_HIT + 0.2, T_HIT + 1.0, tt))
  return [-1, 1].map((side, i) => ({
    side,
    x: props.x + side * (START - travel),
    opacity,
    // the "p" labels sit a little outward and leave before the two meet
    label: 1 - smooth(T_HIT - 0.45, T_HIT - 0.1, tt),
    partons: PARTONS[i].map(p => ({
      ...p,
      jx: running.value ? 1.6 * Math.sin(clock.value * 3 + p.ph) : 0,
      jy: running.value ? 2.4 * Math.cos(clock.value * 2.3 + p.ph) : 0,
    })),
  }))
})

const flash = computed(() => {
  const s = tau.value - T_HIT
  return {
    ring: s > 0 && s < 0.8 ? { r: 8 + 120 * s, opacity: 1 - s / 0.8 } : null,
    core: s > 0 ? Math.max(0, 1 - s / 0.5) : 0,
  }
})

const tracks = computed(() => {
  const s = tau.value - T_HIT
  return TRACKS.map((t) => {
    const d = s > t.delay ? t.len * (1 - Math.exp(-4 * (s - t.delay))) : 0
    return { x2: props.x + t.dx * d, y2: props.y + t.dy * d, show: d > 0.5 }
  })
})
</script>

<template>
  <svg class="beam-collision" :viewBox="`0 0 ${width} ${height}`" role="img"
    aria-label="Two protons fly in along the beam pipe and collide in the VELO; tracks leave the collision point">
    <defs>
      <radialGradient :id="`${uid}-proton`" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="var(--bc-proton)" stop-opacity="0.5" />
        <stop offset="100%" stop-color="var(--bc-proton)" stop-opacity="0.2" />
      </radialGradient>
      <filter :id="`${uid}-blur`" x="-100%" y="-100%" width="300%" height="300%">
        <feGaussianBlur stdDeviation="7" />
      </filter>
    </defs>

    <g v-for="p in protons" v-show="p.opacity > 0" :key="p.side" :opacity="p.opacity">
      <!-- a white backing keeps the pancake readable over the busy drawing -->
      <ellipse :cx="p.x" :cy="y" :rx="RX" :ry="RY" class="backing" />
      <ellipse :cx="p.x" :cy="y" :rx="RX" :ry="RY" :fill="`url(#${uid}-proton)`" class="pancake" />
      <circle v-for="(q, i) in p.partons" :key="i" :cx="p.x + q.x + q.jx" :cy="y + q.y + q.jy" :r="q.r" class="parton" />
      <text :x="p.x + p.side * 14" :y="y - RY - 26" class="proton-label" :opacity="0.75 * p.label">p</text>
    </g>

    <g>
      <line v-for="(t, i) in tracks" v-show="t.show" :key="i" :x1="x" :y1="y" :x2="t.x2" :y2="t.y2" class="track" />
    </g>

    <circle v-if="flash.ring" :cx="x" :cy="y" :r="flash.ring.r" class="flash-ring" :opacity="flash.ring.opacity" />
    <circle :cx="x" :cy="y" r="26" class="flash-core" :filter="`url(#${uid}-blur)`" :opacity="flash.core" />
    <circle v-if="tracks[0].show" :cx="x" :cy="y" r="5" class="vertex" />
  </svg>
</template>

<style scoped>
.beam-collision {
  overflow: visible;
  pointer-events: none;
  --bc-proton: var(--slidev-theme-primary, #3333b3);
  --bc-gold: #d9a21b;
}

.backing {
  fill: #fff;
  fill-opacity: 0.7;
}

.pancake {
  stroke: var(--bc-proton);
  stroke-opacity: 0.7;
  stroke-width: 2.5;
}

.parton {
  fill: var(--bc-proton);
  opacity: 0.75;
}

.proton-label {
  fill: #222;
  font-size: 40px;
  font-style: italic;
  text-anchor: middle;
  dominant-baseline: central;
}

.track {
  stroke: #e0662b;
  stroke-width: 4;
  stroke-linecap: round;
  stroke-opacity: 0.9;
}

.flash-ring {
  fill: none;
  stroke: var(--bc-gold);
  stroke-width: 5;
}

.flash-core {
  fill: var(--bc-gold);
}

.vertex {
  fill: #222;
}
</style>
