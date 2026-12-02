<script setup lang="ts">
import { computed } from 'vue'
import katex from 'katex'

// A sketch (no numbers) of how Ξcc++ production scales with the number of
// parton-parton interactions: `sps` ∝ N_MPI (a straight line), `dps` ∝
// N_MPI(N_MPI − 1) (zero at one interaction, then rising quadratically).
// Drawn complete; fade it in from the slide (e.g. with v-click).

const props = defineProps({
  mode: { type: String as () => 'sps' | 'dps', default: 'sps' },
})

const W = 300, H = 150
const X0 = 46, X1 = 270     // x-axis span (N_MPI from 0 to N_MAX)
const Y0 = 128, Y1 = 22     // y-axis span (σ from 0 to the top of the curve)
const N_MAX = 6

const f = { sps: (n: number) => n, dps: (n: number) => Math.max(0, n * (n - 1)) }

const curve = computed(() => {
  const fn = f[props.mode]
  const top = fn(N_MAX)
  const n0 = props.mode === 'dps' ? 1 : 0
  let d = ''
  for (let i = 0; i <= 48; i++) {
    const n = n0 + (N_MAX - n0) * (i / 48)
    const x = X0 + (X1 - X0) * (n / N_MAX)
    const y = Y0 - (Y0 - Y1) * (fn(n) / top)
    d += `${i ? 'L' : 'M'}${x.toFixed(1)},${y.toFixed(1)}`
  }
  return d
})

const tex = (s: string) => katex.renderToString(s, { throwOnError: false })
const yLabel = computed(() => tex(`\\sigma(\\Xi_{cc}^{++})_{${props.mode === 'sps' ? 'SPS' : 'DPS'}}`))
const xLabel = tex('N_\\text{MPI}')
const trendLabel = computed(() => tex(props.mode === 'sps'
  ? '\\propto N_\\text{MPI}'
  : '\\propto N_\\text{MPI}(N_\\text{MPI}-1)'))
</script>

<template>
  <svg class="mpi-trend" :class="mode" :viewBox="`0 0 ${W} ${H}`" role="img"
    :aria-label="mode === 'sps'
      ? 'Sketch: Xi_cc++ cross-section rising linearly with the number of parton interactions'
      : 'Sketch: Xi_cc++ cross-section rising quadratically with the number of parton interactions'">
    <!-- axes, with arrowheads -->
    <g>
    <path :d="`M${X0},${Y0}L${X1 + 18},${Y0}`" class="axis" />
    <path :d="`M${X1 + 18},${Y0}l-8,-4v8z`" class="axis-head" />
    <path :d="`M${X0},${Y0}L${X0},${Y1 - 16}`" class="axis" />
    <path :d="`M${X0},${Y1 - 16}l-4,8h8z`" class="axis-head" />

    <foreignObject :x="X1 - 30" :y="Y0 + 2" width="70" height="22">
      <div class="label" v-html="xLabel" />
    </foreignObject>
    <foreignObject x="0" :y="Y1 - 40" width="160" height="26">
      <div class="label" v-html="yLabel" />
    </foreignObject>
    </g>

    <path :d="curve" class="curve" />

    <foreignObject :x="mode === 'sps' ? X1 - 118 : X0 + 14" :y="Y1 - 6" width="220" height="24">
      <div class="label trend" v-html="trendLabel" />
    </foreignObject>
  </svg>
</template>

<style scoped>
.mpi-trend {
  width: 100%;
  height: 100%;
  overflow: visible;
  /* same colours as the charm lines of FeynmanDiagram.vue (DPS uses the second scattering's blue) */
  --mt-sps: #d9362b;
  --mt-dps: #2f5fd6;
}
.mpi-trend.sps { --mt: var(--mt-sps); }
.mpi-trend.dps { --mt: var(--mt-dps); }

.axis {
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
}
.axis-head {
  fill: currentColor;
}

.curve {
  fill: none;
  stroke: var(--mt);
  stroke-width: 3;
  stroke-linecap: round;
}

.label {
  font-size: 15px;
  line-height: 1;
  white-space: nowrap;
}
.label.trend {
  color: var(--mt);
  font-size: 16px;
}
</style>
