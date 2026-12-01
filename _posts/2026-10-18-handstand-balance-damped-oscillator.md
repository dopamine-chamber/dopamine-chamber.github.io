---
layout: post
title: "Error is data: the damped oscillator"
description: "Since the handstand is subject to continuous oscillations, the body's configuration in space changes constantly, even if only slightly. The effect of gravity is therefore not constant, and we have to recreate, moment by moment, the torque needed to counter the specific effect gravity is generating."
tags: [handstand, biomechanics, inverted pendulum, control theory]
categories: [rigid-body, handstand]
image: /assets/img/damped-inverted-pendulum.png
date: 2026-10-18
series_order: 4
---

# The feedback-stabilised single inverted pendulum

---
<details markdown="1"> <summary>Toolbox</summary>

* $$\theta$$ is the tilt angle of the body from the vertical
* $$\omega = \dot{\theta}$$ its angular velocity
* $$m$$ is the body mass
* $$h$$ the height of the centre of mass above the wrists
* $$I$$ the moment of inertia about the wrists
* $$g$$ the gravitational acceleration
* $$\tau$$ the torque applied at the wrists.
* Feedback control. The corrective torque is computed from the state of the system (here $$\theta$$ and $$\dot{\theta}$$), so that deviations from balance are corrected as they occur.
* Restoring torque (active stiffness). The term $$-k_p\theta$$ pushes towards the upright position, like a spring pulling a displaced mass back. The gain $$k_p$$ plays the role of an effective spring constant produced by muscular action.
* Damping (dissipation). The term $$-k_d\dot{\theta}$$ opposes motion and dissipates mechanical energy, reducing or eliminating oscillations.
* Net stiffness. Gravity acts on the inverted pendulum as a destabilising spring of stiffness $$mgh$$. The stiffness that governs the dynamics is therefore $$k_p - mgh$$.
</details>
---

