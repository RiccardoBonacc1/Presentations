<script setup lang="ts">
import { computed, onUnmounted, ref, watch } from 'vue'
import { useIsSlideActive, useNav, useSlideContext } from '@slidev/client'

// The SU(4) spin-1/2 baryon 20-plet as three stacked charm layers: the light
// octet (C = 0), the singly-charmed states (C = 1) and the doubly-charmed
// triangle (C = 2). Each state sits at (I3, Y = S - C/3) in its layer, so the
// layers are centred over each other. The stack turns slowly about the charm
// axis. `step` drives the story of the doubly-charmed (C = 2) layer: 0 shows the
// whole multiplet; 1 lifts the C = 2 layer, dims the rest and lights the Ξcc⁺⁺
// (2017); 2 lights the Ξcc⁺; 3 lights the Ωcc⁺, fills the triangle and marks the
// ground-state family as complete. A lit state shows its quarks and its paper.

const props = defineProps({
  step: { type: Number, default: 0 },
})

// obs: the observation paper and date; `side` puts it to the right of the state
// (for the state at the back, where below would run into the states in front)
type Obs = { arxiv: string, date: string, side?: boolean }
// at: the step on which a C = 2 state lights up (its discovery, in order)
type State = { name: string, sub?: string, sup: string, alt?: string, i3: number, s: number, q?: string, obs?: Obs, at?: number }

// alt: a second state at the same weight (Λ with Σ⁰, Λc⁺ with Σc⁺, Ξc′ with Ξc)
const LAYERS: { c: number, states: State[] }[] = [
  {
    c: 0,
    states: [
      { name: 'n', sup: '', i3: -0.5, s: 0 },
      { name: 'p', sup: '', i3: 0.5, s: 0 },
      { name: 'Σ', sup: '−', i3: -1, s: -1 },
      { name: 'Σ', sup: '0', alt: 'Λ', i3: 0, s: -1 },
      { name: 'Σ', sup: '+', i3: 1, s: -1 },
      { name: 'Ξ', sup: '−', i3: -0.5, s: -2 },
      { name: 'Ξ', sup: '0', i3: 0.5, s: -2 },
    ],
  },
  {
    c: 1,
    states: [
      { name: 'Σ', sub: 'c', sup: '0', i3: -1, s: 0 },
      { name: 'Σ', sub: 'c', sup: '+', alt: 'Λ', i3: 0, s: 0 },
      { name: 'Σ', sub: 'c', sup: '++', i3: 1, s: 0 },
      { name: 'Ξ', sub: 'c', sup: '0', alt: 'Ξ′', i3: -0.5, s: -1 },
      { name: 'Ξ', sub: 'c', sup: '+', alt: 'Ξ′', i3: 0.5, s: -1 },
      { name: 'Ω', sub: 'c', sup: '0', i3: 0, s: -2 },
    ],
  },
  {
    c: 2,
    states: [
      { name: 'Ξ', sub: 'cc', sup: '+', i3: -0.5, s: 0, q: 'ccd', at: 2, obs: { arxiv: '2603.28456', date: '30 May 2026' } },
      { name: 'Ξ', sub: 'cc', sup: '++', i3: 0.5, s: 0, q: 'ccu', at: 1, obs: { arxiv: '1707.01621', date: 'Jul 2017' } },
      { name: 'Ω', sub: 'cc', sup: '+', i3: 0, s: -1, q: 'ccs', at: 3, obs: { arxiv: '2609.21921', date: '18 Sep 2026', side: true } },
    ],
  },
]

// the outline of each layer, as indices into its states, in order round the edge
const OUTLINES = [
  [0, 1, 4, 6, 5, 2],
  [0, 2, 4, 5, 3],
  [0, 1, 2],
]

const W = 560, H = 470
const U = 140          // one unit of I3, in viewBox units
const LIFT = 130       // height of one unit of charm
const PITCH = 0.42     // camera looks down onto the layers
const FOCAL = 1400

const active = useIsSlideActive()
const { $renderContext } = useSlideContext()
const reduced = typeof matchMedia === 'function' && matchMedia('(prefers-reduced-motion: reduce)').matches
// the PDF/PNG export photographs each slide straight away, so it gets the end state
const { isPrintMode } = useNav()
const live = computed(() => !reduced && !isPrintMode.value && ['slide', 'presenter'].includes($renderContext.value))

const t = ref(live.value ? 0 : 6)
let raf = 0, t0 = 0
function frame(now: number) {
  raf = requestAnimationFrame(frame)
  if (!t0) t0 = now
  t.value = (now - t0) / 1000
}
function stop() {
  if (raf) cancelAnimationFrame(raf)
  raf = 0
}
watch([active, live], ([a, l]) => {
  stop()
  if (a && l) { t0 = 0; t.value = 0; raf = requestAnimationFrame(frame) }
  else t.value = 6
}, { immediate: true })
onUnmounted(stop)

