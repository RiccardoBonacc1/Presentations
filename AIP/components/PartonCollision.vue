<script setup lang="ts">
import { computed, onUnmounted, ref, useId, watch } from 'vue'
import { useIsSlideActive, useNav, useSlideContext } from '@slidev/client'

// Two Lorentz-contracted protons ("pancakes", seen side on) close in until they
// partly overlap, and charm is made in the overlap at that moment. `sps`: one gluon from each proton meets at a single point and two cc̄
// pairs leave that one vertex. `dps`: two gluon pairs meet at two points apart
// in the transverse plane, and each makes one cc̄ pair. The collision plays when
// `play` turns true and then holds; a click on the panel replays it. The
// overview and PDF export show the final state (or the start, before `play`).
// `settled` shows the final state straight away (no replay).

const props = defineProps({
  mode: { type: String as () => 'sps' | 'dps', default: 'sps' },
  play: { type: Boolean, default: false },
  settled: { type: Boolean, default: false },
})

// unique per instance: the same collision appears on more than one slide, and
// a duplicated SVG id makes url(#…) resolve to the copy on a hidden slide
const uid = `pc${useId().replace(/[^\w-]/g, '-')}`

const W = 520, H = 360
const CX = W / 2, CY = H / 2 - 10
const RX = 30, RY = 118     // pancake half-thickness and half-height
const START = 200           // how far left/right of centre each proton starts
const STOP = 0.55 * RX      // where each stops: the two overlap by part of their width
const T_HIT = 1.3           // s from play to the collision
const SPEED = (START - STOP) / T_HIT
const FLY = { sps: 150, dps: 140 }   // how far the charm quarks travel

type Product = { dx: number, dy: number, anti: boolean }
type Vertex = { y: number, delay: number, products: Product[] }
const dir = (deg: number, anti: boolean): Product => {
  const a = (deg * Math.PI) / 180
  return { dx: Math.cos(a), dy: Math.sin(a), anti }
}

// angles in degrees, SVG convention (y down). Each c̄ leaves back to back with
// its c: in DPS because each gg → cc̄ is 2 → 2, and in SPS drawn the same way
// for consistency.
// The two c that form the Ξcc++ must be close in momentum, so they leave in
// nearly the same direction (small opening angle) and stay close; the c̄ take
// the recoil.
const VERTICES: Record<'sps' | 'dps', Vertex[]> = {
  sps: [
    { y: 0, delay: 0, products: [dir(-12, false), dir(168, true), dir(4, false), dir(184, true)] },
  ],
  dps: [
    { y: -64, delay: 0, products: [dir(12, false), dir(192, true)] },
    { y: 60, delay: 0.08, products: [dir(-14, false), dir(166, true)] },
  ],
}
const PROCESS = { sps: 'gg → cc̄cc̄', dps: 'gg → cc̄  ⊗  gg → cc̄' }

// After the pairs fly out, the two charm quarks (one from each cc̄ pair) drift
// together and bind into a Ξcc++ (the light quark is left out); the c̄ dim.
const BIND = { sps: { x: 442, y: 163 }, dps: { x: 438, y: 168 } }
const T_BIND = T_HIT + 1.2    // s from play to when the two c start moving together
const BIND_DUR = 0.8          // s for them to meet
const HADRON_R = 34
const lerp = (a: number, b: number, t: number) => a + (b - a) * t

// the spectator partons inside each proton, from a fixed seed
function partons(seed: number) {
  let s = seed
  const rnd = () => ((s = (s * 16807) % 2147483647) / 2147483647)
  return Array.from({ length: 18 }, () => {
    const v = (rnd() * 2 - 1) * 0.86
    const u = (rnd() * 2 - 1) * Math.sqrt(1 - v * v) * 0.6
    return { x: u * RX, y: v * RY, r: 2 + rnd() * 1.6, ph: rnd() * 6.28 }
  })
}
const SPECTATORS = [partons(11), partons(29)]

