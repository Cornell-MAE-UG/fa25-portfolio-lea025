---
layout: project
title: Wind Turbine Blade Design Project
description: Brief overview of the small-scale wind turbine blade design in MAE 4272.
technologies: Fusion 360, MATLAB, Wind Tunnel Testing, Data Analysis
image: /assets/images/4272BladeInTunnel.png
---


<main class="project-page">

    <!-- Project Title -->
    <section class="project-intro">
        <h1>Wind Turbine Blade Design</h1>
        <p class="project-subtitle">
            MAE 4272: Fluids and Heat Transfer Laboratory | Fall 2026
        </p>
        <p>
            A team engineering project focused on the aerodynamic design, fabrication, and experimental testing of a small-scale wind turbine rotor.
        </p>
    </section>

    <!-- Project Overview -->
    <section class="project-section">
        <h2>Project Overview</h2>
        <p>
            As part of a team of four, I worked on the design, fabrication, and testing of a three-bladed wind turbine rotor. The objective was to maximize power output at the most probable wind speed
            of 4.78 m/s while satisfying constraints on rotor speed, shaft torque, blade dimensions, and material strength. Our team designed a rotor featuring three 6-inch NACA 4412 blades attached to a standard hub.
        </p>
    </section>

    <!-- Design Process -->
    <section class="project-section">
        <h2>Design Process</h2>
        <p>
            Our team used a MATLAB-based blade element design tool to evaluate different rotational speeds and determine the optimal blade geometry. Using Betz/Schmitz optimization, we developed a blade with a tapered chord and varying twist along its span to improve aerodynamic performance. We then
            transferred the geometry into Fusion 360, created a CAD model, and fabricated the blades using SLA 3D printing with Accura 25 resin. Structural and overspeed analyses were also performed to evaluate the design before physical testing.
        </p>

        <figure class="project-figure">
            <img src="images/4272BladeCAD.png"
                 alt="Blade CAD model">
            <figcaption>
                CAD model showing our blade design.
            </figcaption>
        </figure>
    </section>

    <!-- Testing and Results -->
    <section class="project-section">
        <h2>Testing and Results</h2>
        <p>
            We evaluated the completed rotor in a wind tunnel at
            approximately 4, 5, and 6 m/s. During testing, we measured wind speed, rotational speed, and shaft torque to calculate power output, power coefficient, and tip-speed ratio. The rotor achieved a maximum measured power of <strong>1.12 W at 5 m/s</strong>, operating at 1,286 RPM, while remaining within the specified operating torque limit.
        </p>

        <p>
            During an unloaded overspeed test at 6 m/s, the blades fractured near their root attachments. This highlighted the importance of accounting for stress concentrations and dynamic loading in addition to theoretical structural safety factors.
        </p>

        <figure class="project-figure">
            <img src="images/4272BladePerformance.png"
                 alt="Measured wind turbine power and power coefficient curves">
            <figcaption>
                Experimental performance results showing shaft power versus rotational speed and power coefficient versus tip-speed ratio.
            </figcaption>
        </figure>

        <figure class="project-figure">
            <img src="images/4272BladeFracture.png"
                 alt="Fractured blades following overspeed">
            <figcaption>
                Fractured blades following the failed test at 6 m/s.
            </figcaption>
        </figure>
    </section>

    <!-- Individual Contribution -->
    <section class="project-section">
        <h2>My Contribution</h2>
        <p>
            My personal contribution to this project lied primarily in the writing of the team contract, quality report, and the final design report. I also assisted with the wind tunnel testing, helping place the blade on the hub attachment and in the wind tunnel, along with assisting in the data collection.
        </p>
    </section>

    <!-- Project Highlights -->
    <section class="project-section">
        <h2>Project Highlights</h2>
        <div class="project-stats">
            <div class="stat">
                <h3>1.12 W</h3>
                <p>Maximum Measured Power</p>
            </div>
            <div class="stat">
                <h3>1,286 RPM</h3>
                <p>Peak Operating Speed</p>
            </div>
            <div class="stat">
                <h3>3</h3>
                <p>Blades Designed and Fabricated</p>
            </div>
        </div>
    </section>

</main>