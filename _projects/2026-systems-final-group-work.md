---
layout: project
title: MAE 3620 Final Group Work
description: 
technologies: [MATLAB]
image: /assets/images/sai.jpeg
---

In our System Dynamics (MAE 3260) class, we were asked to pick a system of interest, model it, and design a controller for it. Our group chose climate engineering, specifically stratospheric aerosol injection (SAI): putting sulfate aerosols into the stratosphere so they reflect sunlight and cool the planet. We modeled global mean surface temperature as a first-order energy-balance system. In that model, greenhouse gases warm the Earth, while aerosol forcing and radiation to space cool it. We then simulated it in MATLAB. The goal was to bring warming down to 1.0 °C above preindustrial levels by 2100, with no overcooling, settling within 10 years, and an injection rate under 25 Tg S/yr. We designed and tuned P, PI and PID controllers with pole placement and compared them against those requirements. The P controller couldn't keep up with the steadily growing CO₂ forcing and never settled. The PI and PID controllers met all three requirements. We recommended the PID controller, which settled in 4.8 years and avoided the injection spike that the PI controller had at start-up.

This project was completed with Claire Kim and Eliza Phua. Claire designed the P and PI controllers, and Eliza designed the PID controller. Together we researched SAI and climate dynamics, built the model and MATLAB simulation, and chose the final controller.

## Final Report

<iframe src="{{ '/assets/MAE3260_FinalGroupWork.pdf' | relative_url }}" width="100%" height="800px" style="border: none;"></iframe>

[Open the full report (PDF)]({{ '/assets/MAE3260_FinalGroupWork.pdf' | relative_url }})