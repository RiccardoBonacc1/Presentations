<script setup lang="ts">
// Sketch of the Ξcc++ baryon: two charm quarks and one up quark inside the hadron.
// Charm uses the same red as the charm lines in FeynmanDiagram.vue.
const quarks = [
  { x: 72, y: 82, label: 'c', cls: 'charm' },
  { x: 128, y: 82, label: 'c', cls: 'charm' },
  { x: 100, y: 130, label: 'u', cls: 'up' },
]
</script>

<template>
  <svg class="xicc" viewBox="0 0 200 232" role="img" aria-label="Xi_cc++ baryon: two charm quarks and one up quark">
    <circle cx="100" cy="100" r="92" class="hadron" />
    <g v-for="(q, i) in quarks" :key="i">
      <circle :cx="q.x" :cy="q.y" r="25" :class="['quark', q.cls]" />
      <text :x="q.x" :y="q.y" class="qlabel">{{ q.label }}</text>
    </g>
    <text x="100" y="222" class="name">
      Ξ<tspan class="sub" dy="7">cc</tspan><tspan class="sup" dx="-17" dy="-19">++</tspan>
    </text>
  </svg>
</template>

<style scoped>
.xicc {
  width: 100%;
  height: auto;
  overflow: visible;
}
.hadron {
  fill: #add8e6;
  fill-opacity: 0.35;
  stroke: #262686;
  stroke-width: 2.5;
}
.quark {
  stroke-width: 2;
}
.charm {
  fill: #d9362b;
  stroke: #9e231b;
}
.up {
  fill: #2f5fd6;
  stroke: #1f3f94;
}
.qlabel {
  fill: white;
  font-size: 28px;
  font-style: italic;
  font-family: 'KaTeX_Math', serif;
  text-anchor: middle;
  dominant-baseline: central;
}
.name {
  fill: currentColor;
  font-size: 30px;
  font-family: 'KaTeX_Main', serif;
  text-anchor: middle;
}
.sub, .sup {
  font-size: 18px;
  font-style: italic;
  font-family: 'KaTeX_Math', serif;
}
</style>
