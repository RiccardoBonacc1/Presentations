<!-- Monash + LHCb logos at the right end of the title bar. Added to every slide by
     the wrapper layouts in layouts/, so they move with the slide in transitions. -->
<template>
  <div class="aip-header-badges">
    <img src="/images/Monash_Black_RGB.png" alt="Monash University" class="monash" />
    <img src="/images/Lhcb-logo-new.svg" alt="LHCb" class="lhcb" />
  </div>
</template>

<style scoped>
.aip-header-badges {
  position: absolute;
  top: 48px;
  right: 14px;
  z-index: 20;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 4px 10px;
  background: white;
  border-radius: 6px;
  pointer-events: none;
}
.monash { height: 26px; }
.lhcb { height: 34px; }
</style>
