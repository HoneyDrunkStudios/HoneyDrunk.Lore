---
source: "https://unity.com/blog/outsight-unity-lidar-simulation"
title: "Simulating the invisible: How Outsight uses Unity to prove LiDAR sensor placement before installation"
author: "Marcus Aas Jensen, Eduardo de la Espriella"
date_published: "2026-11-30"
date_clipped: "2026-12-02"
category: "Game Development / Unity"
source_type: "rss"
additional_categories: ["Emerging Technology"]
---

# Simulating the invisible: How Outsight uses Unity to prove LiDAR sensor placement before installation

> Capture note: Readable article text fetched directly over HTTPS. Navigation, comments, images and embedded media omitted; figure-only details remain at the original source. Claims and benchmarks are the source authors' reports.

*This guest post comes from [Marcus Aas Jensen](https://www.linkedin.com/in/marcus-aas-jensen/?locale=en), Simulation Engineer, and [Eduardo de la Espriella](https://www.linkedin.com/in/eduardodelaespriella/), Global Marketing Lead, at [Outsight](https://www.outsight.ai/). Their infrastructure-based Physical AI captures, understands, and predicts the movement of millions of people, vehicles, and robots every year. It tracks each one individually and in real time. SHIFT Simulator is Outsight’s Unity-based tool for validating LiDAR sensor coverage before installation. Outsight was named a Sample Vendor for Ambient Intelligence in the [Gartner Hype Cycle for Physical AI, 2026](https://www.gartner.com/en/documents/8138029).*

*Outsight built [SHIFT Simulator](https://www.outsight.ai/insights/introducing-simulator/) in Unity to prove LiDAR sensor coverage before a single sensor ships. Operators see the result in a virtual copy of their own terminal, with every sensor in place and thousands of simulated passengers in the scene.*

Picture an international airport at 7:00 am on a Tuesday. Fifty thousand people cross the same building, most of them running late. Cameras record them, radars measure them, ticketing systems count them, yet there is no live picture of how the people interact with the space.

Our Physical AI closes that gap. LiDAR sensors installed across a site track every person, vehicle, and robot in real time. But the system only works if the sensors see all the important data points. That depends on where you put them, and without simulation, you can’t test that before installation.

## **The problem: proving coverage before installation**

LiDAR sensors are precise instruments, and where you place them determines what you see. Our Spatial Intelligence platform is compatible with over 200 LiDAR models from dozens of manufacturers. That breadth is a strength, and it also makes sensor selection a critical engineering decision.

Each model makes its own trade-offs between field of view, range, resolution, and price, with costs ranging from a few hundred dollars to over $20,000 per unit. Our customers are large infrastructure operators, and their sites combine low-ceiling corridors, high-ceiling halls, and outdoor areas. They typically deploy sensors from three different manufacturers on the same premises, choosing each one where its strengths count most. Finding the right combination of sensors is what lets us propose the most cost-efficient solution that delivers the expected performance. We asked customers to trust two decisions, sensor selection and placement, that they could only validate after installation.

We needed a way to model deployments before any hardware shipped: to place virtual LiDAR sensors from any manufacturer in a virtual terminal, populate the space, and see exactly what our software would see once the real sensors were in place. We wanted to compare sensor mixes, iterate on positions, mounting heights and coverage angles, and weigh performance against cost without touching the site. That became the [SHIFT Simulator](https://www.outsight.ai/insights/introducing-simulator/).

## **Why Outsight chose Unity for LiDAR sensor simulation**

We considered building our own rendering engine, and we considered lightweight tools built for visualization rather than simulation, but neither was quite right.

We chose Unity as our [real-time 3D](https://unity.com/glossary/real-time-3D) platform for three reasons:

1. Engine maturity: Whole terminals populated with tens of thousands of elements are geometrically complex; Unity handles that scale.
2. Ecosystem: Geospatial support inside Unity meant we could ground simulations in real-world coordinates and terrain data from day one, rather than rebuilding that layer ourselves, which saved us months of work.
3. Direction: [Unity’s investment in industrial simulation](https://unity.com/products/unity-industry) and Physical AI matches our product strategy, and we wanted a platform built to scale with our needs.

### **How SHIFT Simulator uses Unity**

* SHIFT Simulator runs on [Unity 6](https://unity.com/releases/unity-6), on desktop and in the browser.
* [Unity Physics](https://docs.unity3d.com/Packages/com.unity.physics@6.6/manual/index.html) drives the raycast-based coverage checks.
* [Job System](https://docs.unity.com/en-us/engine/7000.0/manual/scripting/programming-distribute-work-threads/job-system/overview) spreads the heaviest ray workloads across CPU cores on desktop.
* [UI Toolkit](https://learn.unity.com/course/ui-toolkit-fundamentals) lets a small team evolve a complex engineering interface quickly.

## **How SHIFT Simulator works**

The core challenge is fidelity at scale. A tool that captures every behavior in one corner of a terminal does not tell you whether the full deployment covers the building. A tool that renders a whole airport but does not match what real LiDAR sensors see is not useful. Finding a solution that met both of those requirements is what shaped the design. We aligned on three key aspects:

### **Prioritizing scale over motion**

SHIFT Simulator models one static instant across very large environments, kilometers wide, with every sensor and every relevant element of the scene in place. This is the view engineers need to validate coverage across a full airport or stadium. Real-time simulation of thousands of agents at that scale would be prohibitively expensive, so we chose scale.

### **High-fidelity multi-LiDAR raycasting**

Each virtual LiDAR sensor renders the same rays it would emit in real life, from the same position and orientation, and reports what those rays hit. The scene renders over a few seconds and produces the equivalent of a single real-world instant of LiDAR data across every sensor at once. Engineers use that output to check coverage, blind spots, and mounting choices.

### **Realistic simulation of crowd behavior**

Coverage only means something if the people in the scene behave like real passengers. Engineers draw zones and assign each zone one of dozens of behavior types, such as queues, security lanes, seating, restaurants, baggage claim, retail, and curbside. Each zone fills itself with a crowd of mixed heights, standing and seated, that follows the rules of that space.

## **What Outsight changes for deployment**

* We present whole airports in one scene. Our reference airport scene holds every sensor of the deployment and more than 80,000 simulated people, rendered together as a single instant of data.
* We provide simulated data our software can read. The simulator exports its scenes as real-format LiDAR recordings, so our perception software processes simulated crowds exactly as it processes live ones.

Before installation, we walk an operator through a simulated version of their planned deployment: what each sensor will see, where the blind spots are, and what changes when the layout changes. Decisions that used to rest on experience are now backed by a virtual proof of coverage.

For [airports and stadiums](https://unity.com/solutions/transportation), that means faster deployments, less disruption to operations, and more confidence in the outcome.

## **What comes next for SHIFT Simulator**

SHIFT Simulator is now going to the people who install LiDAR sensors; technology integrators will run it on desktop and in the browser through [Unity’s WebGL target](https://unity.com/glossary/webgl), and validate their own deployments before going on site.

A companion tool will cover dynamic scenarios, such as dense queues and single high-traffic areas. The workflow will have three steps: validate the full site in SHIFT Simulator, zoom into critical areas in the companion tool, and compare both against live data once the sensors are installed.

The first sensor on site should confirm what the simulation already showed.
