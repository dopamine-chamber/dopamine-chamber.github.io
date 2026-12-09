---
layout: post
title: "The multi-joint system"
date: 2026-12-08
published: false
---

# Pausa di riflessione

Il modello descritto fino ad adesso, il pendolo inverso, ha dei limiti. Questa presa di coscienza è 
* teorica, perché è un modello e in quanto tale funziona solo all'interno del suo dominio
* empirica, perché anche nella realtà, a un certo punto, esci da quel dominio applicativo inizialmente rappresentato, studiato e analizzato come un pendolo inverso.

Il pendolo inverso funziona infatti molto bene:

* su due braccia 
* nell'ipotesi di corpo non articolato, ovvero trascurando i momenti indotti dalle altre articolazioni

Praticamente, fino ad oggi abbiamo considerato nullo il costo di tenere ferme tutte le altre articolazioni del corpo che contribuiscono alla verticale a gambe unite, relegando il concetto di torque solo al polso. In realtà, verificare queste condizioni - soprattutto la seconda - ha un certo costo. Condizionare il corpo a quel tipo di stabilità richiede anni di pratica: è difficile costruire un buon pendolo con il proprio corpo. Si sperimenta spesso quello che matematicamente succede al modello se usciamo fuori dal suo dominio: quello che sappiamo sulla verticale non funziona più.

Cosa succede in pratica al modello se una di queste ipotesi viene meno?

# Simmetria 

Sei nella fase 0 della pratica. Qui si verificano diverse situazioni che rendono una verticale non simmetrica sul piano frontale, la più comune è quella di un braccio che spinge più dell'altro. Non è un atteggiamento fisiologico, ma una risposta alla fatica: questo atteggiamento tende infatti a manifestarsi a fatica, perché il braccio più debole si stancherà prima dell'altro e la verticale assume un'inclinazione verso questo. Qui il sistema collassa, perché usciamo fuori dalle due condizioni di esistenza: *il comportamento della verticale non è più prevedibile*.

Non essendo un comportamento fisiologico della verticale, la risposta non è di tipo meccanico: deve risiedere nell'allenamento. 

Per quanto riguarda le altre articolazioni che prendono parte al processo della handstand, questo avviene sommariamente in due casi:

* la tecnica non pulita
* la configurazione ricercata non è quella di una straight handstand a gambe unite 

# Caso 1: tecnica non pulita 

Sei ancora nella fase 0 della pratica, ovvero prima di costruire il pendolo. Oltre all'asimmetria dovuta alla forza non pari tra i due arti, anche gli altri muscoli possono essere più o meno bravi e allenati a tenere ferme le altre articolazioni. Tu vuoi stare fermo, lì, in verticale a gambe unite, ma i muscoli mollano la presa: e allora le anche si chiudono, la schiena si apre (il core smette di stabilizzare e il torace si estende, meaning your belly si apre, si perde la retroversione e... come lo dite voi, questo concetto?)

In the [first post](https://www.slowconvergence.com/handstand-balance-model/) we introduced the idea of articulated body. Cosa vuol dire? 

Nell'ultimo post abbiamo già visto che in realtà la mano, dapprima semplificata ad un punto, ha una sua geometria e che considerarla porta a definire una dimensione in più per le forze e un centro di pressione, dove tutte le reazioni vincolari che si oppongono alla gravità convergono.

Adesso facciamo ancora un passo in più, andando a spacchettare la mano nei suoi elementi base. Essa comprende: 

* carpometacarpal (CMC) joints
* metacarpophalangeal (MCP) joints 
* palmo

Estendendo il concetto a tutto il corpo, we can represent the human body as a collection of connected segments that can rotate relative to one another at the wrists, elbows, shoulders, hips, knees and ankles.

In verticale, queste articolazioni si esprimono through a beautiful alternation between flexion and extension:

- toes are plantar flexed
- ankles are plantar flexed
- knees are extended
- hips are extended
- thorax is flexed
- shoulders are flexed
- elbows are extended
- wrists are extended

Per le articolazioni della mano, il discorso è un po' più complicato, siccome non hanno una prassi, ma sono soggette a sostenere tutti gli adattamenti.

# Non sei in full a gambe unite

Come ha fatto fatica ad emergere, questo modello difficilmente dura per sempre. Quando avazi nella pratica, il modello viene meno perché approcciando le altre figure della disciplina del verticalismo, bisogna necessariamente tenere conto dei momenti indotti dalle altre articolazioni. 

Si pensi ad una tuck, dove si passa dall'estensione totale alla flessione delle più importanti articolazioni coinvolte. Cambia quindi la configurazione delle leve più importanti e soprattutto, la posizione del centro di massa, che risiede vicino al bacino (la parte più pesante del corpo). 

Questo introduce il concetto di corpo articolato: un sistema in cui le distanze tra alcuni segmenti sono dipendenti dalle distanze tra altri segmenti. 

Per tornare all'esempio della tuck handstand, concettualmente otteniamo la posizione semplicemente flettendo le ginocchia e le anche. Ma facendo questo, anche altre lunghezze subiscono l'effetto di questa perturbazione. L'addome passa da una posizione di tenuta in accorciamento a una posizione di tenuta isometrica più in allungamento, e questo avrà un effetto sul posizionamento delle costole e l'attivazione quindi di flessione del torace che caratterizza una full handstand. Non sto dicendo che la verticale tuck vada eseguita a petto aperto, sto dicendo che in quella configurazione, sarà più difficile tenere le attivazioni richieste per la full. Questo perché il centro di massa si è spostato verso la schiena.

Tuttavia il baricentro si è abbassato molto, che è un vantaggio dal punto di vista del torque generato dall'effetto della gravità.

Se l'addome si allunga però, ciò che c'è dietro si accorcerà: si avrà la sensazione di maggiore fatica sulla schiena e sulle spalle, che si troveranno ad aprirsi leggermente per bilanciare geometricamente la configurazione e il centro delle pressioni si sposterà leggermente verso le dita.

A questo punto noterai che anche lo sguardo si sposta, in direzione opposta a quella del centro di pressione.

In pratica, behind this mathematically fascinating symmetry, each joint contributes to the body’s overall mechanical behavior. Muscles generate forces and joint torques that help maintain the configuration, while the contact forces at the hands provide the external support needed to balance against gravity. 

## Eyesight 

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



