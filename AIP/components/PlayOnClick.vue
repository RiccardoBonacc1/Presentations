<script setup lang="ts">
import { onMounted, ref, watch } from 'vue'
import { useIsSlideActive } from '@slidev/client'

// Wraps a <video> and plays it when `play` turns true, e.g.
//   <PlayOnClick :play="$clicks >= 1"><video src="./images/clip.webm" muted /></PlayOnClick>
// Going back before that click rewinds it to the start; leaving the slide pauses it
// (coming back carries on from where it was). The <video> stays in the slide's own
// markdown so the file is bundled into the built site.

const props = defineProps({
  play: { type: Boolean, default: false },
})

const root = ref<HTMLElement>()
const active = useIsSlideActive()

function sync() {
  const video = root.value?.querySelector('video')
  if (!video) return
  if (props.play && active.value) {
    video.play().catch(() => {})
  }
  else {
    video.pause()
    if (!props.play) video.currentTime = 0
  }
}

watch([() => props.play, active], sync)
onMounted(sync)
</script>

<template>
  <div ref="root">
    <slot />
  </div>
</template>
