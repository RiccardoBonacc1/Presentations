---
# Using frankfurt like theme
theme: frankfurt
background: ''
# Turn info line on/off:
infoLine: true
# some information about your slides (markdown enabled)
title: AIP 2026 Presentation
author: Riccardo Bonacci
date: 08/12/2026

# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 15min
---

# Measurement of $\Xi_{cc}^{++}$ production as a function of multiplicity

## **Riccardo Bonacci**, Tom Hadavizadeh

<div class="flex justify-center items-center gap-16 mt-10">
  <img src="./images/Monash_Black_RGB.png" alt="Monash University" class="h-16" />
  <img src="./images/Lhcb-logo-new.svg" alt="LHCb" class="h-20" />
</div>

<!--
[20 seconds]
-->

---
layout: two-cols
layoutClass: gap-16
clicks: 1
---

# What is a $\Xi_{cc}^{++}$? 

<!-- Left side: -->
Doubly-charmed baryon: baryon that contains two charm quarks (e.g. $\Xi_{cc}^{++}$: $ccu$),

<div class="w-[110px] mx-auto my-2">
  <XiccBaryon />
</div>

- The $\Xi_{cc}^{+}$ ($ccd$) and $\Omega_{cc}^{+}$ ($ccs$) are also doubly-charmed,

- Recent observation of $\Omega_{cc}^{+}$ recently in September by LHCb.

- An exciting new possibility to study their production.

::right::

<!-- SU(4) baryon 20-plet. One click lifts the doubly-charmed layer and lights all three
     states with their quarks and papers (step 3 = everything; 1 and 2 would light them one at a time) -->
<div class="mt-[80px] h-[395px]">
  <CharmMultiplet :step="$clicks >= 1 ? 3 : 0" />
</div>

<!--
[30 seconds]:

- Doubly-charmed baryon meaning,

- Other examples,

- Interesting to study their production.
-->

---

# Why $\Xi_{cc}^{++}$ production? 

- Doubly-charmed baryons require at least the production of two $c\bar{c}$ quark pairs,

- $c\bar{c}$ pairs are produced in the pertubative regime of QCD, due to the $c$ quark mass ($m_{c}$ ~ $1.27 \ \text{GeV}$), 

For a proton-proton ($pp$) collision like the ones at LHCb, LO mechanisms for $c\bar{c}$ production:

<div class="grid grid-cols-3 gap-6 mt-2">
<div>
  <div class="h-[105px]"><FeynmanDiagram mode="pair" /></div>
  <p class="text-center !mt-2">(a) Pair creation</p>
</div>
<div>
  <div class="h-[105px]"><FeynmanDiagram mode="excitation" /></div>
  <p class="text-center !mt-2">(b) Flavour excitation</p>
</div>
<div>
  <div class="h-[105px]"><FeynmanDiagram mode="splitting" /></div>
  <p class="text-center !mt-2">(c) Gluon splitting</p>
</div>
</div>

- **Where are the $c\bar{c}$ pairs produced in the $pp$ transverse plane?** 

- **Can't look at the quark level $\Rightarrow$ look at  $\Xi_{cc}^{++}$ production.**

<!--
[60 seconds]

- Require two ccbar pairs,

- Must also be perturbatively produced,

- Common pp to ccbar production mechanisms,

- Where in the transverse plane are these ccbar pairs formed / where do the parton interactions take place,

- Look at Xicc production.
-->

---
layout: two-cols
layoutClass: gap-16 !grid-cols-[1fr_2fr]
clicks: 4
---

#  $\Xi_{cc}^{++}$ Production mechanisms

<!-- All text to the left: -->

We can define two $\Xi_{cc}^{++}$ production mechanisms:

<div v-click.mount="3"> 

- Look at Doubly-charmed baryon production as a function of the number of parton-parton interactions ($N_\text{MPI}$),

- Different Doubly-charmed baryon productions mechanisms will trend with the $N_\text{MPI}$:

$$
\sigma(\Xi_{cc}^{++})_{SPS} \propto N_\text{MPI}
$$

$$
\sigma(\Xi_{cc}^{++})_{DPS} \propto N_\text{MPI}(N_\text{MPI}-1)
$$
</div>




<!-- This animation to the right:
     click 1: SPS collision + diagram; click 2: DPS collision + diagram;
     click 3: the diagrams swap for the sigma vs N_MPI trends; click 4: the question -->
::right::


