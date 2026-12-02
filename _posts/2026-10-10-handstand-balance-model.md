---
layout: post
title: "Handstand balance: modelling the problem"
image:
  path: /assets/img/handstand-physics-balance-model.png
  width: 1200
  height: 630
  alt: "Single rigid-body model of a handstand, seen from the sagittal plane"
description: "Just like everything else on Earth, handstands are bound by gravity, and being upside down makes it way more annoying. In biomechanics and balance dynamics studies, handstands are described by a very simple initial model."
tags: [handstand, biomechanics, movement, balance, movement, models]
categories: [rigid-body, handstand]
date: 2026-10-10
last_modified_at: 2026-01-12
series_order: 1
---

## Why this blog?

Just like everything else on Earth, handstands are bound by gravity, and being upside down makes it way more annoying.

In my early years, my approach to the practice was very mechanical: I wanted to understand handstands as if they were a physics problem to solve - a problem of finding the right configuration within the gravitational field. It won’t come as a surprise to say that understanding the physics behind a handstand wasn’t much help in understanding how to actually learn it. Maybe, since I couldn’t rely on experience, I wanted to make sense of it intellectually first.

Yet, what people generally say about handstands sound similar to what my Physics I professor said on the first day of the course:
*"Sorry if this first lecture may sound complicated. Physics has no beginner level."*

Like in physics, in handbalancing the barrier to entry is high, and progress demands an immediate reckoning with your capabilities: if you’re not confident with the exercise demand, the initial gap between where you are and your goal is huge, and closing that gap usually takes a very long time. Maybe that was the point of contact that, subconsciously, pushed me to adopt the same lens for both things.

Therefore, the aim of this blog is neither to provide a method for practicing handstands nor to teach how to perform them. What follows is a diary of the conceptual rabbit hole I have been exploring during the journey.

Sure, observing the phenomenon and describing the underlying principles that make it possible can be somewhat reassuring. Although my mind doesn't love them, formulas help a lot to support and clarify what often exists only in our mind as a confused cloud. I tend to be an anxious person, and when irrational fears creep into my mind, I like to keep them in check by using numbers to anchor myself in reality. Almost always, I find that the anxiety was only in my head, not in the facts. 

The same applies to finding motivation in others' experiences. Finding reassurance in one thing or another depends on how a person is wired. 

In both cases, in handstands, time spent practicing is a decisive variable in reaching one's goal. For this reason, it's important to go across this journey with the right amount of self-denial.
And a bit of rage.

## A first model of handstand balance

We can also admit that a strict handstand (a two-hand handstand with legs together) has a fairly simple physical model built around:

