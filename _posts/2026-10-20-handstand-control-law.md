---
layout: post
title: "Outside in: embody the theory, take control"
description: "Maintain balance means controlling the centre of pressure, which is the point of application where all the ground reaction forces from the floor converge.
It can only lie within the hand footprint: balance is no longer only about where the body is, but also about where the body is able to push against the ground. The question is: where handstand collapses?"
tags: [handstand, biomechanics, inverted pendulum, control theory, embodiment]
categories: [rigid-body, handstand]
image: /assets/img/cop/og_outside_in.png
date: 2026-10-20
last_modified_at: 2026-12-05
series_order: 5
published: true
---

# Control theory: a negotiation between the body, the environment, the task

To manage gravity, the body uses joint strategies depending on how gross the movement we need to correct is, relying on the ankles, hips and knees. In the case of the handstand, of course, the joint most called upon is the wrists, and this strategy is called **[the wrist strategy](#note-wrist){:#ref-wrist .note-ref}** among several studies of the handstand itself, which have examined how balance is maintained and controlled in the anterior–posterior direction.

So far, we have treated hands as a single point in the space, ignoring their geometry, producing a torque that depends on the [tilt](#note-theta){:#ref-theta .note-ref} $$\theta$$ and on the [distance](#note-h){:#ref-h .note-ref} $$h$$ of the [centre of mass](#note-com){:#ref-com .note-ref} from the wrists, measured along the body. Which means it also depends on how tall you are:

$$
|\tau| = mgh\sin\theta
$$

This is a reasonable result but not the whole picture. Let’s give all this unapologetically mathematical talk a deep, individual, neuromuscular meaning. 

Maintain balance means controlling the *[centre of pressure](#note-cop){:#ref-cop .note-ref}* (CoP), which is the point of application where all the ground reaction forces from the floor converge. 

The centre of pressure comes out of gait analysis and postural studies, but it applies just as well to the handstand. It's the point of contact with the world, the point of passage from passive to active, where gravity goes from being something you endure to something you manage.

The CoP can only lie within the hand footprint. This is where the problem changes character: once the CoP is introduced, balance is no longer only about where the body is, but also about where the body is able to push against the ground (Figure 1).

At every instant, the model is defined by two quantities:

* the position of the **centre of mass (CoM)** relative to the wrists, determining how gravity tends to tilt the body
* the position of the **centre of pressure (CoP)** under the hands, that determines where the ground reaction force acts
{: style="display: block; margin-left: 30px;"}

Handstand is a constant tug-of-war between two points: your CoM (where gravity pulls you down) and your CoP (where the floor pushes you back up through your hands). 

<figure>
  <img src="/assets/img/cop/fig1_com_cop_model.svg" alt="A body sways about the wrist; the centre of mass and the centre of pressure are marked, with their offsets d and c">
  <figcaption>Figure 1 - The two points that tell the whole story: the CoM, where gravity acts, and the CoP, where the floor pushes. When the body drifts the CoP leads it, moving ahead of the CoM or behind it.</figcaption>
</figure>

Usually, writing out the physics of a handstand gets messy because of all the unknown internal forces acting inside the wrist joint, and we saw it in the last post where maths became harsh.

However, we can use a mathematical trick: if we choose the wrist as our pivot point when calculating rotational forces (torques), those unknown joint forces mathematically cancel out. 

In our model, positive shear force is defined toward the fingers, that is, in the direction of the body's horizontal acceleration. Since the model is symmetric, the total load is assumed to be shared equally between the two hands, and all reported values refer to a single wrist.

Around the wrist, gravity pulls the CoM towards the fingers (at horizontal distance $$d = h\sin\theta$$) with a tipping torque $$mg\,d$$, while the ground reaction force pushes up at the CoP (at distance $$c$$) with a counter-torque $$F_y\,c$$. That gives us the rotational equation for angular acceleration $$\ddot{\theta}$$:

$$I_O\ddot{\theta} = mg\,d - F_y\,c$$

where $$I_O$$ is the [moment of inertia](#note-i){:#ref-i .note-ref} about the wrist.

Meanwhile, linear motion links the body’s acceleration to the external forces: 
* horizontally: $$m\ddot{x}_{\text{CoM}} = F_x$$ (with $$\ddot{x}_{\text{CoM}}$$ coming from the geometry of $$\theta$$)
* vertically, $$m\ddot{y}_{\text{CoM}} = F_y - mg$$
{: style="display: block; margin-left: 30px;"}

Combining these lets us isolate $$\ddot{\theta}$$ from the positions of the CoM and CoP—and once we know how the body is accelerating, we can plug that acceleration right back in to solve for the forces and wrist torque.

In practical terms, this means we don't need to measure complex internal muscle tensions to see what is happening. Just by knowing your body’s lean and where you feel pressure under your palms, the model immediately tells us whether you are falling towards the fingers or towards the palm, how fast, and what that move demands from the wrists.

[Four quantities](#note-forces){:#ref-forces .note-ref} are monitored:

* the *vertical force* $$F_y$$ ($$N$$), which supports body weight;
* the *shear force* $$F_x$$, acting parallel to the ground;
* the *resultant force* $$R=\sqrt{F_x^2+F_y^2}$$;
* the *[wrist moment](#note-mw){:#ref-mw .note-ref}* $$M_w$$, representing the torque that must be sustained by the wrist structures and surrounding muscles.
{: style="display: block; margin-left: 30px;"}

# The balance space

Rather than evaluating the equations for only one posture, we solve them across an entire grid of CoM and CoP locations. The result is a map of the balance space (Figure 2), showing how wrist loads shift throughout it and revealing not only whether a posture is dynamically stable, but also how costly it is for the wrists.

To ground the math in a concrete athlete, we start with a reference model:

* Body mass $$m$$: 70 kg (body weight 687 N, 343 N per wrist)
* Wrist-to-CoM distance $$h$$: 1.00 m
* Body height $$H$$: 1.75 m
* Hand length: 20 cm
* Hand footprint: 2 cm behind the wrist to 18 cm in front of it
{: style="display: block; margin-left: 30px;"}

Let us read this map one idea at a time:

#### 1. The white square: where balance lives
{: style="text-align: left;"}

Start with the white square in the middle of the map. It defines the entire region where balance is physically possible, with both CoM and CoP inside the hand footprint (Figure 2):

* To correct a **fall towards the fingers**, the CoP must move in front of the CoM by pressing through the fingers
* To correct a **fall towards the palm**, the CoP must move behind the CoM by loading the heel of the hand
{: style="display: block; margin-left: 30px;"}

Whether you actually have that correction available depends on how much physical room remains between your CoM and the edges of your hand: this geometric boundary turns out to be even more limiting than the raw magnitude of the forces themselves.

<figure>
  <img src="/assets/img/cop/fig2_balance_square.svg" alt="Map of CoM position (horizontal) and CoP position (vertical) with a white square for the hand footprint and the equilibrium diagonal, and four marked states each shown on the hand">
  <figcaption>Figure 2 - The white square. Each point of the map is a pair of positions: how far the CoM is from the wrist (across) and how far the CoP is (up). The strips on the right show four of these pairs on the hand. Both points must lie inside the hand: when balance would need a CoP beyond the fingertips (D), the body falls.</figcaption>
</figure>

#### 2. In static equilibrium, your wrists carry torque (not extra vertical weight)
{: style="text-align: left;"}

Along the dashed diagonal, the CoM sits vertically above the CoP ($$d = c$$) and the body does not accelerate:

$$
F_x = 0
$$

and

$$
M = \frac{mg}{2}c \approx 3.4\ \text{N·m per cm of } c.
$$

Putting the CoP at 9 cm gives about 30.9 N·m per wrist, whereas pushing all the way to the fingertips (18 cm) roughly doubles that to 62 N·m. On the map, the lines of equal wrist moment run horizontally. That tells us the wrist moment depends primarily on the CoP position itself, so even when perfectly balanced, holding farther toward the fingers directly increases the torque your wrists and forearm muscles have to sustain.

#### 3. Away from equilibrium, shear force takes over
{: style="text-align: left;"}

As soon as the CoM and CoP separate, horizontal shear force ($$F_x$$) becomes the key player. Its lines of equal value run parallel to the diagonal $$d = c$$ because, to first approximation, it is the offset between the two positions:

$$
d - c
$$

that drives it:

* zero on the diagonal ($$d = c$$)
* positive when the CoM is ahead of the CoP (tipping toward the fingers)
* negative when the CoM is behind the CoP
{: style="display: block; margin-left: 30px;"}

Near equilibrium, every centimetre of offset adds roughly 2.7 N of shear force per wrist—so a 5 cm offset produces about 14 N, and doubling the offset roughly doubles the shear force too.

#### 4. Vertical force barely flinches
{: style="text-align: left;"}

Interestingly, vertical force ($$F_y$$) is far less sensitive. Across most of the feasible region, it stays close to the static 343 N per wrist, shifting by only a few percent. In other words, big differences in wrist loading come mainly from **wrist moments and shear forces**, not from dramatic swings in vertical force.

To see how balance behaves in motion, we simulate a small nudge from rest towards the fingers: an initial tilt of $$0.04\ \mathrm{rad}$$ (about $$2.3^\circ$$, or roughly 4 cm of horizontal CoM shift). We test four starting CoM positions along the hand and consider a trial a fall if body tilt passes $$0.35\ \mathrm{rad}$$ (about $$20^\circ$$), tracking both the body’s trajectory and the resulting wrist loads (Figure 3).

<figure>
  <img src="/assets/img/cop/fig3_nudge_simulation.svg" alt="Simulated CoM shift and CoP position over two seconds for a 4 cm nudge, with the 15 cm case falling after 1.3 seconds">
  <figcaption>Figure 3 - Simulated nudge. Top: CoM shift from the reference. Bottom: CoP position. The CoP rule is a simple proportional-derivative one, with the CoP limited to the hand; at 15 cm it saturates at the fingertips and the body falls.</figcaption>
</figure>

Three clear takeaways stand out:

* 1, 6, and 10 cm recover cleanly. Their dynamic transients are nearly identical, shear force stays under roughly 6 N per wrist, and the baseline wrist moment simply scales at about 3.4 N·m per centimetre of reference CoM
* 15 cm falls after about 1.3 seconds. Braking the nudge would require moving the CoP to roughly 21 cm—beyond the 18 cm fingertip edge—so the controller saturates and can no longer save the balance
* once a fall begins, the plotted loads lose physical meaning because the model assumes a flat hand on the floor
{: style="display: block; margin-left: 30px;"}

The key lesson here is sharp: failure isn’t caused by excessive force, because the loads remain modest. Failure happens because the needed CoP lies outside the hand footprint—it is a controllability limit, not a strength limit.

# Failure mode: the handstand collapse

A nudge of 4 cm is just one test. How far can the body lean before recovery becomes impossible? What is the **[recoverable balance margin](#note-margin){:#ref-margin .note-ref}**, the largest initial lean from rest that can still be saved? Expressing this limit as horizontal CoM displacement (in centimetres) makes robustness intuitive: it shows how far your CoM can drift from its reference spot and still be brought back inside the hand.

<table style="width: 100%; border-collapse: collapse; background-color: #ffffff; color: #111111; margin: 1.5em 0;">
  <thead>
    <tr style="background-color: #ffffff; border-bottom: 1.5px solid #222222;">
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Reference CoM</th>
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Max recovery towards the fingers</th>
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Max recovery towards the palm</th>
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Wrist moment at reference</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #ffffff; border-bottom: 1px solid #eeeeee;">
      <td style="padding: 8px 4px; background-color: #ffffff;">3 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">15.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">5.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">10.3 N·m</td>
    </tr>
    <tr style="background-color: #ffffff; border-bottom: 1px solid #eeeeee;">
      <td style="padding: 8px 4px; background-color: #ffffff;">8 cm (mid-hand)</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">10.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">10.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">27.5 N·m</td>
    </tr>
    <tr style="background-color: #ffffff; border-bottom: 1px solid #eeeeee;">
      <td style="padding: 8px 4px; background-color: #ffffff;">9 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">9.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">11.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">30.9 N·m</td>
    </tr>
    <tr style="background-color: #ffffff; border-bottom: 1.5px solid #222222;">
      <td style="padding: 8px 4px; background-color: #ffffff;">15 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">3.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">17.0 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">51.5 N·m</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 0.9em; color: #555555; margin-top: -0.8em; margin-bottom: 1.5em;">
  <strong>Table 1.</strong> Recoverable CoM displacement (within ~0.1 cm resolution) and baseline wrist moment per wrist across four reference CoM positions.
</p>

The rule is remarkably clean: your recovery margin towards the fingers matches the distance from your reference CoM to the fingertips, and your margin towards the palm matches the distance to the heel of the hand (Figure 4). Balance is recoverable as long as the CoM can still be pulled back within the hand footprint.

<figure>
  <img src="/assets/img/cop/fig4_recovery_margin.svg" alt="Four hands with the CoM at 3, 8, 9 and 15 cm and the recovery margin on each side">
  <figcaption>Figure 4 - Table 1 as a picture: the margin towards the fingers is the distance from the CoM to the fingertips, the margin towards the palm is the distance to the heel of the hand.</figcaption>
</figure>

* At mid-hand (8 cm): the margins towards the fingers and towards the palm are equal (**10.0 cm** each) at a moderate wrist moment of about **27.5 N·m** per wrist
* Closer to the wrist: wrist moment drops, but recovery room towards the palm shrinks
* Closer to the fingers: wrist moment rises, and recovery room towards the fingers shrinks
{: style="display: block; margin-left: 30px;"}

Once again, the trade-off is clear: *lower wrist load and wider balance margins do not peak at the same posture.*

# Do taller people struggle more in handstands?

In the handbalancing world, ask whether taller people struggle more with handstands and the answer arrives almost before the question finishes—obvious, settled, woven into gym lore. This brings us back to the quiet thread running beneath the whole article: does body height really matter, or are we just looking at a different kind of weather?

As someone who loves learning through experience, I need to measure this rather than merely inherit it. So let’s trace the balance space again through my own coordinates: 47 kg, 150 cm tall, CoM at 0.86 m from the wrist, and a 15 cm hand, measured from the base of the palm to the tip of the middle finger. Keeping the proportions of the reference model, the wrist sits 1.5 cm from the heel, so the footprint goes from −1.5 cm behind the wrist to +13.5 cm at the fingertips. Figure 5 puts the two balance spaces side by side, on the same scale.

<figure>
  <img src="/assets/img/cop/fig5_balance_space_compare.svg" alt="Two maps of the balance space on the same scale, for a 70 kg athlete with a 20 cm hand and a 47 kg athlete with a 15 cm hand, with the white square of the hand footprint, the wrist moment as shading, and a 5 cm offset line with its shear force">
  <figcaption>Figure 5 - The balance space of the two athletes, on the same scale. The white square is the hand footprint, the shading is the wrist moment (same scale for both), the thin magenta lines mark 20 and 40 N·m, and the two dotted lines mark a 5 cm offset between CoM and CoP, with the shear force it produces.</figcaption>
</figure>

On the force side, the discount is immediate: static vertical load drops to around 230 N per wrist, and even reaching all the way to the fingertips (13.5 cm) costs roughly 31 N·m of wrist moment, half of the 62 N·m the 70 kg model pays at its own fingertips. The shear force follows: every centimetre of offset between CoM and CoP adds about 1.8 N per wrist instead of 2.7. At the same time, the white square narrows to a 15 cm window, with 7.5 cm of margin on each side of its centre at 6 cm, and the recovery margins shrink with it (Table 2). A lower CoM also makes the fall take off slightly faster whenever you drift.

<table style="width: 100%; border-collapse: collapse; background-color: #ffffff; color: #111111; margin: 1.5em 0;">
  <thead>
    <tr style="background-color: #ffffff; border-bottom: 1.5px solid #222222;">
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Reference CoM</th>
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Max recovery towards the fingers</th>
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Max recovery towards the palm</th>
      <th style="text-align: left; padding: 8px 4px; background-color: #ffffff;">Wrist moment at reference</th>
    </tr>
  </thead>
  <tbody>
    <tr style="background-color: #ffffff; border-bottom: 1px solid #eeeeee;">
      <td style="padding: 8px 4px; background-color: #ffffff;">2 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">11.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">3.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">4.6 N·m</td>
    </tr>
    <tr style="background-color: #ffffff; border-bottom: 1px solid #eeeeee;">
      <td style="padding: 8px 4px; background-color: #ffffff;">6 cm (mid-hand)</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">7.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">7.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">13.8 N·m</td>
    </tr>
    <tr style="background-color: #ffffff; border-bottom: 1px solid #eeeeee;">
      <td style="padding: 8px 4px; background-color: #ffffff;">7 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">6.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">8.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">16.1 N·m</td>
    </tr>
    <tr style="background-color: #ffffff; border-bottom: 1.5px solid #222222;">
      <td style="padding: 8px 4px; background-color: #ffffff;">11 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">2.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">12.5 cm</td>
      <td style="padding: 8px 4px; background-color: #ffffff;">25.4 N·m</td>
    </tr>
  </tbody>
</table>

<p style="font-size: 0.9em; color: #555555; margin-top: -0.8em; margin-bottom: 1.5em;">
  <strong>Table 2.</strong> Same as Table 1 for the 47 kg model, with the footprint from −1.5 to 13.5 cm. The reference CoM positions are those of Table 1 scaled to the shorter hand.
</p>

The rule is the same, only the hand is smaller: the margin towards the fingers is still the distance from the reference CoM to the fingertips, and the margin towards the palm the distance to the heel. At mid-hand each is 7.5 cm instead of 10 cm, for a wrist moment of 13.8 N·m instead of 27.5 N·m. The result is a handstand that is physically much more economical, yet geometrically much more demanding than the 70 kg model. Put simply, your handstand lives in a regime where strength costs almost nothing, but precision is everything.

Wander from that small frame into the math of height and the picture shifts subtly. Gravitational torque scales with the distance $$h$$ between the wrist and the centre of mass:

$$
\tau_g
=
mgh\sin\theta.
$$

For the same lean angle, a larger $$h$$ asks for more torque. For small angles, horizontal CoM displacement is approximately

$$
d \approx h\theta,
$$

so the same tilt carries the centre of mass farther out when the body is taller. Because the hand footprint remains roughly fixed, a given CoP travel corresponds to a narrower angular span:

$$
\theta_{\max}
\approx
\frac{L_{\text{hand}}}{h},
$$

where $$L_{\text{hand}}$$ is the effective range available to the centre of pressure.

At first glance, this confirms the gym wisdom that tall bodies face a steeper climb. Yet rotational dynamics wander into a slightly different truth. Rotational inertia grows with height as

$$
I_O \approx mh^2.
$$

Combining gravitational torque and inertia gives

$$
\ddot{\theta}
=
\frac{g}{h}\theta,
$$

and a characteristic [instability rate](#note-lam){:#ref-lam .note-ref} of

$$
\lambda
=
\sqrt{\frac{g}{h}}.
$$

As $$h$$ increases, that rate softens: a taller athlete does not necessarily fall faster in angular terms, because rotational inertia grows faster than gravitational torque. What shrinks is not the clock ticking down your reaction, but the angular range that wrist strategy alone can reclaim. Height, then, reshapes the geometry of control more than the speed of the fall itself (Figure 6).

<figure>
  <img src="/assets/img/cop/fig6_height_range.svg" alt="Two bodies of different height, with the same hand, tilting at the same speed; the taller one reaches the fingertip line first">
  <figcaption>Figure 6 - Same hand, different height. Both tilt at the same speed, but the CoM of the taller body leaves the hand at a smaller angle, θ_max ≈ L/h.</figcaption>
</figure>

So it’s not that one person has to work harder than the other: the two models pay a different bill.

The 70 kg model pays in strength. At its fingertips the wrists carry 62 N·m instead of 31, and each wrist supports 343 N instead of 230. In exchange it has room to move: a 20 cm hand, 10 cm of recovery margin on each side at mid-hand, and about 11.5° of tilt before the CoM leaves the hand ($$L_{\text{hand}}/h$$).

The 47 kg model pays in precision. Strength costs almost nothing, but the hand is 15 cm, the margin at mid-hand is 7.5 cm, the tilt range is about 10°, and the fall takes off a little faster: its time constant is 0.30 s instead of 0.32 s, leaving slightly less time for a correction that, as we saw in the previous post, already arrives about 0.2 s late.

This is why advice cannot simply be copied from one body to another: “push harder” and “be more precise” are different jobs. We need to understand our own model, measure our own numbers (mass, distance of the CoM, size of the hand) and adopt control strategies that fit them: build good hypotheses about our world, and test them with the most efficient tools we have.

This post is part of [*the rigid body hypothesis*](https://www.slowconvergence.com/blog/series/).
[Next post →] Coming soon

### Toolbox: nuts and bolts

<div class="note" id="note-tau" markdown="1">
**Wrist torque ($$\tau$$).** The turning effect, in N·m, that the muscles around the wrists produce to answer the one gravity produces about them. In this model it is the only thing the body can actively control: by pressing the fingers or the palm it moves the point where the floor pushes, and that changes the torque. The previous posts showed how large it must be for a body in balance, $$|\tau| = mgh\sin\theta$$; here the question is how the body manages to produce it. [↩](#ref-tau){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-theta" markdown="1">
**Tilt ($$\theta$$).** The angle, in radians, between the body axis and the vertical. It is zero when the CoM sits exactly above the wrists. Here it is positive when the body leans towards the fingers, that is, towards the back: a positive tilt is corrected by pressing the fingers, a negative one by pressing the palm. For small angles $$\sin\theta \approx \theta$$, which is why the horizontal position of the CoM can be written $$d \approx h\theta$$. [↩](#ref-theta){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-h" markdown="1">
**Distance of the centre of mass ($$h$$).** How far the CoM is from the wrists, in metres, measured along the body and not vertically. It sets the lever arm of gravity, $$h\sin\theta$$: for the same tilt, a larger $$h$$ asks for more torque and carries the CoM farther out. For the 70 kg reference athlete $$h = 1.00$$ m; for the 47 kg athlete of the last section it is 0.86 m. [↩](#ref-h){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-com" markdown="1">
**Centre of mass (CoM).** The point where the whole mass of the body can be considered concentrated: gravity acts there as a single arrow. Its horizontal position relative to the wrist is $$d = h\sin\theta$$, and it is what tells how gravity tends to tilt the body. In a real body it is not a fixed point: it shifts whenever a joint moves, which is exactly what this rigid model leaves out. [↩](#ref-com){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-cop" markdown="1">
**Centre of pressure (CoP).** The point under the hand where the whole ground reaction force can be considered applied. Its position relative to the wrist is $$c$$, and it can only lie within the hand footprint, from the heel to the fingertips. Pressing the fingers moves it towards the fingers, pressing the palm moves it towards the heel: this is the only lever the nervous system has in the wrist strategy. When $$c = d$$ the CoP sits right under the CoM and the body does not accelerate. [↩](#ref-cop){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-wrist" markdown="1">
**Wrist strategy.** A way of keeping balance in which the correction is made only at the wrists, with the rest of the body held still. The body behaves as one rigid stick and the nervous system modulates where it presses on the ground. The studies cited below found it to be the most commonly used by experienced handbalancers, though not the only one: shoulders and hips can contribute too, and relaxing this assumption is the subject of Part B of the series. [↩](#ref-wrist){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-i" markdown="1">
**Moment of inertia ($$I_O$$).** How much the body resists changes in its rotation about a point, here the wrists, in kg·m²: the rotational counterpart of mass. It depends not only on how much mass there is but on how far it sits from the pivot. In the rotational equation it is the factor that turns a net torque into an angular acceleration. For a point mass at distance $$h$$ it is approximately $$mh^2$$, a simplification used in the last section. [↩](#ref-i){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-forces" markdown="1">
**Forces at the wrist ($$F_y$$, $$F_x$$, $$R$$).** The ground pushes back on each hand with a force that can be split in two. The vertical force $$F_y$$ (N) supports body weight: about half of it per wrist in a balanced handstand. The shear force $$F_x$$ acts parallel to the ground and is positive towards the fingers; it is what accelerates the CoM horizontally. The resultant $$R = \sqrt{F_x^2 + F_y^2}$$ is the total load on the hand. All values refer to a single wrist. [↩](#ref-forces){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-mw" markdown="1">
**Wrist moment ($$M_w$$).** The torque, in N·m, that the wrist structures and the surrounding muscles must sustain: it measures how costly a posture is for the joint. In a balanced handstand it depends mainly on where the CoP is, about 3.4 N·m for every centimetre for the 70 kg reference athlete, which is why holding farther towards the fingers costs more. [↩](#ref-mw){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-margin" markdown="1">
**Recoverable balance margin.** The largest initial lean from rest, expressed as horizontal CoM displacement in centimetres, from which the body can still be brought back. It is a measure of robustness: how far the CoM can drift from its reference position and still be pulled back within the hand. Towards the fingers it equals the distance from the reference CoM to the fingertips, towards the palm the distance to the heel of the hand. [↩](#ref-margin){:.note-back aria-label="Back to the text"}
</div>

<div class="note" id="note-lam" markdown="1">
**Instability rate ($$\lambda$$).** For a point mass at distance $$h$$ with no control, a small tilt grows as $$e^{\lambda t}$$, with $$\lambda = \sqrt{g/h}$$ in s⁻¹: it is the rate at which the fall takes off. It is not the natural frequency $$\omega_n$$ of the controlled body met in the previous post. Since $$\lambda$$ decreases as $$h$$ grows, a taller athlete does not fall faster in angular terms. [↩](#ref-lam){:.note-back aria-label="Back to the text"}
</div>

#### Sources and references

- Medicine & Science in Sports & Exercise - [*Strategies for maintaining a handstand in the anterior-posterior direction*](https://pubmed.ncbi.nlm.nih.gov/11445766/){:target="_blank" rel="noopener noreferrer"}
- Loughborough repository - [*Control strategy for a hand balance*](https://repository.lboro.ac.uk/articles/journal_contribution/Control_strategy_for_a_hand_balance/9630269){:target="_blank" rel="noopener noreferrer"}
- Figures 1–6: *Generated with Claude (Anthropic) for* [*Slow Convergence*](https://www.slowconvergence.com/){:target="_blank" rel="noopener noreferrer"}
