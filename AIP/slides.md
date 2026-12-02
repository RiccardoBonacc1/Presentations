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

- With the observation of the $\Omega_{cc}^{+}$ recently in September by LHCb, the ground-state spin-$\frac{1}{2}$ family is now complete.

- An exciting new proposition to study their production.

::right::

<!-- SU(4) baryon 20-plet. One click lifts the doubly-charmed layer and lights all three
     states with their quarks and papers (step 3 = everything; 1 and 2 would light them one at a time) -->
<div class="mt-[80px] h-[395px]">
  <CharmMultiplet :step="$clicks >= 1 ? 3 : 0" />
</div>

<!-- 
- From the title you might be wondering what a Xicc++ even is, it is what we call a doubly charmed baryon that contains two charm quarks plus an additional up quark. You can describe it as part of an SU(4) ground state 20-plet, along with its fellow Xicc+ composed of two charms and a down quark and finally the omegacc+ containing two charms and a strange quark, which you may have heard recently discovered by LHCb just as of late in September.
- With the omega's discoverery the whole ground state family is complete, and this leads to the intriging possibility to use them to probe heavy-quark production and hadronisation in QCD through their production.
 -->

---

# Why $\Xi_{cc}^{++}$ production? 

- Doubly-charmed baryons require at least the production of two $c\bar{c}$ quark pairs,

- Owing to the large $c$ quark mass ($m_{c}$ ~ $1.27 \ \text{GeV}$), a $c\bar{c}$ pair is produced in the pertubative regime of QCD:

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

For a proton-proton ($pp$) collision like the ones at LHCb:

- **Can we differentiate where those two $c\bar{c}$ quark pairs are produced in the transverse plane in the $pp$ system / where this parton interaction takes place?**

- **Can we find the answer through $\Xi_{cc}^{++}$ production?**

<!--
- But why look into its production. Doubly-charmed baryons are baryons composed of 2 charm quarks, and because of the large masses of the charm quarks, around 1.27 GeV, the production of a ccbar pair must be produced through the perturbative QCD regime, where the Lowest order diagrams dominate,
- At the energy of ccbar production, you can commonly classify the ccbar production into three mechanisms: Pair creation, Flavour excitation and Gluon splitting,
- For a Xicc++ to be produced it requires at-least two of these perturbatively produced ccbar pairs, but this lead to the natural question.
- For a proton proton collision like the ones at the LHCb, where protons are effectively Lorentz-contracted pancakes in the z direction, can we tell where exactly in the transverse plane of the colliding protons the parton interactions take place?
- From confinement we only see the colourless states, and we can not directly probe the quark level. Although can we look at Xicc production to answer the question instead.
-->

---
layout: two-cols
layoutClass: gap-16 !grid-cols-[1fr_2fr]
clicks: 4
---

#  $\Xi_{cc}^{++}$ Production mechanisms

<!-- All text to the left: -->

$\Rightarrow$ Use Doubly-charmed baryon production as an interesting probe.

- Requires at least two $c\bar{c}$ pairs,

- Look at Doubly-charmed baryon production as a function of the number of parton-parton interactions ($N_\text{MPI}$),

- Different Doubly-charmed baryon productions mechanisms will trend with the $N_\text{MPI}$:

$$
\sigma(\Xi_{cc}^{++})_{SPS} \propto N_\text{MPI}
$$

$$
\sigma(\Xi_{cc}^{++})_{DPS} \propto N_\text{MPI}(N_\text{MPI}-1)
$$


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
- We obviously can not observe properties of the charm quark, as we only observe colourless hadrons after confinement,
- Although we can use the production of doubly charmed baryons as an iteresting probe, as they require two perturbative ccbar pairs and therefore their production is steered by the production mechanisms of the ccbar pair.
- We can define two different production mechanism for a supposed Xicc++.
- The first is defined as Single parton scattering or SPS. Here when a proton collides head on with another proton, a parton, or in this case a gluon from each proton interacts in a single spot in the transverse plane, which then forms a two ccbar pairs, all allowed in a perturbative regime. Therefore 1 hard parton interaction forms a single Xicc++,
- We then could also have two roughly independent parton interactions, for example two partons from each proton interacting with each other to form two independent ccbar pairs. This process can be defined as Double parton scattering or DPS and if close enough in the transverse plane these too could form a Xicc++. Therefore 2 hard parton interactions form a single Xicc++.
- We could therefore look at the number of parton-parton interactions as an observable in order to disinguish the two production mechanisms.
- [click 3] The cross section of those Xicc that are produced SPS are therefore proportional to roughly how many parton interactions there were, one to one.
- The cross section of those Xicc that are produced DPS are then also roughly quadratic, two independent parton interactions required to produce a single Xicc.
- It is often thought this DPS contribution is negligible as it goes like almost the product of two cross sections, and it requires the ccbar pairs in close proximity to form a Xicc++ baryon. Although charm production is so large at the LHC so ther DPS mechanism becomes competetive.
- [click 4] So this lead to the natural question, which specific production mechanism dominates Xicc production.
-->