* the concept of [centre of mass](#note-com){:#ref-com .note-ref} ($$CoM$$): the point where the whole mass of a body can be considered concentrated, and which moves like a single particle subject to the total external force.
* the Newton’s second law, $$\sum \mathbf{F} = m\mathbf{a}_{CoM}$$, which states that a body experiences a force equal to the product of its mass and the acceleration due to gravity.
{: style="display: block; margin-left: 30px;"}

If the centre of mass were directly above the center of the hands, the hands would have to produce an upward, vertical push equal and opposite to the downward force produced by gravity on the center of mass. 

In reality, the position of the center of mass is subject to physiological swings, and gravity will produce a turning effect (a torque) about the wrists (the [pivoting point](#note-pivot){:#ref-pivot .note-ref})

$$
mgh \sin\theta
$$

being $$\theta$$ the [tilt angle](#note-theta){:#ref-theta .note-ref}.

Newton's second  law expressed in rotational form is by definition the product of the [moment of inertia](#note-inertia){:#ref-inertia .note-ref} of the body and the [angular acceleration](#note-alpha){:#ref-alpha .note-ref} of the system

$$
\sum M_{O} = I_{O}\,\alpha
$$

When we hold a handstand, we want no accelerations, meaning that the wrists must produce a [torque](#note-torque){:#ref-torque .note-ref} that counteract the effect of gravity (Figure 1):

$$
mgh \sin\theta+\tau = 0 \Rightarrow mgh \sin\theta = - \tau 
$$

<figure>
  <img src="/assets/img/basic_model/fig1_rigid_body_model.svg" width="580" height="340" alt="A straight body leaning by an angle theta from the vertical and pivoting at the wrists. Gravity acts on the centre of mass, at distance h from the pivot, and tips the body; the wrists answer with an equal and opposite torque, tau.">
  <figcaption>Figure 1. The model seen from the side. Gravity acts at the centre of mass and tips the body about the wrists; the wrists must answer with an equal and opposite torque (the tilt is exaggerated).</figcaption>
</figure>

The point is not to define that this torque from wrists exist, but to understand how it's built and make it possible to balance on hands.

In a first mainstream simplification, we say that when we're falling toward our back, we press with our fingers to generate a force opposite to the fall, and when we're falling toward our stomach, we press with our palms for the same goal. How hard, for how long, and with which exact spot on the hand are all the questions that essentially describe the art of handbalancing.

This is what moves us from a purely explanatory level to the actual experience of how you work with your hands, and on your hands and it makes the work more captivating. This is the deeply experiential, not spelled out part, and complexity is part of the game.

Actually, being upside down is not what we evolved for, and I'm fascinated by its ability to reorganize and adapt, even when faced with such an unusual, functionally useless, mentally draining and frustrating task.

## Understanding models 

What we just did above is describe a problem through a model - a simplified formalization of a real phenomenon, expressed in a language that can be analyzed and that retains only the relevant variables, and that works only under certain conditions. 

Therefore, when we use a model, we also:

* choose the level of abstraction: we need to determine which variables are relevant;
* make assumptions: models are valid only within the domain they were built for - if reality departs from these assumptions, the model must be revised.
{: style="display: block; margin-left: 30px;"}

For the model above, we have implicitly done these assumptions:

* the handstand system is perfectly symmetrical, meaning the two arms pushing with the same force and in the same direction
* the human body is a single [rigid body](#note-rigid){:#ref-rigid .note-ref}, an idealisation in which the distance between any two points of the body stays constant
* the problem is the two arm straight handstand 
* the stationarity: acceleration is zero and the wrists torque is constant and perfectly equal and opposite to the gravity torque 
{: style="display: block; margin-left: 30px;"}

In practice, we first assumed that the elbows, shoulders, pelvis, and knees are completely straight and still (Figure 2) and don't influence the position of the centre of mass, meaning the athlet of the model is a very good athlet (you know if you know).

<figure>
  <img src="/assets/img/basic_model/fig2_rigid_vs_articulated.svg" width="580" height="320" alt="Left: the real body with elbow, shoulder, hip and knee joints, whose movement shifts the centre of mass. Right: the model, one straight rigid segment with the centre of mass fixed on it.">
  <figcaption>Figure 2. From the real, articulated body to the model: one straight segment, with joints that do not move.</figcaption>
</figure>

Furthermore, we assumed looking at the handstand from the side view, which in anatomy and biomechanics is the sagittal plane (Figure 3). This is where the movement of the center of mass occurs, describing the tilt angle.

<figure>
  <img src="/assets/img/basic_model/fig3_body_planes.svg" width="580" height="340" alt="A vertical body axis with the frontal, transverse and sagittal planes through it. The sagittal plane is highlighted, with an arrow showing the side view perpendicular to it.">
  <figcaption>Figure 3. Anatomical planes. The model lives in the sagittal plane, the one we see when we look at the handstand from the side.</figcaption>
</figure>

Finally, we set the acceleration of the system to zero, which is in contrast with the center-of-mass movements we described. In reality, it is never truly zero, even when the movements are very subtle, and the difference between the torque generated by the wrists and that produced by gravity is what causes the oscillations and can lead to a fall.

In reality, in fact, the handstand is not a system defined by two equal and opposite forces, but by one force that varies according to the system's configuration in the gravitational field, and the other that must sense, interpret, and respond to these variations in a process that will take a certain amount of time (Figure 4).

<figure>
  <img src="/assets/img/basic_model/fig4_ideal_vs_real.svg" width="580" height="220" alt="Two plots of torque against time. In the model, gravity torque and wrist torque are constant, equal and opposite. In reality the gravity torque oscillates and the wrist torque follows it with a delay; the gap between the two is the net torque.">
  <figcaption>Figure 4. In the model the two torques are equal and opposite at every instant. In reality the response comes late, and the shaded gap is the net torque that accelerates the body.</figcaption>
</figure>

Handstands aren't just about mechanics: it's a matter of timing, too.

___

## Toolbox: nuts and bolts

<div class="note" id="note-com" markdown="1">
**Centre of mass (CoM).** The point where the whole mass of the body can be considered concentrated: under the total external force, the body moves as a single particle placed there would. This is why, in the model, gravity can be drawn as one arrow applied at the CoM, and why what matters is where the CoM sits relative to the wrists: its height $$h$$ above them and how far it drifts sideways as the body tilts. In a real body the CoM is not a fixed anatomical point: it shifts every time a joint moves (Figure 2), which is exactly what the model leaves out. [↩](#ref-com){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-pivot" markdown="1">
**Pivot.** The fixed point about which the body rotates: here, the wrists. Torques are always computed about a point, and choosing the pivot has a practical advantage: a force applied exactly there has zero lever arm, so the unknown forces at the hands drop out of the equation. For now the hands are a single point; in later posts their size becomes essential, because it limits how far the push can move. [↩](#ref-pivot){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-theta" markdown="1">
**Tilt angle ($$\theta$$).** The angle between the body axis and the vertical, measured in radians. It is zero when the CoM sits exactly above the pivot, and it is the only variable needed to describe the configuration of the model. In the figures it is positive when the body leans to the right. For small angles $$\sin\theta \approx \theta$$, an approximation we will use later to simplify the equations. [↩](#ref-theta){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-inertia" markdown="1">
**Moment of inertia ($$I_O$$).** A measure of how much a body resists changes in its rotation about a given point: the rotational counterpart of mass, in kg·m². It depends not only on how much mass there is but on where it is: the same mass spread farther from the pivot is harder to start or stop rotating. In $$\sum M_{O} = I_{O}\,\alpha$$ it is the factor that turns a net torque into an angular acceleration. [↩](#ref-inertia){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-alpha" markdown="1">
**Angular acceleration ($$\alpha$$).** How fast the angular velocity changes over time, in rad/s². It is zero only when the body does not rotate, or rotates at constant speed. In a handstand it measures the imbalance: when gravity and wrists do not exactly cancel, the net torque produces an $$\alpha$$ different from zero, and the body starts to rotate. Setting $$\alpha = 0$$ is the stationarity assumption listed above, and much of this series is about what happens when it does not hold. [↩](#ref-alpha){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-torque" markdown="1">
**Control torque ($$\tau$$).** A torque is the turning effect of a force about a point: the force times its lever arm, in N·m. Gravity produces one about the wrists; the control torque is the one produced by the muscles to answer it. The difference is that this one is not given: the nervous system has to generate it, moment by moment. The minus sign in $$mgh \sin\theta = -\tau$$ says that the two torques point in opposite directions, not that one of them is negative. [↩](#ref-torque){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-rigid" markdown="1">
**Rigid body.** An idealisation in which the distance between any two points of the body stays constant: nothing deforms, and the body can only translate and rotate. In biomechanics the human body is often modelled this way because it reduces a system of many joints to a handful of variables. Here it means that elbows, shoulders, pelvis and knees stay straight and still, so the whole body behaves as one stick (Figure 2). The price is that any adjustment made at the joints is invisible to the model: relaxing this assumption is the subject of Part B of the series, the articulated body. [↩](#ref-rigid){:.note-back aria-label="Back to the text"}
</div>

/* ---------- Concept notes ---------- */

/* Concept links inside the text: ink colour with a dotted underline,
   so the accent blue stays reserved for external and navigation links. */
.post-content a.note-ref {
  color: inherit;
  text-decoration: none;
  border-bottom: 1px dotted $grey-color;

  &:visited {
    color: inherit;
  }

  &:hover,
  &:focus {
    color: $link-hover-color;
    border-bottom-color: $link-hover-color;
  }
}

/* Back-to-text arrow at the end of each note */
.post-content a.note-back {
  text-decoration: none;
  margin-left: 0.3em;
}

/* The note you just jumped to gets a thin accent rule */
.post-content .note:target {
  border-left: 2px solid $link-color;
  padding-left: 0.8rem;
  margin-left: -0.8rem;
}

This post is part of *[the rigid body hypothesis](https://www.slowconvergence.com/blog/series/).
[Next: a more accurate handstand balance model →](https://www.slowconvergence.com/straight-two-arm-handstand-model/)* 

#### Sources and references

- Royal Society Open Science - [*Balance control strategies during perturbed and unperturbed balance in standing and handstand*](https://doi.org/10.1098/rsos.161018){:target="_blank" rel="noopener noreferrer"} ([open access](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5541526/){:target="_blank" rel="noopener noreferrer"})
- Medicine & Science in Sports & Exercise - [*Strategies for maintaining a handstand in the anterior-posterior direction*](https://pubmed.ncbi.nlm.nih.gov/11445766/){:target="_blank" rel="noopener noreferrer"}
- Loughborough repository - [*Control strategy for a hand balance*](https://repository.lboro.ac.uk/articles/journal_contribution/Control_strategy_for_a_hand_balance/9630269){:target="_blank" rel="noopener noreferrer"}
- Gait & Posture - [*Human balance and posture control during standing and walking*](https://doi.org/10.1016/0966-6362(96)82849-9){:target="_blank" rel="noopener noreferrer"}
- Figures 1–4: *Generated with Claude (Anthropic) for* [*Slow Convergence*](https://www.slowconvergence.com/){:target="_blank" rel="noopener noreferrer"}
