<script setup lang="ts">
import { computed } from 'vue'
import katex from 'katex'

// A sketch (not to scale) of the decay chain for one mode. The Ξcc++ is made at
// the PV, flies a short way and decays at a displaced vertex into a singly
// charmed baryon plus the "bachelor" K/π tracks; the charmed baryon flies on and
// decays to pK−π+ at a second vertex. Dashed lines are particles that decay
// before reaching the detector, solid lines the tracks LHCb sees; each is
// coloured by its parent. The Ξc+ lives about twice as long as the Λc+, so its
// flight is drawn longer.

const props = defineProps({
  mode: { type: String as () => 'lc' | 'xic', default: 'lc' },
})

const W = 400, H = 110
const PV = { x: 22, y: 72 }
const SV1 = { x: 120, y: 52 }

type End = { x: number, y: number, tex: string }
const MODES: Record<'lc' | 'xic', { charm: string, sv2: { x: number, y: number }, label: { x: number, y: number }, bachelors: End[] }> = {
  lc: {
    charm: '\\Lambda_c^{+}',
    sv2: { x: 200, y: 70 },
    label: { x: 183, y: 87 },
    bachelors: [
      { x: 232, y: 12, tex: 'K^-' },
      { x: 262, y: 32, tex: '\\pi^+' },
      { x: 127, y: 104, tex: '\\pi^+' },
    ],
  },
  xic: {
    charm: '\\Xi_c^{+}',
    sv2: { x: 236, y: 76 },
    label: { x: 182, y: 86 },
    bachelors: [
      { x: 250, y: 18, tex: '\\pi^+' },
    ],
  },
}

const m = computed(() => MODES[props.mode])
// the charmed baryon's daughters, the same fan for both modes
const daughters = computed<End[]>(() => {
  const { x, y } = m.value.sv2
  return [
    { x: x + 120, y: y - 26, tex: 'p' },
    { x: x + 124, y: y + 4, tex: 'K^-' },
    { x: x + 104, y: y + 32, tex: '\\pi^+' },
  ]
})

const tex = (s: string) => katex.renderToString(s, { throwOnError: false })
</script>

<template>
  <svg class="decay-topology" :viewBox="`0 0 ${W} ${H}`" role="img"
    :aria-label="mode === 'lc'
      ? 'Decay chain: Xi_cc++ from the PV decays to Lambda_c+ K- pi+ pi+, and the Lambda_c+ to p K- pi+'
      : 'Decay chain: Xi_cc++ from the PV decays to Xi_c+ pi+, and the Xi_c+ to p K- pi+'">
    <!-- the rest of the pp collision, faint -->
    <line :x1="PV.x" :y1="PV.y" x2="0" y2="52" class="prompt" />
    <line :x1="PV.x" :y1="PV.y" x2="-2" y2="88" class="prompt" />

    <!-- tracks the detector sees, coloured by their parent -->
    <line v-for="(t, i) in m.bachelors" :key="`b${i}`" :x1="SV1.x" :y1="SV1.y" :x2="t.x" :y2="t.y" class="track xicc" />
    <line v-for="(t, i) in daughters" :key="`d${i}`" :x1="m.sv2.x" :y1="m.sv2.y" :x2="t.x" :y2="t.y" class="track charm" />

    <!-- flights of the particles that decay first -->
    <line :x1="PV.x" :y1="PV.y" :x2="SV1.x" :y2="SV1.y" class="flight xicc" />
    <line :x1="SV1.x" :y1="SV1.y" :x2="m.sv2.x" :y2="m.sv2.y" class="flight charm" />

    <circle :cx="PV.x" :cy="PV.y" r="5" class="vertex" />
    <circle :cx="SV1.x" :cy="SV1.y" r="3.5" class="vertex" />
    <circle :cx="m.sv2.x" :cy="m.sv2.y" r="3.5" class="vertex" />

    <!-- labels -->
    <foreignObject :x="PV.x - 30" :y="PV.y + 6" width="60" height="26">
      <div class="label center">PV</div>
    </foreignObject>
    <foreignObject x="26" y="22" width="80" height="30">
      <div class="label center xicc" v-html="tex('\\Xi_{cc}^{++}')" />
    </foreignObject>
    <foreignObject :x="m.label.x - 40" :y="m.label.y - 13" width="80" height="30">
      <div class="label center charm" v-html="tex(m.charm)" />
    </foreignObject>
    <foreignObject v-for="(t, i) in [...m.bachelors, ...daughters]" :key="`l${i}`"
      :x="t.x + 3" :y="t.y - 14" width="50" height="28">
      <div class="label" v-html="tex(t.tex)" />
    </foreignObject>
  </svg>
</template>

<style scoped>
.decay-topology {
  width: 100%;
  height: 100%;
  overflow: visible;
  /* same blue as the up quark / DPS, same orange as the charm quarks elsewhere */
  --dt-xicc: #2f5fd6;
  --dt-charm: #e0662b;
}

.track {
  stroke-width: 2.2;
  stroke-linecap: round;
}
.flight {
  stroke-width: 2.8;
  stroke-dasharray: 6 4;
}
.track.xicc, .flight.xicc { stroke: var(--dt-xicc); }
.track.charm, .flight.charm { stroke: var(--dt-charm); }

.prompt {
  stroke: currentColor;
  stroke-opacity: 0.25;
  stroke-width: 1.8;
}

.vertex {
  fill: currentColor;
}

.label {
  font-size: 17px;
  line-height: 28px;
  white-space: nowrap;
}
.label.center { text-align: center; line-height: 26px; }
.label.xicc { color: var(--dt-xicc); }
.label.charm { color: var(--dt-charm); }
</style>
