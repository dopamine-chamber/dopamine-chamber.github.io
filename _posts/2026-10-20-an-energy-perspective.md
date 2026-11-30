---
layout: post
title: "Why a handstand is unstable: an energy perspective"
image:
  path: /assets/img/fig1_undamped.gif
  width: 1200
  height: 630
  alt: "Single rigid-body model of a handstand, seen from the sagittal plane"
description: "Why is a handstand unstable? In an energy perspective, the body sits on top of a potential-energy hill: almost motionless, yet in unstable equilibrium."
date: 2026-10-20 12:00:00 +0200
last_modified_at: 2026-11-01
tags: [handstand, handstand physics, inverted pendulum, balance]
series_order: 3
---

## Introducing energy 

---

<details markdown="1">
<summary><strong>Toolbox</strong></summary>
  
* **Dot notation**: θ̇ and θ̈ are the first and second time derivatives of the tilt angle. (θ̇ = ω) is the angular velocity [rad/s]; (θ̈ = α) is the angular acceleration [rad/s²].

* **Rotational kinetic energy**: the energy of rotation, (Eₖ = ½I₀ω²).

* **Conservative force**: a force whose work depends only on the start and end positions, so it can be described by a potential energy. Gravity is one.

* **Gravitational potential energy and reference level**: the energy stored by position. Only changes matter, so the zero can be chosen freely; here it is the upright position.

* **Unstable equilibrium**: an equilibrium that a small disturbance makes the system leave. In the inverted pendulum it is a maximum of the potential energy (Eₚ).

* **Angular momentum (L)**: the quantity that measures the rotational state of a body. For a rigid body rotating about a fixed axis, $$L = I\omega$$, where $$I$$ is the moment of inertia $$(\mathrm{kg \cdot m^2})$$ and $$\omega$$ is the angular velocity $$(\mathrm{rad/s})$$. The SI unit of angular momentum is $$\mathrm{kg \cdot m^2/s}$$.

* **Angular impulse (Jₐₙg)**: the effect of a torque applied over a time interval. It is equal to the change in angular momentum $$(\Delta L)$$. Its SI unit is $$\mathrm{N \cdot m \cdot s}$$, equivalent to $$\mathrm{kg \cdot m^2/s}$$.


</details>

---

When we hold a handstand, we are intuitively in a state of unstable equilibrium: we are almost motionless, but because of the unfavorable configuration we occupy within the gravitational field, our potential energy is at its maximum.

Potential energy (PE) is the energy a system has due to position, shape, or configuration. It is stored energy that is completely recoverable. We can define a potential energy for any conservative force, such as gravity.

A body possesses gravitational potential energy when it is part of a gravitational field with a certain configuration. In the case of the vertical, this configuration is the relative position between the center of mass and the center of rotation (the pivot).

We modeled it using an inverted pendulum, a system that would fall almost instantaneously without active control. Since in the handstand position the center of mass is at its highest point, the handstand is also the maximum of potential energy. In this configuration ($$\theta = 0$$), the body is like a ball on top of a hill - potential energy is an upside-down parabola. Any small displacement releases potential energy, which turns into kinetic energy (KE): the upright position is an unstable equilibrium (Figure 1).

figure>
  <img src="/assets/img/fig_hilltop.gif" alt="Conservation of energy for the inverted pendulum with no control torque">
  <figcaption markdown="span">Figure 1. Single inverted pendulum with no control torque ($$\tau = 0$$). The upright position is a maximum of $$E_p$$, so the body falls away from it.</figcaption>
</figure>

As the body descends, gravity does work on it, increasing its kinetic energy by the same amount that its potential energy decreases.

Kinetic energy is the energy of motion: a body possesses kinetic energy when it is moving.

When a handstand begins to fall, gravity does work on the system. Gravitational potential energy is converted into rotational kinetic energy, causing the body to rotate. 

## The fix: Introducing angular impulse 

As rotational kinetic energy increases, the body acquires angular momentum, the physical quantity that describes an object's rotational state with respect to a pivot or an axis. It depends on body inertia: $$L = I \,\omega$$.

The importance of giving the right **angular impulse** is something you learn from experience. 

Angular impulse is the effect of a torque applied over a certain time interval. That effect therefore depends on how long it is applied: a small torque applied for a long time can produce the same effect as a large torque applied for a short time.

To describe it romantically, impulse is the beating heart of a force, introducing the variable of time.

​Impulse changes a body's angular momentum by the law:

$$
\vec{J}_{\theta} = \Delta \vec{L}
$$

If we catch the imbalance early, we apply an impulse defined by a certain torque over a certain time interval, bringing ourselves back into balance.

If, instead, we don't realize soon enough that we're falling, we'll apply a rescue impulse—characterized by a greater force over a shorter time interval to bring us back into balance — that is, a more abrupt correction.

What determines balance recovery is therefore the impulse we produce with our fingers, which depends on both the torque generated and the application time.

$$
\vec{J}_{\theta} = \vec{\tau} \cdot \Delta t
$$

As mentioned, this impulse is not a constant quantity, but is expressed by a certain function; therefore, in this case the law is written in integral form: $$\vec{J}_{\theta} = \int_{t_1}^{t_2} \vec{\tau}(t)\,dt$$.

In fact, since the upward push is not fixed, but is made up of many small pushes that differ from one another at each instant, to get the total you cannot simply multiply it by the total time, and the integral serves to sum the tiny pushes that vary from instant to instant.

Here's another way to describe what happens at the level of our hands when handbalancing. Without this active control, the system is bound to fail.


This post is part of *[the handstand balance model](/series/).
[Next post: cooming soon →](https://dopamine-chamber.github.io/2026-10-25-handstand-balance-damped-oscillator.html)*

#### Sources and references
- Sciencing - [*Impulse (Physics): Definition, Equation, Calculation *](https://www.sciencing.com/impulse-physics-definition-equation-calculation-w-examples-13720443/)
- LibreText Physics - [*Impulse*](https://phys.libretexts.org/Bookshelves/College_Physics/College_Physics_1e_(OpenStax)/08%3A_Linear_Momentum_and_Collisions/8.02%3A_Impulse)
- OpenStax - [*Conservative forces and potential energy*](https://openstax.org/books/college-physics-2e/pages/7-4-conservative-forces-and-potential-energy)
  
- Figure 1 - *Generated via Python for* [*dopamine-chamber.github.io*](https://dopamine-chamber.github.io/){:target="_blank" rel="noopener noreferrer"}