<div class="grid grid-cols-2 gap-6 mt-[84px]">
<div>
  <h3 class="text-center !mb-0">Single parton scattering</h3>
  <div class="h-[150px]"><PartonCollision mode="sps" :play="$clicks >= 1" /></div>
  <div class="relative h-[175px]">
    <div class="swap" :class="{ gone: $clicks >= 3 }">
      <div class="h-[120px] mt-3"><FeynmanDiagram mode="sps" :show="$clicks >= 1" /></div>
      <p v-click="1" class="opacity-60 italic text-center text-sm !my-1 max-w-[85%] mx-auto">[SPS e.g. Pair creation proceeded by a gluon splitting process]</p>
    </div>
    <div class="swap absolute inset-x-0 top-5 h-[140px]" :class="{ gone: $clicks < 3 }"><MpiTrend mode="sps" /></div>
  </div>
</div>
<div>
  <h3 class="text-center !mb-0">Double parton scattering</h3>
  <div class="h-[150px]"><PartonCollision mode="dps" :play="$clicks >= 2" /></div>
  <div class="relative h-[175px]">
    <div class="swap" :class="{ gone: $clicks >= 3 }">
      <div class="h-[120px] mt-3"><FeynmanDiagram mode="dps" :show="$clicks >= 2" /></div>
      <p v-click="2" class="opacity-60 italic text-center text-sm !my-1 max-w-[85%] mx-auto">[DPS e.g. Two independent pair creation processes]</p>
    </div>
    <div class="swap absolute inset-x-0 top-5 h-[140px]" :class="{ gone: $clicks < 3 }"><MpiTrend mode="dps" /></div>
  </div>
</div>
</div>

<div v-click="4" class="text-center mt-2">

**Which production mechanism dominates $\Xi_{cc}^{++}$ production?**

</div>

<style>
/* the Feynman diagrams fade out as the N_MPI trends fade in, in the same place */
.swap { transition: opacity 0.6s ease; }
.swap.gone { opacity: 0; pointer-events: none; }
</style>

<!--
[150 seconds]

- Define two production mechanisms for a Xicc++,

- SPS: two charms formed from a single interaction from a parton from each proton, which then forms a Xicc++,

- Also have DPS: two charms formed from the interaction of two partons from each proton, which then forms a Xicc++,

- DPS often though of as a negligible contribution, requires charm quarks to be produced close enough. Production scales like the cross section of two independent ccbar cross sections.

- Charm quarks so copiously produced at the LHC, DPS begins to be a non-negligible contribution.

- Distinguish both mechanisms by looking at there production as a function of the number of parton-parton interactions or N_MPI.

- SPS: one iteraction for one Xicc++,

- DPS: two iteractions for one Xicc++.
-->

---
layout: two-cols
layoutClass: gap-16
---

# Ratio measurement vs Multiplicity

<!-- This is the left side: -->

- Measured the $\sigma(\Xi_{c c}^{++})$ relative to a singly-charmed hadron.

$$
\mathrm{R} \equiv \frac{\sigma\left(\Xi_{c c}^{++}\right)_{SPS \ or \ DPS}}{\sigma\left(\text{Singly-charmed hadron}\right)}_{SPS},
$$

- Singly-charmed hadrons ($\Lambda_{c}^{+}$ ($cds$) or $D^{+}$ ($c\bar{d}$)) 

$\rightarrow$ needs 1 $c\bar{c}$ pair $\rightarrow$ SPS produced.

For example compare $\Xi_{cc}^{++}$ to $D^{+}$ production:
<div class="grid grid-cols-2">

$$
\frac{\sigma(\Xi_{cc}^{++})_{DPS}}{\sigma(D^{+})_{SPS}} \propto N_\text{MPI} - 1
$$

$$
\frac{\sigma(\Xi_{cc}^{++})_{SPS}}{\sigma(D^{+})_{SPS}} \propto 1
$$

</div>

<!-- This is the right side: -->
::right::

<div class="mt-[84px]">

