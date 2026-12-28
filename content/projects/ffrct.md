---
title: "Geometric Uncertainty Quantification of Coronary Hemodynamics"
weight: 5
thumb: "/projects/ffrct/thumb.jpg"
images: ["/projects/ffrct/pipeline.jpg"]   # picture used when the page is shared as a link
summary: "How much does a blood-flow simulation change when the same CT scan is reconstructed slightly differently? A CT-to-simulation pipeline with deep learning, shape modeling, and 465 CFD runs. Winner of the 2026 Pumps & Pipes research competition."
pipeline:
  - title: "Reconstruct"
    src: "/projects/ffrct/step1-reconstruct.jpg"
    alt: "3D reconstruction of a left coronary artery tree"
    text: "Deep learning turns one coronary CT scan into 250 plausible artery shapes."
  - title: "Shape model"
    src: "/projects/ffrct/step2-shape-model.jpg"
    alt: "Matched points on a coronary artery in ShapeWorks"
    text: "ShapeWorks finds the main ways those shapes differ."
  - title: "Sample"
    src: "/projects/ffrct/step3-sample.jpg"
    alt: "A new coronary artery shape generated from the shape model"
    text: "UncertainSCI designs the new shapes to simulate."
  - title: "Mesh"
    src: "/projects/ffrct/step4-mesh.jpg"
    alt: "Close-up of the computational mesh at the artery inlet"
    text: "Every shape is meshed automatically in GIBBON."
  - title: "Simulate"
    src: "/projects/ffrct/step5-simulate.jpg"
    alt: "Wall shear stress on a coronary artery from a CFD simulation"
    text: "Blood flow is solved in FEBio for 465 shapes."
  - title: "Quantify"
    src: "/projects/ffrct/step6-quantify.jpg"
    alt: "Map of how much wall shear stress varies across the shapes"
    text: "The result is a map of how much wall shear stress varies from shape to shape."
pubs:
  - 'N. Arefin, C. Georgiadis, A. Narayan, L. Timmins. Geometric Uncertainty Quantification of Manual Coronary Artery Segmentation for Confidence-Aware FFR-CT. <em>In preparation</em>.'
  - 'N. Arefin, L. Timmins. Geometric Uncertainty Quantification of Coronary Hemodynamics. <em>20th Annual Pumps &amp; Pipes</em>, 2026 (Houston, USA). Winner, Research Competition.'
---

A coronary CT scan does not give one exact artery shape. The vessel boundary is blurred by noise, limited resolution, and calcium, so two careful reconstructions of the same scan never match exactly. Simulated quantities such as FFR-CT and wall shear stress depend directly on that shape, yet they are usually computed on a single reconstruction as if it were exact. This project measures how much that hidden geometric uncertainty changes the simulated blood flow.

Starting from one patient's coronary CT angiogram, a 3D U-Net trained on the public ImageCAS dataset of 1,000 scans gives a probability map of where the vessel is. Controlled noise, scaled to match the variability reported between human observers, turns that map into 250 plausible reconstructions of the same artery. A statistical shape model built in ShapeWorks describes how these shapes differ using a small set of shape modes. UncertainSCI then chooses which new shapes to simulate, each one is meshed automatically in GIBBON, and blood flow is solved in FEBio on Texas A&M's high performance computing cluster. The final design has 465 geometries and is used to build a polynomial chaos emulator of the flow.

The results show that reconstruction uncertainty alone, with no change in the patient or the physics, produces clear variability in wall shear stress and pressure drop. The goal is a workflow that reports a confidence range next to every simulated value, which is what clinicians need before acting on a number that sits close to a treatment threshold. Next, the same pipeline will be applied to photon-counting CT, in collaboration with clinicians at Houston Methodist, to test whether sharper images reduce this uncertainty.

This is joint work with Christos Georgiadis, Akil Narayan (University of Utah), and Lucas Timmins. It won the research competition at the 20th Annual Pumps & Pipes Symposium in Houston in 2026.