In the [previous post](https://www.slowconvergence.com/energy-perspective-handstand-balance/), we figured out the importance of wrists in changing the energy and the stability of the body holding a handstand: without a control torque, the handstand is bound to fall.

We also saw that this wrists torque generated isn't something stationary and self-sustaining. Since the handstand is subject to continuous oscillations, the body's configuration in space changes constantly, even if only slightly. The effect of gravity is therefore not constant, and we have to recreate, moment by moment, the torque needed to counter the specific effect gravity is generating.

In practice, what we need is to create a feedback loop that reads, moment by moment, what is happening to our handstand and applies the proper adjustment.

From what we have derived, to recover balance effectively, corrections must have:
 * the right direction, because the imbalance depends on the tilt angle
 * the right magnitude, because the force of the fall also depends on how fast you are falling
 * the right timing, because the correction must happen before the system falls

By doing this, the body behaves as a feedback-stabilised inverted pendulum. That is where the damped oscillator comes in.

A damped oscillator is a system pulled back towards equilibrium by a spring-like force, whose swings die out thanks to a damping term.
 
Here, spring stiffness and damping are produced actively by the muscles. 

The body stays upright only if:

* the effective stiffness is positive
* there is some damping
{: style="display: block; margin-left: 30px;"}

In practice, the feedback rule adds a torque that depends on what the body senses in terms of angle and angular velocity. 

Here, the wrist torque of the model shows up as *pressure* shifting between the fingertips and the heel of the hand, which moves the **centre of pressure** under the body.

What the nervous system actually controls is where the pressure sits under the hands. For a point mass at height $$h$$, the horizontal acceleration of the centre of mass is $$\ddot{x} = \frac{g}{h}(x - x_p)$$: the body accelerates away from the CoP. Press the fingertips and the CoP moves ahead of the centre of mass, pushing the body back; ease off and it moves behind, letting the body drift forward.

<figure>
  <img src="/assets/img/damped/fig_sagittal_stickman.png" alt="Animation of three handstand-like inverted pendulums with the same natural frequency but damping ratios 0.2, 1 and 2, with their tilt angle plotted over time" loading="lazy">
  <figcaption markdown="span">Figure 1. Same natural frequency $$\omega_n$$, three damping ratios $$\zeta$$: underdamped ($$\zeta < 1$$) the body swings while returning to the vertical; critically damped ($$\zeta = 1$$) it returns as fast as possible without swinging; overdamped ($$\zeta > 1$$) it returns slowly without swinging.</figcaption>
</figure>

This is what we saw in [*The straight two-arm model and why to fit it*](https://www.slowconvergence.com/straight-two-arm-handstand-model/). Figure 3 (top view) illustrates this mechanism: when the centre of mass moves sideways relative to the hands, the hand position creates a restoring effect. By shifting the centre of pressure through the wrists, you create a corrective torque that drives the system back toward equilibrium.

## Error is data: what does the feedback rule look like?

This mechanism is well described by a linear Proportional-Derivative (PD) control law.

PD control law is a feedback rule that combines a term *proportional to the error* with a term *proportional to its rate of change*:

$$\tau = -k_p\theta - k_d\dot{\theta}$$

The coefficients (gains) $$k_p$$ and $$k_d$$ are tuning parameters: they set how strongly and how quickly the wrists respond to a perturbation: *here lies motor learning, training and all other jazz!*

<figure>
  <img src="/assets/img/damped/fig_feedback_loop.png"
       alt="Animation of three handstand-like inverted pendulums with the same natural frequency but damping ratios 0.2, 1 and 2"
       loading="lazy">

  <figcaption>
    Figure 2. Same natural frequency \( \omega_n \), three damping ratios \( \zeta \):
    underdamped (\( \zeta < 1 \)) the body swings while returning to the handstand;
    critically damped (\( \zeta = 1 \)) it returns as fast as possible without swinging;
    overdamped (\( \zeta > 1 \)) it returns slowly without swinging.
  </figcaption>
</figure>

We know that without control, the linearised equation of motion is $$I\ddot{\theta} = mgh\theta + \tau$$. With $$\tau = 0$$ the tilt grows exponentially: this is the fall. Substituting the PD law gives:

$$I\ddot{\theta} + k_d\dot{\theta} + (k_p - mgh)\theta = 0$$

This is the equation of a damped harmonic oscillator with effective stiffness $$k_p - mgh$$. 

Its *natural frequency* and *damping ratio* are

$$\omega_n = \sqrt{\frac{k_p - mgh}{I}}, \qquad \zeta = \frac{k_d}{2\sqrt{I\,(k_p - mgh)}}$$

The natural frequency ($$\omega_n$$) is the rate at which the body would sway back and forth on its own if it were nudged away from the handstand and then left alone, with no damping and nobody pushing it.

Stiffness ($$k_p$$) describes how strongly the body is pushed back towards the handstand in proportion to how far it has tilted ($$\theta$$). Lean a little and the correction is gentle; lean a lot and it is firm. This is the same rule as a spring: the further you stretch it, the harder it pulls back.

Gravity, on the other hand, acts as a spring with negative stiffness, $$-mgh$$: it pushes the body away from the handstand, and the further it tilts, the harder it pushes. The wrists must therefore provide a spring ($$k_p$$) stiff enough to win this contest, so that the net stiffness ($$k_p - mgh$$) stays positive.

Damping ($$k_d$$) describes a force that opposes how fast the body is moving ($$\dot{\theta}$$), whatever its position ($$\theta$$).

Unlike stiffness, damping receives no contribution from gravity: gravity depends on the tilt angle ($$\theta$$), not on its speed ($$\dot{\theta}$$). This is why the equation only needs an effective stiffness ($$k_p - mgh$$), while the damping is simply $$k_d$$.

The body oscillates while returning to handstand only if $$\zeta < 1$$. For $$\zeta = 1$$ the return is the fastest possible without oscillation, and for $$\zeta > 1$$ it is slower and non-oscillatory. The spring and the damper here are not passive materials: they are the controller, that is, muscles driven by the nervous system.

<figure>
  <img src="/assets/img/damped/damped-oscillator-ratio.gif" alt="Animation of three handstand-like inverted pendulums with the same natural frequency but damping ratios 0.2, 1 and 2, with their tilt angle plotted over time" loading="lazy">
  <figcaption markdown="span">Figure 3. Same natural frequency $$\omega_n$$, three damping ratios $$\zeta$$: underdamped ($$\zeta < 1$$) the body swings while returning to the vertical; critically damped ($$\zeta = 1$$) it returns as fast as possible without swinging; overdamped ($$\zeta > 1$$) it returns slowly without swinging.</figcaption>
</figure>


## Stability conditions

For the upright position ($$\theta = 0$$, $$\dot{\theta} = 0$$) to be asymptotically stable (meaning that the body returns to it after a small disturbance), the gains must satisfy

$$k_d > 0 \qquad \text{and} \qquad k_p > mgh$$

The condition $$k_p > mgh$$ says that the active stiffness produced by the muscles must exceed the destabilising pull of gravity, while $$k_d > 0$$ provides the dissipation. In detail, there are three cases:

1. If $$k_p < mgh$$, gravity wins and the body falls.
2. If $$k_p > mgh$$ but $$k_d = 0$$, the body oscillates about the vertical at frequency $$\omega_n$$ without ever settling.
3. If $$k_p > mgh$$ and $$k_d > 0$$, the body returns to the vertical.

Note that the second case is a mathematical idealisation, useful for understanding the role of damping, but the real body never has zero damping: outside the assumptions of the model, even if the neural control provided no derivative term at all, the real body would still have passive damping *by construction*. This damping lies in the *viscosity of muscles and tendons, the internal friction of joints and soft tissues, and the deformation of the skin and hand in contact with the ground*. 

In the model these effects add to $$k_d$$, so the total damping is always greater than zero. An oscillation that never dies out would require a system with no energy dissipation at all, and no biological system is like that.

# Why delay matters in a handstand

Without delay, any $$k_p > mgh$$ and $$k_d > 0$$ would be stable, however large. In reality the sensorimotor loop is slow. Yeadon and Trewartha (2003) studied four male gymnasts and estimated delays of 160 to 240 ms by regressing wrist torque against earlier values of the centre-of-mass position and velocity. These are statistical estimates from a small sample, not direct measurements, so they should be read as an order of magnitude, but they are consistent with long-latency reflexes.

Blenkinsop, Pain and Hiley (2016) later estimated delays of 161 ± 14 ms with a PD model and 188 ± 14 ms when a passive stiffness term was added, close to the forearm EMG latencies of 165 ± 14 ms measured in perturbed handstands. In unperturbed handstands the delays were longer (207 ± 12 ms with eyes open, 220 ± 19 ms with eyes closed).

With a delay, the region of stable gains in the $$(k_p, k_d)$$ plane becomes bounded: gains that are too high destabilise the system as well. In the linear model, over-correcting produces growing oscillations; in a real wrist, where the torque saturates, they become sustained ones. A well-tuned handstand needs enough stiffness, but not too much. For delay effects in human balancing more generally, see Stépán (2009).

To get a feel for the numbers, take illustrative values $$m = 70$$ kg and a centre of mass 1 m above the wrists. Then $$mgh \approx 690$$ N·m/rad: the wrists must supply at least that torque per radian of tilt just to cancel gravity. Treating the body as a uniform rod pivoting at one end, the uncontrolled fall has a time constant of about 0.4 s, only roughly twice the delay. That narrow margin is one reason the handstand is hard. (This is a back-of-the-envelope estimate, not a result from the studies cited.)

# A model, not a law

The PD law is a model of what the nervous system does, and estimates such as the delay depend on the model used: the two Blenkinsop et al. (2016) values above come from two different models of the same data.

The model also has limits. The torque at the wrists is bounded by the size of the contact area under the hands: the centre of pressure cannot leave the hands, so large perturbations cannot always be recovered and the linear model stops being valid. And the wrists are not alone. Yeadon and Trewartha (2003) found that a fixed-configuration strategy accounted for 86% of the variance of both shoulder and hip torques, while Blenkinsop et al. (2017) found the wrist strategy to be the most prevalent in handstand (more than 75% of the time), with strategies used one at a time rather than together. In the next post we will build a more accurate model to capture how the other joints contribute to balance.

This post is part of *[the rigid body hypothesis]*(https://www.slowconvergence.com/blog/series/).
[Next post →](https://www.slowconvergence.com/handstand-control-law/)

#### Source and references
- [Loughborough University Repository](https://repository.lboro.ac.uk/articles/journal_contribution/Control_strategy_for_a_hand_balance/9630269?file=17279426){:target="_blank" rel="noopener noreferrer"} - Control strategy for a hand balance
- [Royal Society Open Science](https://royalsocietypublishing.org/rsos/article/4/7/161018/93310/Balance-control-strategies-during-perturbed-and){:target="_blank" rel="noopener noreferrer"} - Balance control strategies during perturbed and unperturbed balance in standing and handstand
- [Teesside University](https://research.tees.ac.uk/en/publications/strategies-for-maintaining-a-handstand-in-the-anterior-posterior-/){:target="_blank" rel="noopener noreferrer"} - Strategies for maintaining a handstand in the anterior-posterior direction
- [Philosophical Transactions of the Royal Society A](https://royalsocietypublishing.org/rsta/article-abstract/367/1891/1195/17515/Delay-effects-in-the-human-sensory-system-during?redirectedFrom=fulltext){:target="_blank" rel="noopener noreferrer"} - Delay effects in the human sensory system during balancing
- Figure 1, 2, 3 and 4 - Generated via Python for dopamine-chamber.github.io
