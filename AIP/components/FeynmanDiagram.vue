<script setup lang="ts">
import { computed } from 'vue'

// Leading-order diagrams for charm in a proton–proton collision.
// cc̄cc̄: `sps`: gg → cc̄ by charm exchange, with a gluon off the c̄ splitting
// into a second cc̄. `dps`: two independent gg → cc̄, one gluon of each from
// each proton (red and blue).
// cc̄ production mechanisms: `pair` (pair creation, gg → cc̄), `excitation`
// (flavour excitation, cg → cg with the c̄ left in the proton remnant) and
// `splitting` (gluon splitting, gg → gg with an outgoing g → cc̄).
// Lines draw themselves in when `show` turns true.

type Mode = 'sps' | 'dps' | 'pair' | 'excitation' | 'splitting'

const props = defineProps({
  mode: { type: String as () => Mode, default: 'sps' },
  show: { type: Boolean, default: true },
})

type Pt = [number, number]
type Line = { kind: 'gluon' | 'quark', from: Pt, to: Pt, colour: string, stage: number }
type Label = { at: Pt, text: string, colour: string }

const W = 520, H = 300
const BLOBS: Pt[] = [[150, 82], [150, 218]]
const BRX = 34, BRY = 54

const DIAGRAMS: Record<Mode, { lines: Line[], labels: Label[], aria: string }> = {
  sps: {
    lines: [
      { kind: 'gluon', from: [184, 82], to: [330, 92], colour: 'a', stage: 1 },
      { kind: 'gluon', from: [181, 200], to: [330, 150], colour: 'a', stage: 1 },
      { kind: 'quark', from: [330, 150], to: [330, 92], colour: 'a', stage: 2 },
      { kind: 'quark', from: [330, 92], to: [470, 66], colour: 'a', stage: 2 },
      { kind: 'quark', from: [470, 176], to: [330, 150], colour: 'a', stage: 2 },
      { kind: 'gluon', from: [372, 158], to: [420, 246], colour: 'n', stage: 3 },
      { kind: 'quark', from: [420, 246], to: [480, 222], colour: 'n', stage: 3 },
      { kind: 'quark', from: [480, 274], to: [420, 246], colour: 'n', stage: 3 },
    ],
    labels: [
      { at: [490, 66], text: 'c', colour: 'a' },
      { at: [490, 178], text: 'c̄', colour: 'a' },
      { at: [500, 222], text: 'c', colour: 'n' },
      { at: [500, 276], text: 'c̄', colour: 'n' },
    ],
    aria: 'Feynman diagram, single parton scattering: gg to c c-bar by charm exchange, and a gluon from the c-bar splitting into a second c c-bar',
  },
  dps: {
    lines: [
      { kind: 'gluon', from: [182, 64], to: [330, 58], colour: 'a', stage: 1 },
      { kind: 'gluon', from: [172, 124], to: [330, 186], colour: 'b', stage: 1 },
      { kind: 'gluon', from: [172, 176], to: [330, 114], colour: 'a', stage: 1 },
      { kind: 'gluon', from: [182, 236], to: [330, 242], colour: 'b', stage: 1 },
      { kind: 'quark', from: [330, 114], to: [330, 58], colour: 'a', stage: 2 },
      { kind: 'quark', from: [330, 58], to: [470, 40], colour: 'a', stage: 2 },
      { kind: 'quark', from: [470, 132], to: [330, 114], colour: 'a', stage: 2 },
      { kind: 'quark', from: [330, 242], to: [330, 186], colour: 'b', stage: 2 },
      { kind: 'quark', from: [330, 186], to: [470, 168], colour: 'b', stage: 2 },
      { kind: 'quark', from: [470, 260], to: [330, 242], colour: 'b', stage: 2 },
    ],
    labels: [
      { at: [490, 40], text: 'c', colour: 'a' },
      { at: [490, 134], text: 'c̄', colour: 'a' },
      { at: [490, 168], text: 'c', colour: 'b' },
      { at: [490, 262], text: 'c̄', colour: 'b' },
    ],
    aria: 'Feynman diagram, double parton scattering: two independent gg to c c-bar, one gluon of each from each proton',
  },
  pair: {
    lines: [
      { kind: 'gluon', from: [184, 82], to: [330, 102], colour: 'a', stage: 1 },
      { kind: 'gluon', from: [182, 204], to: [330, 172], colour: 'a', stage: 1 },
      { kind: 'quark', from: [330, 172], to: [330, 102], colour: 'a', stage: 2 },
      { kind: 'quark', from: [330, 102], to: [470, 80], colour: 'a', stage: 2 },
      { kind: 'quark', from: [470, 196], to: [330, 172], colour: 'a', stage: 2 },
    ],
    labels: [
      { at: [490, 80], text: 'c', colour: 'a' },
      { at: [490, 198], text: 'c̄', colour: 'a' },
    ],
    aria: 'Feynman diagram, pair creation: two gluons, one from each proton, make a c c-bar pair by charm exchange',
  },
  excitation: {
    lines: [
      { kind: 'gluon', from: [184, 82], to: [330, 102], colour: 'a', stage: 1 },
      { kind: 'quark', from: [183, 204], to: [330, 172], colour: 'a', stage: 1 },
      { kind: 'quark', from: [330, 172], to: [330, 102], colour: 'a', stage: 2 },
      { kind: 'quark', from: [330, 102], to: [470, 80], colour: 'a', stage: 2 },
      { kind: 'gluon', from: [330, 172], to: [470, 192], colour: 'a', stage: 2 },
      { kind: 'quark', from: [480, 240], to: [181, 240], colour: 'n', stage: 3 },
    ],
    labels: [
      { at: [490, 80], text: 'c', colour: 'a' },
      { at: [495, 240], text: 'c̄', colour: 'n' },
    ],
    aria: 'Feynman diagram, flavour excitation: a charm quark from one proton scatters off a gluon from the other; its c-bar partner leaves with the proton remnant',
  },
  splitting: {
    lines: [
      { kind: 'gluon', from: [184, 82], to: [330, 102], colour: 'a', stage: 1 },
      { kind: 'gluon', from: [182, 204], to: [330, 172], colour: 'a', stage: 1 },
      { kind: 'gluon', from: [330, 172], to: [330, 102], colour: 'a', stage: 2 },
      { kind: 'gluon', from: [330, 102], to: [410, 82], colour: 'a', stage: 2 },
      { kind: 'gluon', from: [330, 172], to: [480, 192], colour: 'a', stage: 2 },
      { kind: 'quark', from: [410, 82], to: [475, 56], colour: 'a', stage: 3 },
      { kind: 'quark', from: [475, 112], to: [410, 82], colour: 'a', stage: 3 },
    ],
    labels: [
      { at: [492, 54], text: 'c', colour: 'a' },
      { at: [492, 114], text: 'c̄', colour: 'a' },
    ],
    aria: 'Feynman diagram, gluon splitting: gluon–gluon scattering, with one outgoing gluon splitting into a c c-bar pair',
  },
}

