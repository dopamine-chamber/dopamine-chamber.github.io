---
layout: post
title: "The multi-joint system"
date: 2026-12-08
published: false
---

# Pausa di riflessione

Fino ad adesso abbiamo definito un modello che funziona:

* su due braccia 
* per una straight handstand a gambe unite
* nell'ipotesi di corpo non articolato, ovvero trascurando i momenti indotti dalle altre articolazioni.

Pausa di riflessione.

Cosa succede al nostro modello se una di queste ipotesi viene meno?

# Simmetria 

Ci possono essere diverse situazioni che rendono una verticale non simmetrica sul piano frontale, la più comune è quella di un braccio che spinge più dell'altro. Non è un atteggiamento fisiologico, ma una risposta alla fatica: questo atteggiamento tende infatti a manifestarsi a fatica, perché il braccio più debole si stancherà prima dell'altro e la verticale assume un'inclinazione verso questo. Non essendo un comportamento fisiologico della verticale, la risposta non è di tipo meccanico ma deve risiedere nell'allenamento. 

Per quanto riguarda le altre articolazioni che prendono parte al processo della handstand, possiamo riassumere che questo avviene in due casi:

* la tecnica non pulita
* la configurazione non è quella di una straight handstand a gambe unite 

# Caso 1: tecnica non pulita 

In the [first post](https://www.slowconvergence.com/handstand-balance-model/) we introduced the idea of articulated body. Cosa vuol dire? 

Che per tenere una verticale tutte le articolazioni prendono parte all'esercizio. Nell'ultimo post abbiamo già visto che in realtà la mano, dapprima semplificata ad un punto, ha una sua geometria e che considerarla porta a definire una dimensione in più per le forze e un centro di pressione, dove tutte le reazioni vincolari che si oppongono alla gravità convergono.

In ogni caso, nel fare questo, stiamo ancora considerando la mano come elemento piatto e privo di articolazioni. In realtà la mano comprende: 

* carpometacarpal (CMC) joints
* metacarpophalangeal (MCP) joints 

At the macroscopic level, we can represent the human body as an articulated system: a collection of connected segments that can rotate relative to one another at the wrists, elbows, shoulders, hips, knees and ankles.

Se esplicitassimo le articolazioni di tutto il corpo, otteniamo  la configurazione expressed through a beautiful alternation between flexion and extension:

- toes are plantar flexed
- ankles are plantar flexed
- knees are extended
- hips are extended
- thorax is flexed
- shoulders are flexed
- elbows are extended
- wrists are extended

Per le articolazioni della mano, il discorso è un po' più complicato, siccome non hanno una buona prassi, ma sono soggette a sostenere tutti gli adattamenti.

# Non sei in full a gambe unite

Ovviamente quando avazi il modello viene meno perché non passerai tutta la vita in full, anche se è la verticale per eccellenza.



Behind this mathematically fascinating symmetry, each joint contributes to the body’s overall mechanical behavior. Muscles generate forces and joint torques that help maintain the configuration, while the contact forces at the hands provide the external support needed to balance against gravity. When you change your shape in a handstand — for example, by opening your shoulders or arching your back — you change the positions of your body segments. This alters the distribution of mass relative to the joints and changes the torques required to control the movement.

In biomechanics and robotics, one way to study human movement is multibody dynamics, an approach that models the body as a series of rigid segments connected by joints. Instead of tracking every tissue deformation, we describe the configuration of each segment using a set of coordinates, such as joint angles (Figure 3).

<figure>
  <img src="{{ '/assets/img/multibody_segment_joint_angles_forces_Edit.png' | relative_url }}"
       alt="Inverted pendulum model">
  <figcaption>Figure 3. Segment angles (a), joint angles (b), and joint reaction forces and moments around the segment mass (c). Counterclockwise directions for segment angles, and extensor directions for joint angles and moments, are assumed positive.</figcaption>
</figure>

Note that, even though we are still considering a straight handstand, this model is considerably more complicated than the inverted pendulum, and we need a more detailed mathematical description to capture what happens at each joint.

We can now use the equations of multibody dynamics to describe how those segments move and interact:

$$
\mathbf{M}(\theta)\ddot{\theta}+
\mathbf{C}(\theta,\dot{\theta})\dot{\theta} +
\mathbf{G}(\theta)=\boldsymbol{\tau} + \mathbf{J}_c^T\boldsymbol{\lambda}
$$

where:

<strong>θ, θ̇ and θ̈</strong> are, respectively, the joint coordinates, joint velocities, and joint accelerations.<br>

<strong>M(θ)</strong> is the mass matrix, which describes the system's inertia in its current configuration (in this case, the straight handstand).<br>

<strong>C(θ, θ̇)θ̇</strong> collects velocity-dependent dynamic effects, including Coriolis and centrifugal terms.<br>

<strong>G(θ)</strong> represents the effect of gravity.<br>

<strong>τ</strong> represents the generalized joint torques, including those generated by muscle activity.<br>

<strong>J<sub>c</sub><sup>T</sup>λ</strong> represents the reaction forces associated with constraints, such as the ground reaction forces acting on the hands.<br>

While the pendulum model is fragile when the handstand shape changes — as in the tuck or straddle positions, which introduce different levers whose projections lie in both the sagittal and frontal planes — the multibody model remains valid across the different positions introduced as practice advances. This matters when we add flexions or twists, or when other joints become pivots, for example when we bend the knees in a tuck position.



