<script setup lang="ts">
// Slidev's built-in `image-right` layout, unchanged, plus the Monash + LHCb logos.
import Base from '@slidev/client/layouts/image-right.vue'
import HeaderLogos from '../components/HeaderLogos.vue'

defineOptions({ inheritAttrs: false })
</script>

<template>
  <Base v-bind="$attrs">
    <template v-for="(_, slotName) in $slots" #[slotName]="scope">
      <slot :name="slotName" v-bind="scope ?? {}" />
    </template>
  </Base>
  <HeaderLogos />
</template>