const active = useIsSlideActive()
const { $renderContext } = useSlideContext()
const reduced = typeof matchMedia === 'function' && matchMedia('(prefers-reduced-motion: reduce)').matches
// the PDF/PNG export photographs each slide straight away, so it gets the end state
const { isPrintMode } = useNav()
const live = computed(() => !reduced && !isPrintMode.value && ['slide', 'presenter'].includes($renderContext.value))

const clock = ref(0)
const playStart = ref<number | null>(null)
// reactive, so the drawing switches from the still to the animation when the
// slide (built in the background beforehand) becomes the one on show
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
function replay() {
  if (props.play) playStart.value = clock.value
}

// time since the collision started playing: < 0 waiting, large once finished
const tau = computed(() => {
  if (props.settled) return 99
  if (!props.play) return -1
  if (!running.value) return 99
  return clock.value - (playStart.value ?? clock.value)
})

const clamp01 = (x: number) => Math.min(1, Math.max(0, x))
const smooth = (a: number, b: number, x: number) => {
  const s = clamp01((x - a) / (b - a))
  return s * s * (3 - 2 * s)
}

const protons = computed(() => {
  const tt = tau.value
  // they close in and stop partly overlapped; the charm is made at that moment
  const travel = SPEED * Math.min(Math.max(tt, 0), T_HIT)
  const fade = 1 - 0.5 * smooth(T_HIT, T_HIT + 0.8, tt)
  return [-1, 1].map((side, i) => ({
    side,
    x: CX + side * (START - travel),
    opacity: fade,
    spectators: SPECTATORS[i].map(p => ({
      ...p,
      jx: running.value ? 1.4 * Math.sin(clock.value * 3 + p.ph) : 0,
      jy: running.value ? 2 * Math.cos(clock.value * 2.3 + p.ph) : 0,
    })),
  }))
})

// the gluons that will scatter, on each proton's leading side so they meet in
// the overlap: lit as they approach, gone at the collision
const incoming = computed(() => {
  const tt = tau.value
  const glow = smooth(0.3, 0.9, tt)
  const gone = tt >= T_HIT
  return VERTICES[props.mode].flatMap(v => protons.value.map(p => ({
    x: p.x - p.side * STOP, y: CY + v.y, side: p.side, glow, show: !gone,
  })))
})

const bindProgress = computed(() => smooth(T_BIND, T_BIND + BIND_DUR, tau.value))

const vertices = computed(() => {
  const tt = tau.value
  const b = bindProgress.value
  const target = BIND[props.mode]
  let charmIndex = 0
  return VERTICES[props.mode].map((v) => {
    const s = tt - T_HIT - v.delay
    const vy = CY + v.y
    const d = s > 0 ? FLY[props.mode] * (1 - Math.exp(-2.2 * s)) : 0
    return {
      x: CX,
      y: vy,
      flash: s > 0 && s < 0.7 ? { r: 6 + 60 * s, opacity: 1 - s / 0.7 } : null,
      core: s > 0 ? Math.max(0, 1 - s / 0.4) : 0,
      products: s > 0
        ? v.products.map((p) => {
            // where the quark has flown to, then (for c) pulled into the Ξcc
            const ex = CX + p.dx * d, ey = vy + p.dy * d
            if (p.anti) return { ex, ey, x: ex, y: ey, anti: true, opacity: 1 - 0.55 * b }
            const offset = charmIndex++ === 0 ? -12 : 12
            return {
              ex, ey,
              x: lerp(ex, target.x + offset, b),
              y: lerp(ey, target.y - 8, b),
              anti: false,
              opacity: 1,
            }
          })
        : [],
    }
  })
})

