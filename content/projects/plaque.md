---
title: "Plaque Structural Stress and Disease Progression"
weight: 8
thumb: "/projects/plaque/thumb.jpg"
images: ["/projects/plaque/pss-progression.png"]   # picture used when the page is shared as a link
summary: "Patient-specific finite element models of coronary plaque, testing whether structural stress at baseline predicts where the plaque grows over the following six months."
hero: "/projects/plaque/pss-progression.png"
heroMax: "640px"
heroAlt: "Plaque structural stress computed from co-registered baseline and follow-up IVUS imaging"
heroCaption: "From co-registered IVUS cross-sections at baseline and six months to plaque structural stress mapped on the reconstructed artery, with per-sector changes in plaque composition."
---

Most heart attacks begin when a coronary plaque ruptures, and rupture is a mechanical failure. The highest-risk plaques are not always the most stenotic ones, so anatomical measures alone miss part of the risk. Plaque structural stress, computed from patient-specific finite element models, is a promising marker for identifying unstable lesions before they fail.

In this project, a diseased coronary artery is imaged with intravascular ultrasound at baseline and again six months later, and the two datasets are co-registered so that every cross-section can be compared over time. Plaque components such as fibrous tissue and the necrotic core are segmented from the images, and finite element models built in FEBio quantify the principal stresses and strains in the vessel wall at baseline.

The central question is whether the regions under high structural stress at baseline are the regions where the plaque grows and its composition changes by follow-up. Linking baseline mechanics to observed local progression and remodeling would support stress as a predictor of how the disease advances, not just where it stands. A planned extension wraps the models in the lab's uncertainty quantification pipeline, so that stress predictions come with confidence ranges that account for material-property uncertainty.

This is ongoing work in the Cardiovascular Pathomechanics Lab at Texas A&amp;M.