This trend with $\Xi_{cc}^{++}$ candidates from $pp$ collision, has been simulated with $\text{P}{\small\text{YTHIA}}\,8$ in a previous paper ([arXiv:2205.15681v2](https://arxiv.org/pdf/2205.15681)):


<div class="relative w-fit mx-auto">
  <img src="./images/ratiovsnmpi.png" alt="Ratio vs N_MPI" class="h-[250px]" />
  <!-- arrow to the N_MPI axis label; the box sits on the plot's bottom-right corner -->
  <svg v-click class="absolute right-0 bottom-0 overflow-visible pointer-events-none" width="200" height="80" viewBox="0 0 200 80">
    <path d="M150,112 C140,96 150,84 163,76" class="fill-none stroke-red-600 stroke-2" />
    <path d="M163,76 l-11,1 m11,-1 l-4,10" class="fill-none stroke-red-600 stroke-2" />
    <text x="150" y="128" text-anchor="middle" class="fill-red-600 text-[14px] font-bold">We can't measure this!</text>
  </svg>
</div>

- Easily disentangle the mechanisms now!

</div>

<!--
[90 seconds]

- Instead prefer relative ratio vs N_MPI defined as R,

- Singly charmed hadron must be produced SPS, only needs 1 ccbar,

- Now DPS is linear, SPS is flat,

- Expectation are validated via Pythia in a previous paper,

- Displays linear trend of DPS candidates, and flat trend of SPS candidates.

- Need a measurable observable for the N_MPI term.
-->

---
layout: two-cols
layoutClass: gap-16
---

# The LHCb detector

- Contains a sub-detector known as the Vertex Locator or VELO,

- Comprised of Silicon sensors which registers a hit when a charged track passes through them,

<div v-click.mount="2">

- Allows us to count specifically the amount of charged final state particles that come from a single $pp$ collision $\Rightarrow$ $N_\text{Charged}$,

- Can look at the $pp$ collision the $\Xi_{cc}^{++}$ candidates came from and count $N_\text{Charged}$,

- Can also count those going forward ($N_\text{Forward}$) and backward ($N_\text{Backward}$).
</div>



<!-- This is the right side: -->
::right::

<div class="mt-[84px]">

<!-- the detector video (screen recording cut to start at 6 s and compressed; the full one is images/lhcb-detector-original.webm): shows its first frame, plays on click 1 -->
<PlayOnClick :play="$clicks >= 1">
  <video src="./images/lhcb-detector.webm" muted playsinline preload="auto" class="w-full max-h-[380px] rounded" />
</PlayOnClick>

</div>

<!--
[60 seconds]

- LHCb is a forward arm detector designed to measure heavy hadrons.

- VELO detector located where pp collisions occur (start video),

- We can count the amount of charged final state particles that come from a single pp collision -> Ncharged,

- Can look at the pp collision that made a Xicc++ and count the Ncharged variable.

- Can count also those going forward  and backward.
-->

---
layout: two-cols
layoutClass: gap-16
---

# Ratio measurement vs Multiplicity

<!-- This is the left side: -->

New multiplicity proxy = $N_\text{Charged} \propto N_\text{MPI}$

Can assert this new proxy for $\Xi_{cc}^{++}$ to $D^{+}$ production:
<div class="grid grid-cols-2">

$$
\frac{\sigma(\Xi_{cc}^{++})_{DPS}}{\sigma(D^{+})_{SPS}} \propto N_\text{Charged}
$$

$$
\frac{\sigma(\Xi_{cc}^{++})_{SPS}}{\sigma(D^{+})_{SPS}} \propto 1
$$

</div>


 
<!-- This is the right side: -->
::right::

<div class="mt-[84px]">

This trend with $\Xi_{cc}^{++}$ candidates from $pp$ collision, has been simulated with $\text{P}{\small\text{YTHIA}}\,8$ in a previous paper ([arXiv:2205.15681v2](https://arxiv.org/pdf/2205.15681)):


<div class="relative w-fit mx-auto">
  <img src="./images/ratiovsnch.png" alt="Ratio vs N_MPI" class="h-[250px]" />
  <!-- arrow to the N_MPI axis label; the box sits on the plot's bottom-right corner -->
  <svg v-click class="absolute right-0 bottom-0 overflow-visible pointer-events-none" width="200" height="80" viewBox="0 0 200 80">
    <path d="M150,112 C140,96 150,84 163,76" class="fill-none stroke-red-600 stroke-2" />
    <path d="M163,76 l-11,1 m11,-1 l-4,10" class="fill-none stroke-red-600 stroke-2" />
    <text x="150" y="128" text-anchor="middle" class="fill-red-600 text-[14px] font-bold">We can measure this!</text>
  </svg>
</div>

- Easily disentangle the mechanisms now!

</div>

<!--
[60 seconds]

- Going back to the relative ratio vs N_MPI, we now can define a new proxy -> N_Charged,

- Expectation are validated again now via Pythia using the new N_Charged observable instead ,

- Displays linear trend of DPS candidates, and flat trend of SPS candidates.

- This is a measurable term now!
-->

---

# The Measurement

<div class="text-center mt-4">

Using LHCb data collected in Run 2 (2018) and Run 3 (2024-2026):

Calculate a ratio of production cross sections in bins of $N_\text{Charged}$ looking through two hadronic modes:

</div>

<!-- one ratio for both modes: the cross-section ratio (grey), and on click how it is measured:
     the yield fraction (orange) times the efficiency fraction (blue) -->
<div class="flex items-center justify-center gap-3 mt-3 mb-8 text-lg">
<div>

$R_{\,\text{bin } i} =$

</div>
<div class="ratio-box xsec">

$\displaystyle \frac{\sigma(\Xi_{cc}^{++}) \times \mathcal{B}(\Xi_{cc}^{++} \text{decay mode})}{\sigma(\Lambda_c^{+}\ \text{or}\ \Xi_c^{+})}$

<div class="ratio-tag">production cross sections</div>
</div>
<div v-click="2" class="flex items-center gap-3">
<div>

$=$

</div>
<div class="ratio-box yields">

$\displaystyle \frac{N(\Xi_{cc}^{++})}{N(\Lambda_c^{+}\ \text{or}\ \Xi_c^{+})}$

<div class="ratio-tag">measured yields</div>
</div>
<div>

$\times$

</div>
<div class="ratio-box eff">

$\displaystyle \frac{\varepsilon(\Lambda_c^{+}\ \text{or}\ \Xi_c^{+})}{\varepsilon(\Xi_{cc}^{++})}$

<div class="ratio-tag">reconstruction efficiency</div>
</div>
</div>
</div>

<!-- three columns: mode 1 | dividing line | mode 2; rows line up across the columns -->
<div class="grid grid-cols-[1fr_auto_1fr] gap-x-6 gap-y-1 items-center">

<div>

$$
\frac{\Xi_{cc}^{++}}{\Lambda_c^{+}} = \frac{ccu}{c\,\colorbox{#ffd966}{$d$}\,u}
$$

</div>
<div class="text-center font-bold text-base leading-tight">

$\longleftarrow$ Interesting to compare $\longrightarrow$

</div>
<div>

$$
\frac{\Xi_{cc}^{++}}{\Xi_c^{+}} = \frac{ccu}{c\,\colorbox{#ffd966}{$s$}\,u}
$$

</div>
<div v-click="1" class="divider col-start-2 row-start-2 row-span-2" />

<div v-click="1">

$$
\Xi_{cc}^{++} \to \Lambda_c^{+}\,(\to pK^-\pi^+)\;K^-\pi^+\pi^+
$$

</div>
<div v-click="1">

$$
\Xi_{cc}^{++} \to \Xi_c^{+}\,(\to pK^-\pi^+)\;\pi^+
$$

</div>

<!-- a sketch of each decay chain, under its equation -->
<div v-click="1" class="h-[80px]"><DecayTopology mode="lc" /></div>
<div v-click="1" class="h-[80px]"><DecayTopology mode="xic" /></div>

</div>

<div class="mt-2">

</div>

<style>
.divider {
  align-self: stretch;
  width: 0;
  margin: 0 auto;
  border-left: 2px solid #9ca3af;
}
/* .ratio-box / .ratio-tag (the coloured boxes) are in style.css, as slide 9 uses them too */
</style>

<!--
[90 seconds]

- Using LHCb data,

- Calculate production ratio of Xicc vs Lc+ and another vs Xic+ in bin of N_Charged

- Interesting to compare as the trends should be similar, and only would differ from other affects, like for e.g. strangeness enhancement,

- Look through two different Xicc hadronic decay modes respectively as well, this is to cancel the branching ratio from the Lc+ and Xic+ production from the top and bottom,

- Measurement really two parts: Measuring yields and calculating the efficiency of our reconstruction.
-->

---
clicks: 1
---

# Run 2 Measurement
<div class="absolute top-[112px] right-5 text-base">
<div class="ratio-box yields">

$\displaystyle \frac{N(\Xi_{cc}^{++})}{N(\Lambda_c^{+}\ \text{or}\ \Xi_c^{+})}$

</div>
</div>



- Initially performed with Run 2 (2018) data,

- In Run 2, there was a hardware L0 trigger which cut on $E_{T}$ and muon $p_{T}$, which threw away low-$p_{T}$ charm final-state particles.

- After a selection process, ML fits performed in bins of $N_\text{Charged}$ used to extract the raw yields (e.g. $N(\Xi_{cc}^{++}), N(\Lambda_c^{+}), N(\Xi_c^{+})$) $\rightarrow$ quite low yields(<span class="text-red-600 font-semibold">Preliminary</span>):

<!-- the Run 2 Λc+ mode fit (both L0 trigger categories combined) on the left; on click it splits
     into the five N_Charged bins of the simultaneous fit, laid out like the Run 3 split on the next slide.
     Plots cut from Xicc2LcKPiPi_Data_combined_Mass_fit.jpg and
     Xicc2LcKPiPi_combined_bin_mass_fits_Xicc_OWNPV_NDOF_nbins_5.jpg; bins are [17,81) [81,105) [105,125) [125,151) [151,301) -->
<div class="run2-yields">
<div class="fit-split" :class="{ on: $clicks >= 1 }">
<div class="lead">
<div class="hd">

e.g. $\Xi_{cc}^{++} \to \Lambda_c^{+} K^-\pi^+\pi^+$

</div>
<div class="relative">
<img src="./images/run2-lc-fit-full.png" alt="Run 2 mass fit of the Ξcc++ → Λc+K−π+π+ candidates" class="full" />
<!-- the total yield of this fit, as on the Run 3 slide -->
<div class="fit-total">
<span>total</span>
644 ± 39
</div>
</div>
</div>
<svg class="fan" width="90" height="255" viewBox="0 0 90 255" aria-hidden="true">
  <path style="--i:0" d="M2,140 C45,140 45,46 80,46" pathLength="1" />
  <path style="--i:1" d="M2,140 C45,140 45,93 80,93" pathLength="1" />
  <path style="--i:2" d="M2,140 C45,140 45,140 80,140" pathLength="1" />
  <path style="--i:3" d="M2,140 C45,140 45,187 80,187" pathLength="1" />
  <path style="--i:4" d="M2,140 C45,140 45,234 80,234" pathLength="1" />
  <polygon style="--i:0" points="88,46 79,41.5 79,50.5" />
  <polygon style="--i:1" points="88,93 79,88.5 79,97.5" />
  <polygon style="--i:2" points="88,140 79,135.5 79,144.5" />
  <polygon style="--i:3" points="88,187 79,182.5 79,191.5" />
  <polygon style="--i:4" points="88,234 79,229.5 79,238.5" />
</svg>
<div class="rows">
<div class="hd">

$N_\text{Charged}$

</div>
<div class="hd">fit in each bin</div>
<div class="hd">

$N(\Xi_{cc}^{++})$

</div>
<div class="range" style="--i:0">17 – 80</div>
<img src="./images/run2-lc-fit-bin1.png" alt="Fit for N_Charged 17 to 80" style="--i:0" />
<div class="yield" style="--i:0">131 ± 18</div>
<div class="range" style="--i:1">81 – 104</div>
<img src="./images/run2-lc-fit-bin2.png" alt="Fit for N_Charged 81 to 104" style="--i:1" />
<div class="yield" style="--i:1">125 ± 17</div>
<div class="range" style="--i:2">105 – 124</div>
<img src="./images/run2-lc-fit-bin3.png" alt="Fit for N_Charged 105 to 124" style="--i:2" />
<div class="yield" style="--i:2">128 ± 15</div>
<div class="range" style="--i:3">125 – 150</div>
<img src="./images/run2-lc-fit-bin4.png" alt="Fit for N_Charged 125 to 150" style="--i:3" />
<div class="yield" style="--i:3">132 ± 15</div>
<div class="range" style="--i:4">151 – 300</div>
<img src="./images/run2-lc-fit-bin5.png" alt="Fit for N_Charged 151 to 300" style="--i:4" />
<div class="yield" style="--i:4">132 ± 15</div>
</div>
</div>
</div>

<style>
/* laid out like the Run 3 split, but a little shorter to fit under the three bullets:
   the full fit has its label above it, and the fan starts at the middle bin */
.run2-yields p { margin: 0; }
.run2-yields .fit-split { margin-top: 0.5rem; }
.run2-yields .fit-split .lead .hd { height: 20px; margin-bottom: 4px; white-space: nowrap; }
.run2-yields .fit-split .full { height: 231px; }
.run2-yields .fit-split .rows { grid-template-rows: 20px repeat(5, 42px); row-gap: 5px; }
.run2-yields .fit-split .rows img { height: 42px; }
</style>

<!--
[60 seconds]
-->

---
clicks: 1
---

# Run 3 Measurement

<!-- reminder of which part of the ratio this slide measures: the orange box from slide 8 -->
<div class="absolute top-[112px] right-5 text-base">
<div class="ratio-box yields">

$\displaystyle \frac{N(\Xi_{cc}^{++})}{N(\Lambda_c^{+}\ \text{or}\ \Xi_c^{+})}$

</div>
</div>

- With Run 3, came the elimination of the L0 trigger systems,
- Also came with an increase to the integrated luminosity (roughly $5\times$ the $pp$ collisions). 

- Perform a maximum liklihood (ML) fit in bins of $N_\text{Charged}$ :

e.g. ML fit of $\Xi_{cc}^{++} \to \Lambda_c^{+} K^-\pi^+\pi^+$ candidates $\Rightarrow N(\Xi_{cc}^{++})$ measured in Run 3 in just the 2024 data-taking period (<span class="text-red-600 font-semibold">Preliminary</span>):

<!-- the full fit on the left; on click it splits into the five N_Charged bins on the right.
     Bin panels are the main plots cut from Xicc2LcKPiPi_all_bin_mass_fits_Hcc_nPV_Tracks_nbins_5.pdf
     (same mass range, 3450-3750 MeV); bins are [3.5,51.5) [51.5,67.5) [67.5,83.5) [83.5,103.5) [103.5,318.5) -->
<div class="fit-split" :class="{ on: $clicks >= 1 }">
<div class="relative">
<img src="./images/xicc-fit-full.png" alt="Mass fit of all the Ξcc++ candidates" class="full" />
<!-- the total yield of the full fit, in the empty corner left of the peak -->
<div class="fit-total">
<span>total</span>
9832 ± 256
</div>
</div>
<svg class="fan" width="90" height="245" viewBox="0 0 90 245" aria-hidden="true">
  <path style="--i:0" d="M2,135 C45,135 45,45 80,45" pathLength="1" />
  <path style="--i:1" d="M2,135 C45,135 45,90 80,90" pathLength="1" />
  <path style="--i:2" d="M2,135 C45,135 45,135 80,135" pathLength="1" />
  <path style="--i:3" d="M2,135 C45,135 45,180 80,180" pathLength="1" />
  <path style="--i:4" d="M2,135 C45,135 45,225 80,225" pathLength="1" />
  <polygon style="--i:0" points="88,45 79,40.5 79,49.5" />
  <polygon style="--i:1" points="88,90 79,85.5 79,94.5" />
  <polygon style="--i:2" points="88,135 79,130.5 79,139.5" />
  <polygon style="--i:3" points="88,180 79,175.5 79,184.5" />
  <polygon style="--i:4" points="88,225 79,220.5 79,229.5" />
</svg>
<div class="rows">
<div class="hd">

$N_\text{Charged}$

</div>
<div class="hd">fit in each bin</div>
<div class="hd">

$N(\Xi_{cc}^{++})$

</div>
<div class="range" style="--i:0">4 – 51</div>
<img src="./images/xicc-fit-bin1.png" alt="Fit for N_Charged 4 to 51" style="--i:0" />
<div class="yield" style="--i:0">1944 ± 73</div>
<div class="range" style="--i:1">52 – 67</div>
<img src="./images/xicc-fit-bin2.png" alt="Fit for N_Charged 52 to 67" style="--i:1" />
<div class="yield" style="--i:1">1959 ± 72</div>
<div class="range" style="--i:2">68 – 83</div>
<img src="./images/xicc-fit-bin3.png" alt="Fit for N_Charged 68 to 83" style="--i:2" />
<div class="yield" style="--i:2">1993 ± 75</div>
<div class="range" style="--i:3">84 – 103</div>
<img src="./images/xicc-fit-bin4.png" alt="Fit for N_Charged 84 to 103" style="--i:3" />
<div class="yield" style="--i:3">1931 ± 75</div>
<div class="range" style="--i:4">104 – 318</div>
<img src="./images/xicc-fit-bin5.png" alt="Fit for N_Charged 104 to 318" style="--i:4" />
<div class="yield" style="--i:4">2005 ± 78</div>
</div>
</div>

<!--
the .fit-split styles (full fit → arrows → bins, and the .fit-total label) are in style.css, as the Run 2 slide uses them too
-->

<style>
/* a little shorter than the default split so it clears the footer under the three bullets */
.fit-split .full { height: 245px; }
.fit-split .rows { grid-template-rows: 20px repeat(5, 40px); row-gap: 5px; }
.fit-split .rows img { height: 40px; }
</style>

<!--
[20 seconds]
-->

---

# Reconstruction Efficiency

Lifecycle of a particle at LHCb:

<!-- the life cycle of a simulated event (remade from the AI_Event talk): the efficiency is the fraction of generated candidates we end up with -->
<div class="eff-flow">
<div class="eff-row">
<div class="stage">

Events are generated

$\text{Gen}(\vec{x})$

</div>
<svg class="arr" width="44" height="14" viewBox="0 0 44 14" aria-hidden="true"><path d="M0,7H36" /><polygon points="44,7 34,2 34,12" /></svg>
<div class="det">
<img src="./images/detector.png" alt="Simulated LHCb detector" />
<div class="det-cap">simulated detector</div>
</div>
<svg class="arr" width="44" height="14" viewBox="0 0 44 14" aria-hidden="true"><path d="M0,7H36" /><polygon points="44,7 34,2 34,12" /></svg>
<div class="stage">

Goes through the analysis process

</div>
<svg class="arr" width="44" height="14" viewBox="0 0 44 14" aria-hidden="true"><path d="M0,7H36" /><polygon points="44,7 34,2 34,12" /></svg>
<div class="stage">

Events are successfully reconstructed

$\text{Rec}(\vec{x})$

</div>
</div>
<div class="eff-bracket">
<div class="eff-box">

$\varepsilon(\vec{x}) = \dfrac{\text{Rec}(\vec{x})}{\text{Gen}(\vec{x})}$

</div>
</div>
</div>

<div v-click class="eff-why">

- We don't trust the simulation to accurately describe the occupancy we see in data
- $\Rightarrow$ Make a neural-network model $\varepsilon(\vec{x})$ as a function of $\vec{x} = (p_T,\ \eta,\ N_\text{Long Tracks})$ to map our reconstructed distribution to the generator level distribution.

</div>

<!-- top row of the 1D projections on slide 22 of the Charm WG talk (15 Oct): Λc+ → pK−π+, exTIS, 2018 -->
<div v-click class="eff-proj">
<div class="cap">

e.g. $\Lambda_c^+$ (2018): binned $\text{Rec}/\text{Gen}$ from simulation (black) vs model (red) (<span class="text-red-600 font-semibold">Preliminary</span>)

</div>
<div class="proj">
<div class="hd" style="left: 18.8%">

$log_{10}(p_T)$

</div>
<div class="hd" style="left: 52.2%">

$\eta$

</div>
<div class="hd occ" style="left: 83.2%">

$N_\text{Long Tracks}$ (occupancy)

</div>
<img src="./images/lc-eff-1d-projections-2018-top.png" alt="Λc+ efficiency vs pT, eta and number of long tracks: binned ratio and model" />
<div class="occ-ring" />
</div>
</div>

<style>
.eff-flow { position: relative; width: fit-content; margin: 0 auto 40px; }
.eff-row { display: flex; align-items: stretch; }
.eff-row .stage {
  width: 136px;
  display: flex; flex-direction: column; justify-content: center;
  text-align: center; font-size: 0.85rem; line-height: 1.2;
  padding: 0.3rem 0.4rem;
  border: 1.5px solid #cbd5e1; border-radius: 0.5rem; background: #f8fafc;
}
.eff-row .stage p { margin: 0.1rem 0; }
.eff-row .arr { align-self: center; margin: 0 6px; flex-shrink: 0; }
.eff-row .arr path { stroke: #6b7280; stroke-width: 2; }
.eff-row .arr polygon { fill: #6b7280; }
.eff-row .det { align-self: center; text-align: center; }
.eff-row .det img { height: 62px; }
.eff-row .det-cap { font-size: 0.7rem; opacity: 0.6; line-height: 1; }
/* joins Gen to Rec underneath, with the efficiency on it */
.eff-bracket {
  position: relative;
  margin: 0 68px;
  height: 26px;
  border: 2px solid #2f5fd6; border-top: none;
  border-radius: 0 0 10px 10px;
}
/* sits mostly below the bracket line, clear of the boxes above */
.eff-box {
  position: absolute; left: 50%; top: 100%; transform: translate(-50%, -30%);
  padding: 0 0.8rem;
  border: 2px solid #2f5fd6; border-radius: 0.6rem;
  background: #eef2fc;
}
.eff-box p { margin: 0; }
.eff-why { font-size: 0.9rem; }
.eff-why li, .eff-why li p { margin-top: 0.1rem !important; margin-bottom: 0.1rem !important; }
.eff-why ul { margin: 0 !important; }
.eff-proj { margin-top: 0.2rem; }
.eff-proj .cap { font-size: 0.8rem; opacity: 0.8; }
.eff-proj .cap p { margin: 0; }
.eff-proj .proj { position: relative; width: 680px; margin: 0 auto; padding-top: 20px; }
.eff-proj .proj img { width: 100%; }
.eff-proj .hd { position: absolute; top: 0; transform: translateX(-50%); font-size: 0.85rem; font-weight: 600; white-space: nowrap; }
.eff-proj .hd p { margin: 0; }
.eff-proj .hd.occ { color: #2f5fd6; }
.eff-proj .occ-ring {
  position: absolute; left: 66.3%; right: -4px; top: 18px; bottom: -2px;
  border: 2px solid #2f5fd6; border-radius: 0.5rem;
  pointer-events: none;
}
</style>

<!--
[60 seconds]
-->

---

# Summary

<!-- where the measurement stands, left to right (colours as on The Plan: orange = yields, blue = efficiency) -->
<div class="road">
<div class="step yields">
<div class="tag">✓ Done</div>

**Measured yields**

Mass fits in bins of $N_\text{Charged}$ (also $N_\text{Forward}$ and $N_\text{Backward}$)

</div>
<svg class="arr" width="40" height="14" viewBox="0 0 40 14" aria-hidden="true"><path d="M0,7H32" /><polygon points="40,7 30,2 30,12" /></svg>
<div class="step eff">
<div class="tag">In progress</div>

**Reconstruction efficiency**

Waiting for more Run 2 and 3 simulation to complete/refine this step

</div>
<svg class="arr" width="40" height="14" viewBox="0 0 40 14" aria-hidden="true"><path d="M0,7H32" /><polygon points="40,7 30,2 30,12" /></svg>
<div class="step next">
<div class="tag">Next</div>

**Finish the measurement**

$R$ vs $N_\text{Charged}$ $\Rightarrow$ which mechanism dominates?

</div>
</div>

<!-- the two collisions from the production-mechanisms slide (no Feynman diagrams); they play when the slide opens, click one to replay -->
<div class="collide">
<div>
<h3>Single parton scattering</h3>
<div class="h-[195px]"><PartonCollision mode="sps" play /></div>
</div>
<div class="or">or</div>
<div>
<h3>Double parton scattering</h3>
<div class="h-[195px]"><PartonCollision mode="dps" play /></div>
</div>
</div>

<div class="stay">Stay Tuned!</div>

<style>
.road { display: flex; align-items: stretch; justify-content: center; margin-top: 0.4rem; }
.road .step {
  width: 230px;
  padding: 0.35rem 0.7rem 0.45rem;
  border: 2px solid var(--c); border-radius: 0.6rem;
  background: color-mix(in srgb, var(--c) 7%, transparent);
  text-align: center; font-size: 0.8rem; line-height: 1.25;
}
.road .step p { margin: 0.15rem 0; }
.road .step strong { font-size: 0.95rem; }
.road .step .tag { font-size: 0.7rem; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase; color: var(--c); }
.road .yields { --c: #e0662b; }
.road .eff { --c: #2f5fd6; }
.road .next { --c: #6b7280; border-style: dashed; }
.road .arr { align-self: center; margin: 0 6px; flex-shrink: 0; }
.road .arr path { stroke: #6b7280; stroke-width: 2; }
.road .arr polygon { fill: #6b7280; }
.collide { display: flex; align-items: center; justify-content: center; gap: 3.2rem; margin-top: 0.6rem; }
.collide > div:not(.or) { width: 285px; }
.collide h3 { text-align: center; margin: 0 !important; font-size: 1rem; }
.collide .or { font-size: 1.4rem; font-style: italic; opacity: 0.6; }
.stay {
  text-align: center; font-size: 2rem; font-weight: 700; margin-top: 0.2rem;
  color: var(--slidev-theme-primary, #3333b3);
}
</style>

<!--
[30 seconds]
-->