const hadron = computed(() => {
  const tt = tau.value
  const grow = smooth(T_BIND + BIND_DUR * 0.6, T_BIND + BIND_DUR + 0.4, tt)
  return {
    ...BIND[props.mode],
    r: HADRON_R * (0.6 + 0.4 * grow),
    opacity: grow,
    // the light (up) quark: shown in the bound state, not where it came from
    up: smooth(T_BIND + BIND_DUR * 0.8, T_BIND + BIND_DUR + 0.5, tt),
    label: smooth(T_BIND + BIND_DUR + 0.2, T_BIND + BIND_DUR + 0.7, tt),
  }
})

const processIn = computed(() => smooth(T_HIT + 0.7, T_HIT + 1.4, tau.value))
</script>

<template>
  <svg class="parton-collision" :viewBox="`0 0 ${W} ${H}`" role="img" @click="replay"
    :aria-label="mode === 'sps'
      ? 'Single parton scattering: two cc-bar pairs from one point of the proton-proton collision'
      : 'Double parton scattering: one cc-bar pair from each of two separate points'">
    <defs>
      <radialGradient :id="`${uid}-proton`" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stop-color="var(--pc-proton)" stop-opacity="0.38" />
        <stop offset="100%" stop-color="var(--pc-proton)" stop-opacity="0.12" />
      </radialGradient>
      <filter :id="`${uid}-blur`" x="-100%" y="-100%" width="300%" height="300%">
        <feGaussianBlur stdDeviation="5" />
      </filter>
    </defs>

    <line :x1="20" :y1="CY" :x2="W - 20" :y2="CY" class="beam" />

    <g v-for="p in protons" :key="p.side" :opacity="p.opacity">
      <ellipse :cx="p.x" :cy="CY" :rx="RX" :ry="RY" :fill="`url(#${uid}-proton)`" class="pancake" />
      <circle v-for="(s, i) in p.spectators" :key="i" :cx="p.x + s.x + s.jx" :cy="CY + s.y + s.jy" :r="s.r" class="spectator" />
      <text :x="p.x" :y="CY + RY + 26" class="proton-label">p</text>
    </g>

    <g v-for="(g, i) in incoming" v-show="g.show" :key="`g${i}`">
      <circle :cx="g.x" :cy="g.y" r="13" class="gluon-glow" :filter="`url(#${uid}-blur)`" :opacity="g.glow" />
      <circle :cx="g.x" :cy="g.y" r="3.5" class="spectator" />
      <circle :cx="g.x" :cy="g.y" :r="3.5 + 2 * g.glow" class="gluon" :opacity="g.glow" />
      <text :x="g.x - g.side * (STOP + RX + 14)" :y="g.y" class="gluon-label" :opacity="g.glow">g</text>
    </g>

    <!-- the Ξcc++ forming around the two charm quarks, behind them -->
    <circle v-if="hadron.opacity > 0" :cx="hadron.x" :cy="hadron.y" :r="hadron.r" class="hadron" :opacity="hadron.opacity" />

    <g v-for="(v, i) in vertices" :key="`v${i}`">
      <circle v-if="v.flash" :cx="v.x" :cy="v.y" :r="v.flash.r" class="flash-ring" :opacity="v.flash.opacity" />
      <circle :cx="v.x" :cy="v.y" r="16" class="flash-core" :filter="`url(#${uid}-blur)`" :opacity="v.core" />

      <g v-for="(q, j) in v.products" :key="`t${j}`" :opacity="q.opacity">
        <line :x1="v.x" :y1="v.y" :x2="q.ex" :y2="q.ey" class="track" />
        <line v-if="!q.anti && (q.x !== q.ex || q.y !== q.ey)" :x1="q.ex" :y1="q.ey" :x2="q.x" :y2="q.y" class="track bind" />
      </g>
      <g v-for="(q, j) in v.products" :key="`q${j}`" :opacity="q.opacity">
        <circle :cx="q.x" :cy="q.y" r="11" :class="q.anti ? 'charm anti' : 'charm'" />
        <text :x="q.x" :y="q.y" :class="q.anti ? 'charm-name anti' : 'charm-name'">{{ q.anti ? 'c̄' : 'c' }}</text>
      </g>
      <circle v-if="v.products.length" :cx="v.x" :cy="v.y" r="3.5" class="vertex" />
    </g>

    <g v-if="hadron.up > 0" :opacity="hadron.up">
      <circle :cx="hadron.x" :cy="hadron.y + 14" r="11" class="up" />
      <text :x="hadron.x" :y="hadron.y + 14" class="charm-name">u</text>
    </g>

    <text :x="hadron.x + HADRON_R + 10" :y="hadron.y" class="hadron-name" :opacity="hadron.label">
      Ξ<tspan class="hadron-sub" dy="9">cc</tspan><tspan class="hadron-sup" dx="-22" dy="-24">++</tspan>
    </text>

    <text :x="CX" :y="H - 14" class="process" :opacity="processIn">{{ PROCESS[mode] }}</text>
  </svg>