---
layout: two-cols
layoutClass: gap-16
---

# Ratio measurement vs Multiplicity

<!-- This is the left side: -->
This trend with $\Xi_{cc}^{++}$ candidates from $pp$ collision, has been simulated with $\text{P}{\small\text{YTHIA}}\,8$ in a previous paper ([arXiv:2205.15681v2](https://arxiv.org/pdf/2205.15681)):

- Measured the $\sigma(\Xi_{c c}^{++})_{SPS \ or \ DPS}$ relative to a singly-charmed hadron.

$$
\mathrm{R} \equiv \frac{\sigma\left(\Xi_{c c}^{++}\right)_{SPS \ or \ DPS}}{\sigma\left(\text{Singly-charmed hadron}\right)}_{SPS},
$$

- Singly-charmed hadrons ($\Lambda_{c}^{+}$ baryon ($cds$) or $D^{+}$ meson ($c\bar{d}$)), needs 1 $c\bar{c}$ pair $\rightarrow$ SPS produced.

<!-- This is the right side: -->
::right::

<div class="mt-[84px]">

For example:

<div class="grid grid-cols-2">

$$
\frac{\sigma(\Xi_{cc}^{++})_{DPS}}{\sigma(D^{+})_{SPS}} \propto N_\text{MPI} - 1
$$

$$
\frac{\sigma(\Xi_{cc}^{++})_{SPS}}{\sigma(D^{+})_{SPS}} \propto 1
$$

</div>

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
- Instead of looking at the direct Xicc cross section versus number of parton interactions, we can instead look at the relative ratio when compared to a singly-charmed hadron.

- An example of these single charmed hadrons is a Lambdac+ baryon or a D+ meson, as like it sounds are hadrons containing only a single charm quark.

- This also means that they only require one ccbar pair, and are therefore only from a single parton interaction or SPS in nature.

- This allows us to now decompose the $\Xi_{cc}^{++}$ candidates into either a linear DPS component or a flat SPS component.

- This can be seen through proton proton collisions on Pythia, which allow for different models for the corresponding Xicc candidates to be produced via SPS or DPS through altering the allowed hard processes. It also includes Xicc outputs produced from the GenXicc generator, which is a fixed matrix element which only allows gluon gluon or gluon charm to Xicc candidates, which inherently forces it to be SPS.

- Looking at this relative ratio of Xicc to D+ production one can easily decompose DPS from SPS and moreso, as this is simulation is within the pseudo-rapidity region of 2 to 4.5, also hopefully disentangle this in real LHCb data.

- Although the exact number of parton interactions is not something that is measurable and only exists in simulation, perhaps there is another correlated variable that is measurable.
 -->
---
layout: two-cols
layoutClass: gap-16 !grid-cols-[1fr_3fr]
---

# The LHCb detector

- One of the detectors at LHC located at CERN,

- Designed to observe hadrons with $b$ and $c$ quarks.

- More importantly for this study, the LHCb contains a subdetector known as the Vertex Locator or VELO,

- Located right where the proton-proton bunches collide

<!-- This is the right side: -->
::right::

<div class="mt-[84px]">

<div class="relative w-fit mx-auto">
  <img src="./images/detector.png" alt="The LHCb detector" class="max-h-[380px]" />
  <!-- on click, circle the VELO; the overlay uses the image's own pixel coordinates (1024 x 790) -->
  <svg v-click class="velo-ring absolute inset-0 w-full h-full overflow-visible pointer-events-none" viewBox="0 0 1024 790">
    <ellipse cx="112" cy="432" rx="62" ry="42" pathLength="1" />
  </svg>
  <!-- next click: two protons fly in along the beam pipe (y = 438) and collide in the VELO (x = 118) -->
  <BeamCollision v-click :play="$clicks >= 2" :x="118" :y="438" class="absolute inset-0 w-full h-full" />
</div>

</div>

<style>
.velo-ring ellipse {
  fill: none;
  stroke: #d9362b;
  stroke-width: 7;
  /* draws itself in when the click reveals it */
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 0.8s ease-out 0.1s;
}
.velo-ring:not(.slidev-vclick-hidden) ellipse {
  stroke-dashoffset: 0;
}
</style>
<!-- 
- Now seems to be a good point to talk about the LHCb detector, which is one of the detectors on the LHC's ring. It is located in Geneva in Switzerland at CERN.
- It is a single-arm forward detector designed to observe hadrons containing beauty and charm quarks.
- The detector is made up of two Ring imaging Cherenkov detectors or RICH detectors useful for identifying final state charged particles. It also contains an electron and hadron calorimeter, useful for measuring the energy deposits left when a final state particle passes.
- More importantly for this study, the LHCb contains a subdetector known as the Vertex Locator or VELO, which is comprised of Silicon sensors which register a hit when a charged track passes through them.
-->

---
layout: iframe-right
url: https://explore-lhcb.web.cern.ch/#/en/tour/velo
preload: True
# shown instead of the live page in `npm run export` only: a screenshot of the view you want
printImage: /images/velo-view.png
---

# The VELO
<!-- Could also use this for the url https://hepsw.org/#/lhcb -->
<!-- PV resolution: 13 um in x,y and 71 um in z for a 25-track PV, 2011 data (LHCb VELO performance, JINST 9 (2014) P09007, arXiv:1405.7808); it improves with more tracks per PV -->
- Comprised of Silicon sensors which register a hit when a charged track passes through them,

- Tracks can be traced back to the $pp$ collision they came from (the primary vertex (PV)), located to $\mathcal{O}(10\,\mu\text{m})$

- Allows us to count specifically the amount of charged final state particles that come from a single $pp$ collision $\Rightarrow$ denoted as $N_\text{Charged}$.

- Can split into forward ($N_\text{Forward}$) and backward ($N_\text{Backward}$) tracks as well.


<v-click>

<!-- the plot with its two points beside it, in the space under the bullets -->
<div class="flex items-center gap-4 mt-3">
<img src="./images/ratiovsnch.png" alt="Ratio vs N_Charged in Pythia 8" class="h-[150px] shrink-0" />
<div class="velo-side">

- On average, $N_\text{Charged} \propto N_\text{MPI}$

- $\text{P}{\small\text{YTHIA}}\,8$ simulations show this as well!

</div>
</div>

</v-click>

<style>
/* tighter bullets on this slide only, to make room for the plot */
li, li p { margin-top: 0.15rem !important; margin-bottom: 0.15rem !important; }
ul { margin-top: 0.15rem !important; margin-bottom: 0.15rem !important; }
</style>

<!-- 
- As I said before the VELO uses Silicon sensor to register charged track hits which passes through them, which allows one the ability to count specifically the amount of final-state charged particles which come from a single $pp$ or PV point, and we can denote that as NCharged.
- We can also break it up into those going forward and backward which is useful as we can isolate specifically this DPS to SPS effect as opposed to some other effect that affects based on pseudorapidity,
- Logically it make sense that more parton–parton interactions mean more partons in the final state, which shower and hadronise into more particles.
- Moving back to trying to distinguish the two Xicc production mechanisms SPS to DPS, we can now look at the same plot as before which shows this ratio measurment now as a function of the number of charged tracks recorded at LHCb.
- We now have a potential measurment!
 -->

---

# The Plan

<div class="text-center mt-4">

Using LHCb data collected in Run 2 (2018) and Run 3 LHCb data:

Calculate a ratio of production cross sections in bins of $N_\text{Charged}$ for the following two modes:

</div>

<!-- one ratio for both modes: the yield fraction (orange) times the efficiency fraction (blue) -->
<div class="flex items-center justify-center gap-3 mt-3 mb-8 text-xl">
<div>

$R_{\,\text{bin } i} =$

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

<div class="divider col-start-2 row-start-2 row-span-2" />

<div>

$$
\Xi_{cc}^{++} \to \Lambda_c^{+}\,(\to pK^-\pi^+)\;K^-\pi^+\pi^+
$$

</div>
<div>

$$
\Xi_{cc}^{++} \to \Xi_c^{+}\,(\to pK^-\pi^+)\;\pi^+
$$

</div>

<!-- a sketch of each decay chain, under its equation -->
<div class="h-[80px]"><DecayTopology mode="lc" /></div>
<div class="h-[80px]"><DecayTopology mode="xic" /></div>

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
.ratio-box {
  position: relative;
  padding: 0.1rem 0.9rem;
  border: 2px solid var(--box);
  border-radius: 0.6rem;
  background: color-mix(in srgb, var(--box) 8%, transparent);
}
.ratio-box p { margin: 0; }
.ratio-box.yields { --box: #e0662b; }
.ratio-box.eff { --box: #2f5fd6; }
/* the label under each box */
.ratio-tag {
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  margin-top: 0.2rem;
  white-space: nowrap;
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--box);
}
</style>

<!-- 
- So the plan is to measure two different hadronic decay modes of the Xicc, the one going to a singly heavy Lambdac+ and the on going to the singly heavy Xic+.
- For each mode, we must isolate the yields of Xicc in bins of the number of charged tracks, remembering how this is a proxy for the number of parton-parton interactions, and then we must also calculate an efficiency for us to reconstruct the Xicc candidate in each mode.
- For each respective mode we must also calculate the corresponding prompt singly-heavy hadron yields of the prompt Lambdac+ and Xic+, here if anyone is unsure clarifying prompt meaning those produced directly from the $pp$ collision and opposed to secondaries like those that decay from lambda b and Xicb,
- Moreover, the choice
-->

---
clicks: 1
---

# Measured Yields

- Apply a simple selection based on detector and generator level variables (includes a boosted decision tree):

- Perform a maximum liklihood (ML) fit in bins of $N_\text{Charged}$ (and also $N_\text{Forward}$ and $N_\text{Backward}$):

e.g. ML fit of $\Xi_{cc}^{++}$ candidates $\Rightarrow N(\Xi_{cc}^{++})$ measured in Run 3 in the 2024 data-taking period (<span class="text-red-600 font-semibold">Preliminary</span>):

<!-- the full fit on the left; on click it splits into the five N_Charged bins on the right.
     Bin panels are the main plots cut from Xicc2LcKPiPi_all_bin_mass_fits_Hcc_nPV_Tracks_nbins_5.pdf
     (same mass range, 3450-3750 MeV); bins are [3.5,51.5) [51.5,67.5) [67.5,83.5) [83.5,103.5) [103.5,318.5) -->
<div class="fit-split" :class="{ on: $clicks >= 1 }">
<img src="./images/xicc-fit-full.png" alt="Mass fit of all the Ξcc++ candidates" class="full" />
<svg class="fan" width="90" height="270" viewBox="0 0 90 270" aria-hidden="true">
  <path style="--i:0" d="M2,148 C45,148 45,48 80,48" pathLength="1" />
  <path style="--i:1" d="M2,148 C45,148 45,98 80,98" pathLength="1" />
  <path style="--i:2" d="M2,148 C45,148 45,148 80,148" pathLength="1" />
  <path style="--i:3" d="M2,148 C45,148 45,198 80,198" pathLength="1" />
  <path style="--i:4" d="M2,148 C45,148 45,248 80,248" pathLength="1" />
  <polygon style="--i:0" points="88,48 79,43.5 79,52.5" />
  <polygon style="--i:1" points="88,98 79,93.5 79,102.5" />
  <polygon style="--i:2" points="88,148 79,143.5 79,152.5" />
  <polygon style="--i:3" points="88,198 79,193.5 79,202.5" />
  <polygon style="--i:4" points="88,248 79,243.5 79,252.5" />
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

<style>
.fit-split {
  display: flex;
  align-items: flex-start;
  justify-content: center;
  gap: 8px;
  margin-top: 0.4rem;
}
.fit-split .full { height: 270px; }
.fit-split .rows {
  display: grid;
  grid-template-columns: auto auto auto;
  grid-template-rows: 20px repeat(5, 44px);
  row-gap: 6px;
  column-gap: 10px;
  align-items: center;
}
.fit-split .rows img { height: 44px; border: 1px solid #ddd; }
.fit-split .rows p { margin: 0; }
.fit-split .hd { font-size: 0.85rem; font-weight: 600; text-align: center; opacity: 0.75; }
.fit-split .range { font-size: 0.95rem; text-align: right; font-variant-numeric: tabular-nums; }
.fit-split .yield { font-size: 0.95rem; font-weight: 600; color: #e0662b; font-variant-numeric: tabular-nums; }

/* hidden until the click; then the arrows draw out and the bins slide in one by one */
.fit-split .fan path {
  fill: none;
  stroke: #6b7280;
  stroke-width: 2;
  stroke-dasharray: 1;
  stroke-dashoffset: 1;
  transition: stroke-dashoffset 0.5s ease-out calc(var(--i) * 0.08s);
}
.fit-split .fan polygon { fill: #6b7280; opacity: 0; transition: opacity 0.2s calc(0.4s + var(--i) * 0.08s); }
.fit-split .rows > * {
  opacity: 0;
  transform: translateX(-10px);
  transition: opacity 0.4s ease-out, transform 0.4s ease-out;
  transition-delay: calc(0.35s + var(--i, 0) * 0.08s);
}
.fit-split.on .fan path { stroke-dashoffset: 0; }
.fit-split.on .fan polygon { opacity: 1; }
.fit-split.on .rows > * { opacity: 1; transform: none; }
</style>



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

$p_T$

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

---

# Conclusion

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

Waiting for more Run 2 and 3 simulation to complete this step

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



