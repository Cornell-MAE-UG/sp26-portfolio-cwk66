---
layout: project
title: MAE 3670 Torque Wrench Portfolio Project
description: 
technologies: [MATLAB, ANSYS]
image: /assets/images/Screenshot 2026-12-09 at 11.44.46 AM.png
---

In this project, I redesigned a beam-type torque wrench with a 3/8 in drive rated for 600 in-lbf. The baseline M42 steel design failed two of its requirements: it deflected only 0.42 in, too little to read accurately, and its low fracture toughness gave a crack-growth safety factor of just 1.06. I first modeled the baseline in Fusion and analyzed it in ANSYS, then wrote a script to sweep through material and geometry combinations against four requirements: at least 1 in of deflection and safety factors for yield, crack growth, and fatigue. Using Ti-6Al-4V properties from Granta EduPack, I selected a 0.50 × 0.406 in titanium handle loaded 19 in from the drive. The FEM confirmed 1.11 in of deflection, and it also revealed a stress concentration at the drive fillet that limits fatigue life, which I identify as the focus of the next design iteration. The full report is below.

## Final Report

<iframe src="{{ '/assets/MAE 3270 Final Portfolio Project - Google Docs.pdf' | relative_url }}" width="100%" height="800px" style="border: none;"></iframe>

[Open the full report (PDF)]({{ '/assets/MAE 3270 Final Portfolio Project - Google Docs.pdf' | relative_url }})