// everything step-driven eases towards its target rather than jumping:
// hl lifts the C = 2 layer, on[i] lights its i-th state, done fills the triangle
const C2 = LAYERS[2].states
const targets = (s: number) => ({
  hl: s >= 1 ? 1 : 0,
  on: C2.map(st => (s >= (st.at ?? 1) ? 1 : 0)),
  done: s >= 3 ? 1 : 0,
})
const init = targets(props.step)
const hl = ref(init.hl)
const on = ref(init.on)
const done = ref(init.done)
let last = 0
watch(t, (now) => {
  const dt = Math.min(0.1, Math.max(0, now - last))
  last = now
  const k = 1 - Math.exp(-dt * 5)
  const g = targets(props.step)
  hl.value += (g.hl - hl.value) * k
  on.value = on.value.map((v, i) => v + (g.on[i] - v) * k)
  done.value += (g.done - done.value) * k
})
watch(() => props.step, (s) => {
  if (!raf) {
    const g = targets(s)
    hl.value = g.hl; on.value = g.on; done.value = g.done
  }
})

const smooth = (a: number, b: number, x: number) => {
  const s = Math.min(1, Math.max(0, (x - a) / (b - a)))
  return s * s * (3 - 2 * s)
}

function project(x: number, up: number, z: number, yaw: number) {
  const xr = x * Math.cos(yaw) + z * Math.sin(yaw)
  const zr = -x * Math.sin(yaw) + z * Math.cos(yaw)
  const yc = up * Math.cos(PITCH) - zr * Math.sin(PITCH)
  const depth = up * Math.sin(PITCH) + zr * Math.cos(PITCH)
  const k = FOCAL / (FOCAL + depth)
  return { x: W / 2 + xr * k, y: H / 2 + 10 - yc * k, depth, k }
}

const scene = computed(() => {
  const s = t.value
  const yaw = -0.32 + 0.22 * Math.sin(0.28 * s)
  return LAYERS.map((layer, li) => {
    // layers rise in one after the other when the slide opens
    const enter = live.value ? smooth(0.15 + 0.35 * li, 0.95 + 0.35 * li, s) : 1
    const lit = li === 2 ? hl.value : 0
    const dim = li === 2 ? 1 : 1 - 0.7 * hl.value
    const up = (layer.c - 1) * LIFT - (1 - enter) * 60 + lit * 30
    const spread = 1 + 0.45 * lit   // the lit layer opens out to make room for its labels
    const nodes = layer.states.map((st) => {
      const z = (st.s - layer.c / 3 + 1) * U * 0.866 * spread
      const p = project(st.i3 * U * spread, up, z, yaw)
      // how lit this state is: only C = 2 states light up, one per step
      const glow = li === 2 ? lit * on.value[layer.states.indexOf(st)] : 0
      // in the lifted layer, states not yet discovered stay faint
      const fade = li === 2 ? 1 - 0.6 * lit * (1 - on.value[layer.states.indexOf(st)]) : 1
      return { ...st, ...p, glow, fade }
    })
    const outline = OUTLINES[li].map(i => `${nodes[i].x.toFixed(1)},${nodes[i].y.toFixed(1)}`).join(' ')
    const axisBase = project(0, up, 0, yaw)
    return { c: layer.c, nodes, outline, opacity: enter * dim, lit, axisBase, fill: li === 2 ? done.value : 0 }
  })
})

// pull a superscript back over the subscript so the two stack, as in Ξ_cc^++
const supBack = (n: State) => (n.sub ? `${-0.52 * n.sub.length}em` : '0')

const axis = computed(() => {
  const yaw = -0.32 + 0.22 * Math.sin(0.28 * t.value)
  const a = project(0, -LIFT * 1.05, 0, yaw), b = project(0, LIFT * 1.1, 0, yaw)
  return { x1: a.x, y1: a.y, x2: b.x, y2: b.y }
})
</script>