// a curly gluon line: a trochoid along the segment, a whole number of loops
function gluon([x0, y0]: Pt, [x1, y1]: Pt) {
  const dx = x1 - x0, dy = y1 - y0
  const L = Math.hypot(dx, dy)
  const ux = dx / L, uy = dy / L
  const turns = Math.max(4, Math.round(L / 15))
  const N = turns * 16
  const amp = 7, back = 6
  let d = ''
  for (let i = 0; i <= N; i++) {
    const s = i / N
    const th = 2 * Math.PI * turns * s
    const along = s * L - back * Math.sin(th)
    const perp = amp * (1 - Math.cos(th))
    d += `${i ? 'L' : 'M'}${(x0 + ux * along + uy * perp).toFixed(1)},${(y0 + uy * along - ux * perp).toFixed(1)}`
  }
  return d
}

// a fermion-flow arrowhead at the middle of a quark line
function arrow([x0, y0]: Pt, [x1, y1]: Pt, size = 8) {
  const mx = (x0 + x1) / 2, my = (y0 + y1) / 2
  const L = Math.hypot(x1 - x0, y1 - y0)
  const ux = (x1 - x0) / L, uy = (y1 - y0) / L
  const tip = [mx + ux * size, my + uy * size]
  const l = [mx - ux * size - uy * size * 0.55, my - uy * size + ux * size * 0.55]
  const r = [mx - ux * size + uy * size * 0.55, my - uy * size - ux * size * 0.55]
  return `M${tip.join(',')}L${l.join(',')}L${r.join(',')}Z`
}

