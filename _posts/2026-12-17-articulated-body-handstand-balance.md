---
layout: post
title: "Disassembling handstand"
description: "The inverted pendulum works as long as the body is one straight, symmetric stick. What happens to the model when the joints start to move? A tour of the handstand, joint by joint, from the hand to the feet."
tags: [handstand, biomechanics, inverted pendulum, articulated body, embodiment]
categories: [articulated-body, handstand]
image:
  path: /assets/img/articulated/og_disassembling.png
  width: 1200
  height: 630
  alt: "A handstand taken apart into its joints"
date: 2026-12-17
last_modified_at: 2026-12-17
series_part: B
series_order: 1
published: false
---

# When the inverted pendulum is not enough

At some point the inverted pendulum stops being enough. The realisation is twofold:

* *theoretical*, because a model only works inside its domain;
* *empirical*, because in practice you eventually step outside that domain, the one in which the handstand was represented, studied and analysed as an inverted pendulum.

The pendulum works very well under two conditions:

* the weight is shared by **two arms**, symmetrically;
* the body is **one rigid stick**: the [other joints](#note-joints){:#ref-joints .note-ref} are assumed to be held still, so that the torques they could produce stay out of the equations.
{: style="display: block; margin-left: 30px;"}

What happens to the model when one of these conditions no longer holds? A well-known study of twelve experienced gymnasts gives a sense of how far the pendulum goes: the wrist strategy alone covered about 88% of the time in an unperturbed handstand and about 76% when the gymnasts were perturbed, with the elbow taking most of the rest (Blenkinsop et al., 2017). The pendulum is a very good first approximation. It is not the whole story.

# Symmetry: one hypothesis, not two

The first condition to fall is symmetry. The model lives in the sagittal plane, the side view, and it cannot say anything about what happens between the two hands.

The most common case is one arm pushing more than the other (Figure 1). In my practice it shows up most when I am tired: the weaker arm gives in first and the whole body leans toward the side that carries more. I do not have a source for the cause, and I would not reduce it to fatigue alone: handedness and habit are likely candidates too.

What is certain is that the model is not suddenly unpredictable. It simply says nothing: the problem has moved to the frontal plane, which a sagittal model cannot describe.

<figure>
  <img src="/assets/img/articulated/fig11_asymmetry.svg" width="580" height="392" alt="Front view of a handstand. Left: equal forces from the floor on the two hands. Right: the body leans to one side and that hand takes a larger force.">
  <figcaption>Figure 1. Front view. When one arm takes more of the load the body leans toward that side: a situation the sagittal model cannot describe.</figcaption>
</figure>

This one is not solved with mechanics but with training: building the posture that lets you resist fatigue. So let us set it aside, and look at the joints.

# What does it cost to stay still?

So far we assumed that holding all the other joints still costs nothing, and we kept the concept of torque only at the wrists. The rigid body model does not say that the other joint torques are zero. It says that the muscles manage to lock the joints and that we do not care how much that costs.

That cost is real. Building a body that behaves like a good pendulum takes years of practice, and the model starts to fail in two situations:

* the shape you are looking for is not the straight handstand with legs together;
* you are letting the technique get dirty.
{: style="display: block; margin-left: 30px;"}

# Breaking the line

Here the muscles that hold the joints stop doing their job. The hips close, the back opens: the core stops stabilising, the pelvis tilts forward (an [anterior tilt](#note-tilt){:#ref-tilt .note-ref}), the lower ribs open ([rib flare](#note-flare){:#ref-flare .note-ref}) and the body curves into what handstanders call the *banana*.

In the first post we introduced the idea of an [articulated body](#note-artic){:#ref-artic .note-ref}: a set of segments, each approximated as rigid, connected by joints. The distances between points of the *same* segment stay constant; the distances between points of *different* segments change with the joint angles. And since the centre of mass is the weighted average of the segments, it moves every time a joint does.

In the last post we already saw that the hand, first reduced to a point, has its own geometry, and that this adds a dimension to the forces and defines a centre of pressure. Now we go one step further and take the body apart, joint by joint. Seen as a chain of segments, the body is connected at the wrists, elbows, shoulders, hips, knees and ankles, with the trunk acting as a flexible link between shoulders and hips.

In a handstand, these joints take part in a neat alternation of flexion and extension. Let us go through them from the ground up.

## The hand

Under the wrist, the hand is a small mechanism of its own, made of:

* the carpometacarpal (CMC) joints, at the base of the palm;
* the metacarpophalangeal (MCP) joints, the knuckles;
* the proximal and distal interphalangeal joints (PIP and DIP) of the fingers;
* the palm itself.
{: style="display: block; margin-left: 30px;"}

The fingers are what makes pushing toward the back possible, and the palm what makes pushing toward the belly possible. The centre of pressure can travel only as far as this structure lets it (Figure 2). The hand joints have no single "correct" position in a handstand: they are the ones that absorb all the adaptations of the rest of the body.

<figure>
  <img src="/assets/img/articulated/fig01_hand.svg" width="580" height="330" alt="Side view of a hand on the floor with the CMC, MCP, PIP and DIP joints highlighted, and the range of travel of the centre of pressure from the palm to the fingertips.">
  <figcaption>Figure 2. The hand, taken apart. The centre of pressure can move between the heel of the hand and the fingertips: the joints highlighted are the ones that make that travel possible.</figcaption>
</figure>

## The wrist: extended

The wrists are the most loaded joint and the first contact with the floor. In our first model they were the pivot for all the forces. Their job is to keep the shoulders over the hands.

What decides the fall is not the wrist angle alone, but where the centre of mass sits relative to the base of support. If it drifts toward the fingers, you answer by pressing the fingers; if it drifts toward the palm, by pressing the palm (Figure 3). By "wrist angle" I mean the angle between the forearm and the hand, in the sagittal plane: a more open angle shifts the shoulders toward the back, a more closed one toward the belly. It does not have to be perfectly perpendicular, it has to be right.

<figure>
  <img src="/assets/img/articulated/fig02_wrist.svg" width="580" height="392" alt="Three straight bodies pivoting at the highlighted wrist: centre of mass toward the belly, over the hands and toward the back, with the answering torque of the wrist.">
  <figcaption>Figure 3. The wrist. It is the pivot of the model and the place where the answer to gravity is produced.</figcaption>
</figure>

## The elbows: extended

Straight elbows are the watchword of handstands. Extending the elbow is a job for the triceps, but a straight arm also lets the load go through the bones instead of the muscles. When the elbow bends, it moves away from the line between wrist and shoulder, and that distance becomes a lever arm the triceps has to hold (Figure 4).

The elbows also point forward, in the direction you are facing. That rotation does not happen at the elbow: it is an external rotation of the humerus, at the shoulder, and the elbow crease simply follows. It is the shoulder, not the elbow, that makes it possible.

<figure>
  <img src="/assets/img/articulated/fig03_elbow.svg" width="580" height="370" alt="Left: extended elbow with the load through the bones. Middle: flexed elbow with a lever arm the triceps must hold. Right: front view of the arms, with the external rotation starting at the shoulders.">
  <figcaption>Figure 4. The elbow. A bent elbow creates a lever arm; the forward rotation of the elbow crease starts at the shoulder.</figcaption>
</figure>

## The shoulders: flexed

The shoulders are open: not too much, not too little. Open means a shoulder flexion close to 180°, with the arms beside the ears. They are open, they breathe, but they are active. You push up through the ground to create space in the joint, without leaning on all the mobility you have: that does not do the joint any good, especially if you do not have enough strength to hold it.

In terms of the model, the shoulder angle decides where the trunk and the legs sit relative to the arms. If the shoulders close, the trunk goes toward the belly; if they open past the line, it goes toward the back. In both cases the centre of mass moves (Figure 5), and with it the point where you have to push.

<figure>
  <img src="/assets/img/articulated/fig04_shoulder.svg" width="580" height="392" alt="Three bodies with vertical arms: shoulder closed (centre of mass toward the belly), in line (over the hands) and past the line (toward the back).">
  <figcaption>Figure 5. The shoulder. Closing or opening the angle tilts the trunk and legs relative to the arms, and the centre of mass goes with them.</figcaption>
</figure>

A note on the centre of pressure. In quasi-static equilibrium the centre of pressure sits right under the centre of mass. If the shoulders open to compensate for the legs, the centre of pressure does not necessarily move toward the fingers: that happens only if the projection of the centre of mass moves forward.

## The thorax

The trunk is not a joint, but it is not a rigid link either. What matters in a handstand is the position of the ribcage relative to the spine. Here the abdominals do the work: they keep the ribs down and in, so that the trunk does not arch. When they let go, the ribs open (rib flare) and the lower back arches (Figure 6).

<figure>
  <img src="/assets/img/articulated/fig05_thorax.svg" width="580" height="424" alt="Close-up of the trunk. Left: ribs held in line by the abdominals. Right: lower ribs open toward the belly side and the back arches.">
  <figcaption>Figure 6. The thorax. Controlled ribs keep the trunk straight; rib flare is the first sign of the banana.</figcaption>
</figure>

## The pelvis and the hips

The pelvis is the link between trunk and legs, and its tilt decides whether the line stays straight. With a posterior tilt, trunk and legs share one line; with an anterior tilt, the lower back arches, the ribs follow and the banana appears (Figure 7).

<figure>
  <img src="/assets/img/articulated/fig06_pelvis.svg" width="580" height="414" alt="Close-up of the pelvis as a tilted bar through the hip. Left: posterior tilt, trunk and legs in one line. Right: anterior tilt, the lower back arches.">
  <figcaption>Figure 7. The pelvis. An anterior tilt arches the lower back and takes the line away from the straight stick of the model.</figcaption>
</figure>

The hips are extended and slightly externally rotated. Their extension is what keeps the legs in line with the trunk; when the hip closes, the legs fold toward the belly and drag the centre of mass with them (Figure 8).

<figure>
  <img src="/assets/img/articulated/fig07_hip.svg" width="580" height="392" alt="Left: extended hip, legs in line with the trunk. Right: closed hip, legs folded toward the belly.">
  <figcaption>Figure 8. The hip. Closing it moves a heavy mass, the legs, away from the line, and the centre of mass moves with it.</figcaption>
</figure>

## The knees: extended

Straight legs. When the knees bend, the feet go toward the back and the lower legs, with a little of their weight, change the position of the centre of mass: it gets a bit lower and shifts (Figure 9).

<figure>
  <img src="/assets/img/articulated/fig08_knee.svg" width="580" height="392" alt="Left: extended knee, legs in line. Right: flexed knee, feet toward the back and the centre of mass slightly lower.">
  <figcaption>Figure 9. The knee. A small bend moves a small mass, but it is enough to shift the centre of mass.</figcaption>
</figure>

## Ankles and toes: plantar flexed

In handstand jargon, the foot is pointed. It is the joint farthest from the ground, so its effect on the centre of mass is the smallest: a flexed foot changes the position of the centre of mass only slightly (Figure 10). It matters mostly for the line, and for how the legs feel.

<figure>
  <img src="/assets/img/articulated/fig09_ankle.svg" width="580" height="420" alt="Close-up of the lower leg and foot. Left: pointed foot continuing the leg. Right: flexed foot folded toward the belly.">
  <figcaption>Figure 10. The ankle. Pointed or flexed, the effect on the centre of mass is small: the foot is light and far from the pivot.</figcaption>
</figure>

# Not in a full, legs together

As the practice progresses, the model fails for a second reason: the other figures of the discipline *require* you to account for the torques of the other joints.

Think of a tuck, where you go from total extension to flexion of the main joints (Figure 11). The configuration of the levers changes, and above all the position of the centre of mass, which sits near the pelvis, the heaviest part of the body.

<figure>
  <img src="/assets/img/articulated/fig10_tuck.svg" width="580" height="392" alt="A full handstand and a tuck handstand side by side. In the tuck the hips and knees fold, the hips travel back and the centre of mass is closer to the wrists: the distance h gets shorter.">
  <figcaption>Figure 11. Full and tuck. Folding the hips and knees brings the centre of mass closer to the wrists: the distance <em>h</em> shrinks.</figcaption>
</figure>

Lowering the centre of mass reduces the gravitational torque at the same tilt, since the lever arm is $$h\sin\theta$$ and $$h$$ is shorter. That is an advantage. But it also reduces the moment of inertia, roughly $$mh^2$$, and in the previous post we saw that the instability rate is

$$
\lambda = \sqrt{\frac{g}{h}}
$$

so a smaller $$h$$ means a larger $$\lambda$$: the body falls faster. A tuck needs less torque, but leaves you less time to react.

In my experience a tuck also changes what the rest of the body has to do. The abdominals go from being held shortened to being held isometrically in a more lengthened position, and that makes it harder to keep the rib control of the full handstand. I am not saying a tuck should be done with open ribs: only that, in that configuration, the activations of the full are harder to keep. What is behind the abdomen shortens, and I feel more effort in the back and shoulders, which tend to open slightly to balance the configuration geometrically. These are my sensations, not a result from the literature.

# Eyesight

There is one more thing that changes with the configuration: the gaze. The literature is clear on two points: neck flexion impairs handstand performance, and closing the eyes decreases stability (McDonald et al., 2025, summarising Asseman and Gahéry and other studies). Beyond that, I notice that when I change configuration my gaze moves too, apparently in the opposite direction of the centre of pressure. That is only my own observation, I have not found any study that supports or contradicts it, and it deserves a proper test.

# What is next

Taking the handstand apart shows what the pendulum was hiding: not a stick, but a chain of joints, each one with its own job and its own cost, all of them contributing to where the centre of mass sits. The next step is to build a model that keeps that chain.

This post is the first of *[the articulated body hypothesis](https://www.slowconvergence.com/blog/series/#part-b)*, Part B of the series, which picks up where [the rigid body hypothesis](https://www.slowconvergence.com/blog/series/#part-a) ends.
[Next post →] Coming soon

### Toolbox: nuts and bolts

<div class="note" id="note-joints" markdown="1">
**Other joints.** The rigid body model does not say that the torques of the elbows, shoulders, hips and the rest are zero. It says that the muscles manage to lock those joints, and that the cost of doing so is not part of the model. This is the thesis of the section "What does it cost to stay still?". [↩](#ref-joints){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-artic" markdown="1">
**Articulated body.** A set of segments, each approximated as rigid, connected by joints. Distances between points of the same segment do not change; distances between points of different segments change with the joint angles. The centre of mass is the mass-weighted average of the segments, so it moves whenever a joint moves. [↩](#ref-artic){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-tilt" markdown="1">
**Pelvic tilt.** The rotation of the pelvis in the sagittal plane. In an anterior tilt the front of the pelvis rotates toward the feet and the lower back arches; in a posterior tilt it rotates the other way and the lower back flattens. In a handstand, "toward the feet" is upward. [↩](#ref-tilt){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-flare" markdown="1">
**Rib flare.** The lower ribs opening toward the front of the body, usually together with an arched lower back, when the abdominals stop controlling the ribcage. [↩](#ref-flare){:.note-back aria-label="Back to the text"}
</div>

#### Sources and references

- Royal Society Open Science - [*Balance control strategies during perturbed and unperturbed balance in standing and handstand*](https://pmc.ncbi.nlm.nih.gov/articles/PMC5541526){:target="_blank" rel="noopener noreferrer"} (Blenkinsop, Pain and Hiley, 2017)
- Motor Control - [*Control strategy for a hand balance*](https://repository.lboro.ac.uk/articles/journal_contribution/Control_strategy_for_a_hand_balance/9630269){:target="_blank" rel="noopener noreferrer"} (Yeadon and Trewartha, 2003)
- Medicine & Science in Sports & Exercise - [*Strategies for maintaining a handstand in the anterior-posterior direction*](https://pubmed.ncbi.nlm.nih.gov/11445766/){:target="_blank" rel="noopener noreferrer"} (Kerwin and Trewartha, 2001)
- Frontiers in Sports and Active Living - [*Biomechanical analyses of the handstand: a systematic review*](https://pmc.ncbi.nlm.nih.gov/articles/PMC12745452/){:target="_blank" rel="noopener noreferrer"} (McDonald, Baker, Gu and Ugbolue, 2025)
- Asseman and Gahéry - [*Effect of head position and visual condition on balance control in inverted stance*](https://www.researchgate.net/publication/8060445_Effect_of_head_position_and_visual_condition_on_balance_control_in_inverted_stance){:target="_blank" rel="noopener noreferrer"}
- Figures 1–11: *Generated with Claude (Anthropic) for* [*Slow Convergence*](https://www.slowconvergence.com/){:target="_blank" rel="noopener noreferrer"}
