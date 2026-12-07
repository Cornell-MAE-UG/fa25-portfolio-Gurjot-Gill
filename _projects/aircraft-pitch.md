---
layout: project
title: Aircraft Pitch Control
description: Pitch-tracking performance requirements for an MAE 3260 group project
technologies: N/A
image: /assets/images/pitch.png
---

For my MAE 3260 System Dynamics group project, we studied how an aircraft responds to a commanded change in pitch. My part was to define how closely the aircraft should follow the command and show how to evaluate that response.

---

## Pitch-Tracking Requirements

I started with the aircraft in steady, level flight and applied a 0.200 rad (about 11.5°) pitch-up command. I assumed calm air and no sensor noise so the test focused on how the aircraft follows the command. In a closed-loop system, the controller adjusts the elevator to make the actual pitch follow the commanded pitch.

I adopted three targets from the University of Michigan aircraft pitch control tutorial, which uses the same 0.200 rad step command. [University of Michigan, Aircraft Pitch: System Modeling](https://ctms.engin.umich.edu/CTMS/?example=AircraftPitch&section=SystemModeling)

| Requirement | Limit | What I checked |
| --- | --- | --- |
| Overshoot | Less than 10% | Peak pitch stays below 0.220 rad. |
| Settling time | Less than 10 s | Pitch enters and stays within 2% of its final value. |
| Steady-state error | Less than 2% | Final pitch is less than 0.004 rad from the command. |

---

## Second-Order Estimates

I used the standard second-order overshoot relation to estimate the damping ratio at the 10% limit. The result was ζ ≈ 0.59. Tightening the overshoot limit to 5% raised the damping target to ζ ≈ 0.69 and lowered the maximum peak from 0.220 to 0.210 rad.

Using the 2% settling-time approximation, t<sub>s</sub> ≈ 4 / (ζω<sub>n</sub>), I estimated a natural frequency of about 0.68 rad/s at the 10 s settling limit and ζ ≈ 0.59. These values describe a second-order design estimate. [University of Michigan, System Analysis](https://ctms.engin.umich.edu/CTMS/?example=Introduction&section=SystemAnalysis)

---

## Example Response

![Illustrative aircraft pitch response showing 7% overshoot and a 6 s settling time]({{ "/assets/images/pitch_response_simple.png" | relative_url }}){: style="display: block; margin: 0 auto; width: 100%; max-width: 700px;"}

The illustrative response peaked at 0.214 rad, settled within the 2% band at 6 s, and finished at the commanded 0.200 rad. It passed all three requirements with 7% overshoot, a 6 s settling time, and zero steady-state error. The same response would fail the tighter 5% overshoot limit.