const diagram = computed(() => {
  const { lines, labels } = DIAGRAMS[props.mode]
  return {
    lines: lines.map(l => ({
      ...l,
      d: l.kind === 'gluon' ? gluon(l.from, l.to) : `M${l.from.join(',')}L${l.to.join(',')}`,
      head: l.kind === 'quark' ? arrow(l.from, l.to) : '',
    })),
    labels,
  }
})

const incoming = BLOBS.map(([, y]) => ({ d: `M30,${y}L${150 - BRX},${y}`, head: arrow([30, y], [150 - BRX, y], 9), y }))
</script>

<template>
  <svg class="feynman" :class="{ on: show }" :viewBox="`0 0 ${W} ${H}`" role="img" :aria-label="DIAGRAMS[mode].aria">
    <g v-for="(p, i) in incoming" :key="`p${i}`" class="neutral">
      <path :d="p.d" class="line" />
      <path :d="p.head" class="head" />
      <text :x="14" :y="p.y" class="label">p</text>
    </g>

    <g v-for="(l, i) in diagram.lines" :key="i" :class="[`col-${l.colour}`, `stage-${l.stage}`]">
      <path :d="l.d" class="line draw" pathLength="1" />
      <path v-if="l.head" :d="l.head" class="head pop" />
    </g>

    <ellipse v-for="([x, y], i) in BLOBS" :key="`b${i}`" :cx="x" :cy="y" :rx="BRX" :ry="BRY" class="blob" />

    <text v-for="(t, i) in diagram.labels" :key="`l${i}`" :x="t.at[0]" :y="t.at[1]" :class="['label', 'pop', 'stage-4', `col-${t.colour}`]">{{ t.text }}</text>
  </svg>
</template>

<style scoped>
.feynman {
  width: 100%;
  height: 100%;
  overflow: visible;
  --fd-a: #d9362b;
  --fd-b: #2f5fd6;
  --fd-blob: #add8e6;
}

/* lighter lines and a deeper blob on the dark background */
:global(html.dark) {
  --fd-a-dark: #ff6b5e;
  --fd-b-dark: #7b9cff;
  --fd-blob-dark: #36607a;
}

.col-a { color: var(--fd-a-dark, var(--fd-a)); }
.col-b { color: var(--fd-b-dark, var(--fd-b)); }

.line {
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linejoin: round;
}

.head {
  fill: currentColor;
}

.blob {
  fill: var(--fd-blob-dark, var(--fd-blob));
  stroke: currentColor;
  stroke-width: 1.5;
}

.label {
  fill: currentColor;
  font-size: 30px;
  font-style: italic;
  text-anchor: middle;
  dominant-baseline: central;
}

/* draw-in: gluons, then the charm lines, then the second process, then labels */
.draw {
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 0.7s ease-out;
}

.pop {
  opacity: 0;
  transition: opacity 0.3s ease-out;
}

.on .draw { stroke-dashoffset: 0; }
.on .pop { opacity: 1; }

.on .stage-1 .pop { transition-delay: 0.6s; }
.on .stage-2 .draw { transition-delay: 0.6s; }
.on .stage-2 .pop { transition-delay: 1.2s; }
.on .stage-3 .draw { transition-delay: 1.1s; }
.on .stage-3 .pop { transition-delay: 1.7s; }
.on .stage-4 { transition-delay: 1.7s; }

@media (prefers-reduced-motion: reduce) {
  .draw, .pop { transition: none !important; }
}
</style>