</template>

<style scoped>
.parton-collision {
  width: 100%;
  height: 100%;
  overflow: visible;
  cursor: pointer;
  --pc-proton: var(--pc-proton-dark, var(--slidev-theme-primary, #3333b3));
  --pc-charm: #e0662b;
  --pc-gluon: #d9a21b;
}

.beam {
  stroke: currentColor;
  stroke-opacity: 0.2;
  stroke-dasharray: 4 6;
}

.pancake {
  stroke: var(--pc-proton);
  stroke-opacity: 0.6;
  stroke-width: 1.2;
}

.spectator {
  fill: var(--pc-proton);
  opacity: 0.7;
}

.proton-label,
.gluon-label,
.process {
  fill: currentColor;
  text-anchor: middle;
  dominant-baseline: central;
  font-style: italic;
}

.proton-label {
  font-size: 32px;
  opacity: 0.6;
}

.gluon {
  fill: var(--pc-gluon);
}

.gluon-glow {
  fill: var(--pc-gluon);
}

.gluon-label {
  fill: var(--pc-gluon);
  font-size: 17px;
}

.flash-ring {
  fill: none;
  stroke: var(--pc-gluon);
  stroke-width: 2.5;
}

.flash-core {
  fill: var(--pc-gluon);
}

.vertex {
  fill: currentColor;
}

.track {
  stroke: var(--pc-charm);
  stroke-width: 2;
  stroke-opacity: 0.55;
}

.charm {
  fill: var(--pc-charm);
  stroke: var(--pc-charm);
  stroke-width: 2;
}

/* the theme's blue is too dark on the dark background; antiquarks are hollow */
:global(html.dark) {
  --pc-proton-dark: #8f8ff2;
  --pc-anti-fill: #222;
}

.charm.anti {
  fill: var(--pc-anti-fill, #fff);
}

.charm-name {
  fill: #fff;
  font-size: 15px;
  font-style: italic;
  text-anchor: middle;
  dominant-baseline: central;
  pointer-events: none;
}

.charm-name.anti {
  fill: var(--pc-charm);
}

.process {
  font-size: 36px;
  fill-opacity: 0.8;
}

/* same blue as the up quark in XiccBaryon.vue */
.up {
  fill: #2f5fd6;
  stroke: #1f3f94;
  stroke-width: 2;
}

.track.bind {
  stroke-dasharray: 4 4;
}

/* same look as the Ξcc++ in XiccBaryon.vue */
.hadron {
  fill: #add8e6;
  fill-opacity: 0.45;
  stroke: #262686;
  stroke-width: 2.5;
}

:global(html.dark) .hadron {
  fill: #36607a;
  stroke: #8f8ff2;
}

.hadron-name {
  fill: currentColor;
  font-size: 40px;
  font-family: 'KaTeX_Main', serif;
  text-anchor: start;
  dominant-baseline: central;
}

.hadron-sub,
.hadron-sup {
  font-size: 24px;
  font-style: italic;
  font-family: 'KaTeX_Math', serif;
}
</style>
