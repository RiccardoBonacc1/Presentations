<script setup lang="ts">
// Slidev's built-in `iframe-right` layout, plus the Monash + LHCb logos.
//
// The live page only starts loading once the slide is on screen. Slidev builds the
// other slides in the background while they're hidden, and a 3D site (like
// explore-lhcb) that starts inside a hidden, zero-size frame never recovers, so it
// needed a page refresh. Once loaded it stays loaded for the rest of the talk.
//
// A live page can't be clicked into a particular view during `npm run export`,
// so a slide can give a screenshot to show instead in the PDF/PNG export only:
//   printImage: /images/velo-view.png      (the file goes in public/images/)
import { computed, ref, watch } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'
import Base from '@slidev/client/layouts/iframe-right.vue'
import ImageRight from '@slidev/client/layouts/image-right.vue'
import HeaderLogos from '../components/HeaderLogos.vue'

defineOptions({ inheritAttrs: false })
const props = defineProps<{ url: string, printImage?: string }>()

const { isPrintMode } = useNav()
const active = useIsSlideActive()
const shown = ref(false)
watch(active, (a) => { if (a) shown.value = true }, { immediate: true })
const src = computed(() => (shown.value ? props.url : 'about:blank'))
</script>

<template>
  <ImageRight v-if="isPrintMode && printImage" v-bind="$attrs" :image="printImage">
    <template v-for="(_, slotName) in $slots" #[slotName]="scope">
      <slot :name="slotName" v-bind="scope ?? {}" />
    </template>
  </ImageRight>
  <Base v-else v-bind="$attrs" :url="src">
    <template v-for="(_, slotName) in $slots" #[slotName]="scope">
      <slot :name="slotName" v-bind="scope ?? {}" />
    </template>
  </Base>
  <HeaderLogos />
</template>