<template>
  <svg class="charm-multiplet" :viewBox="`0 0 ${W} ${H}`" role="img"
    aria-label="SU(4) baryon 20-plet in three charm layers; the doubly-charmed layer holds Xi_cc+, Xi_cc++ and Omega_cc+">
    <defs>
      <filter id="cm-glow" x="-50%" y="-50%" width="200%" height="200%">
        <feGaussianBlur stdDeviation="6" />
      </filter>
    </defs>

    <line v-bind="axis" class="charm-axis" />

    <g v-for="layer in scene" :key="layer.c" :class="`layer c${layer.c}`" :opacity="layer.opacity">
      <polygon :points="layer.outline" class="face" :style="{ fillOpacity: 0.07 + 0.25 * layer.fill }" />
      <text :x="Math.min(...layer.nodes.map(n => n.x)) - 34" :y="layer.axisBase.y + 5" class="layer-label">C = {{ layer.c }}</text>

      <g v-for="(n, i) in layer.nodes" :key="i" :opacity="n.fade">
        <circle v-if="n.glow > 0.01" :cx="n.x" :cy="n.y" :r="16 * n.k" class="glow" filter="url(#cm-glow)" :opacity="n.glow" />
        <circle :cx="n.x" :cy="n.y" :r="(6 + 3 * n.glow) * n.k" class="node" />
        <circle v-if="n.alt" :cx="n.x" :cy="n.y" :r="(10 + 3 * layer.lit) * n.k" class="node-ring" />

        <text :x="n.x" :y="n.y - (16 + 6 * layer.lit) * n.k" class="state" :style="{ fontSize: `${(15 + 7 * layer.lit) * n.k}px` }">
          <tspan>{{ n.name }}</tspan><tspan v-if="n.sub" class="sub" baseline-shift="sub">{{ n.sub }}</tspan><tspan class="sup" baseline-shift="super" :dx="supBack(n)">{{ n.sup }}</tspan><template v-if="n.alt"><tspan>, {{ n.alt }}</tspan><tspan v-if="n.sub" class="sub" baseline-shift="sub">{{ n.sub }}</tspan><tspan class="sup" baseline-shift="super" :dx="supBack(n)">{{ n.sup }}</tspan></template>
        </text>

        <text v-if="n.q" :x="n.x" :y="n.y + 30 * n.k" class="quarks" :opacity="n.glow">({{ n.q }})</text>

        <!-- observation paper + date, shown with the quark content -->
        <a v-if="n.obs && n.glow > 0.01" :href="`https://arxiv.org/abs/${n.obs.arxiv}`" target="_blank" :opacity="n.glow">
          <text v-if="n.obs.side" :x="n.x + 34 * n.k" :y="n.y - 14 * n.k" class="obs side">
            <tspan :x="n.x + 34 * n.k">arXiv:{{ n.obs.arxiv }}</tspan>
            <tspan :x="n.x + 34 * n.k" dy="1.2em" class="obs-date">{{ n.obs.date }}</tspan>
          </text>
          <text v-else :x="n.x" :y="n.y + 50 * n.k" class="obs">
            <tspan :x="n.x">arXiv:{{ n.obs.arxiv }}</tspan>
            <tspan :x="n.x" dy="1.2em" class="obs-date">{{ n.obs.date }}</tspan>
          </text>
        </a>
      </g>
    </g>

    <!-- caption at the bottom; the "complete" line takes its place on the last step -->
    <text :x="W / 2" :y="H - 4" class="caption" :opacity="0.6 * (1 - done)">SU(4) baryon 20-plet, J<tspan baseline-shift="super" class="caption-sup">P</tspan> = ½<tspan baseline-shift="super" class="caption-sup">+</tspan></text>
    <text v-if="done > 0.01" :x="W / 2" :y="H - 4" class="complete" :opacity="done">✓ Ground-state family complete</text>
  </svg>
</template>

<style scoped>
.charm-multiplet {
  width: 100%;
  height: 100%;
  overflow: visible;
  --c0: currentColor;
  --c1: var(--cm-c1-dark, var(--slidev-theme-primary, #3333b3));
  --c2: #e0662b;
}

/* the theme's blue is too dark to read on the dark background */
:global(html.dark) {
  --cm-c1-dark: #8f8ff2;
}

.charm-axis {
  stroke: currentColor;
  stroke-opacity: 0.3;
  stroke-width: 1.2;
  stroke-dasharray: 4 5;
}

.layer-label {
  fill: currentColor;
  opacity: 0.55;
  font-size: 15px;
  font-style: italic;
  text-anchor: end;
}

.c0 { color: var(--c0); }
.c1 { color: var(--c1); }
.c2 { color: var(--c2); }

.face {
  fill: currentColor;
  stroke: currentColor;
  stroke-opacity: 0.45;
  stroke-width: 1.2;
}

.node {
  fill: currentColor;
}

.node-ring {
  fill: none;
  stroke: currentColor;
  stroke-width: 1.3;
}

.glow {
  fill: currentColor;
}

.state {
  fill: currentColor;
  text-anchor: middle;
}

.state .sub,
.state .sup {
  font-size: 0.65em;
}

.quarks {
  fill: currentColor;
  text-anchor: middle;
  font-size: 15px;
  font-style: italic;
}

.obs {
  fill: currentColor;
  text-anchor: middle;
  font-size: 15px;
}
.obs.side {
  text-anchor: start;
}
.obs-date {
  font-weight: 700;
}

.caption {
  fill: currentColor;
  text-anchor: middle;
  font-size: 19px;
}
.caption-sup {
  font-size: 0.7em;
}
.complete {
  fill: var(--c2);
  text-anchor: middle;
  font-size: 18px;
  font-weight: 700;
}

.c0 .state,
.c0 .node {
  opacity: 0.75;
}
</style>
