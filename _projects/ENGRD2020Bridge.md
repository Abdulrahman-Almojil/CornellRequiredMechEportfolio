---
layout: project
title: Ithaca Bridge Proposal
description: Proposal for a bridge's truss configuration
technologies:
  - Pen and Paper
featured: false   # change to true to always show this project on your home page
image: /assets/images/2020drawing3.jpeg
imagealt: very interesting image that gets me a lot of A pluses
---

> 📄 **Design Objectives and Summary**

For ENGRD 2020, I was asked to design a bridge truss for the Ithaca community, where I'd have to minimize the weight while using enough material to hold a 30kN load while maintaining a factor of safety (FoS) of at least 2. In my design, I was able to successfully work within these conditions by following the philosophy of barely reaching the minimum in each one, most notably, my design is **0.6cm** away from the maximum vertical deflection.

I decided to use trusses with hollow, circular cross sections, since those had equal buckling resistance from all sides and maximized the moment of inertia per unit area, but before I could calculate its dimensions, I had to design a system of trusses that worked reasonably well on paper. I took inspiration from existing trusses I've seen both in real life and in bridge building video games, as well as what worked within the intuition I had built up in class.

![Shaded rendering of earlier version]({{ "/assets/images/2020drawing2.jpg" | relative_url }}){: .inline-image-r style="width: 400px"}

The unit distance is 1 meter between each point in the image, thus, the horizontal length of each truss is 2 meters, while the vertical length would be 2.4. These distances were decided so as to make the truss symmetrical and reasonable to calculate and design, as more than that would require more material for the added vertical lengths as well as installation problems. The height of the vertical trusses was then determined by dividing the length of the structure (12) by their number (5), netting us 2.4 meters in height. The width of the bridge remains the same, being 2 meters and connected by a truss at each point.

I decided to use structural steel, as it's regularly used in these applications and so would likely not have any issues with being supplied, either due to legal or funding reasons, as well as being "structural" as the name suggests. The dimensions for the truss cross section were then calculated to find the minimum amount of material used whilst still having a FoS of 2, leading to a diameter of 90mm and thickness of 4mm, leaving a factor of safety roughly above 2. The vertical deflection coming to equal 24.4cm, only 0.6cm away from the maximum.

A simple diagram showing the cross section is below:

![Photo of old radio]({{ "/assets/images/2020drawing1.jpg" | relative_url }}){: .inline-image-l}

Each truss should be about 0.35 tonnes, netting a total structural weight of 0.7 tonnes given two trusses split across both sides of the bridge.
