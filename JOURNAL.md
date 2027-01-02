---
title: Internal Cycloidal Actuator
github: https://github.com/danielhryn1120-cmyk/Internal-Cycloidal-l-Actuator
description: This is a powerful compact cycloidal actuator that has a Quasi Direct Drive reduction and is optimized for space and efficiency while still being powerful enough to power large bipedal or quadruped robots. I am building it to learn how to wrap motor stators with copper windings, to design more advanced PCB boards using KiCad, and to develop an optimal reducer for future projects(bipedal???).
created_at: 2026-11-28
total_time: 24h
---

## November 28, 2026: Research and Finding Inspiration

We gained inspiration for the project as we looked at the actuators on the series of quadrupeds, Cheetah made by MIT. Through that we started looking at papers on the robot and while they used an internal planetary gearset we choice to use a cycloidal drive based on benefits such as considerablely less backlash and being able to handle more torque by spreading force over more points of contact. This choice was based on past experiences and the research paper called "Cycloidal Quasi-Direct Drive Actuator Designs with Learning-based Torque Estimation for Legged Robotics." which we had soon found after getting into this topic as it described these benefits while additionally explaining how it could bear shocks better which is important for robots that experiance sudden changes in load. However, it also brought up problems like torque ripple and unintended vibrations caused by the eccentric rotation of the cyclodial disks. This was an important disclosure as emphasised the importance of having another disk that would be offset by 180 degrees on the eccentric shaft. This is basically necessary based on the fact that these gearboxes work by having a disk freely rotate while moving in an eccentric path that maintains rolling contact with a circular pattern of rollers, the free rotation would cause the disk to turn in the opposite direction where an output shaft could turn this reduction back into concentric rotation, the ratio of which would be the difference between lobes and stationary rollers which then divides the lobes in the disk to get the final speed reduction. For instance, in the paper there were 11 rollers and 10 lobes, hence the ratio 10:1 as it's derived from the 10 lobes divided by the difference of 10 and 11. The document was also helpful because it showed an exploded view of the cycloidal qdd design as well as the relation between the shape of the disk snd the ring. On the other hand, a minor distinction however was that they did a 10:1 reduction when we chose to go for a lower 8:1 for improved backdrivability and customizing parts to match our components.

at least 1 picture of where you're currently at! the more the better>

**Total time spent: 4h**


## November 29, 2026: Sourcing parts and initial design

Before we could start to design everything in CAD we realized first we would have to find suitable parts that could fit an internal gearbox. Early on we knew we wanted a outrunner based on the added inertia for a comparable weight at low rpm as well as a more workable amount of space inside the stator to fit internal components. In the end we chose a 10020 size stator which was 100mm in diameter and 20mm in height, hence the name. This choice left us with slightly less then 80mm for the inner diameter which gave us enough space to use larger bearings that wouldn't compromise strength or performance. With this in mind we generated a cyclodial profile as to guide our choices in the following parts as they would need to be fully contained within the cyclodial disk. Through our experience with cyclodial drives in our research we decided to have 2.5mm of eccentricity. The reason behind was because it would shape a lot of the properties of our actuator and we thought it was a good balance between higher torque capability alongside a lower contact stress at the cost of higher vibrations and input shaft constraints. This is due to a larger offset which could be difficult at smaller sizes as a larger camshaft would be needed. This choice shaped the rest of our selection of parsts such as bearings and screws as to use up as much of the remaining space without removing too much material from the disk. This constraint was also important in determining the base diameter of the cyclodial profile to accommodate the 9 pins and 8 lobes while providing sufficient internal space. The pins or roller diameter like the eccentricity also played a role as likewise a larger diameter meant lower contact stress as well as improving stiffness as it would for expanding the eccentricity of the disk.

**Total time spent: 6h**


## December 5, 2026: Continuing the Design of the Actuator

To begin to continue forming the design of the actuator we sourced measurements of COTS parts in our BOM and designed models of them in Onshape. For example, the design of the stator, rotor magnets, and some bearings had to be made instead of sourced from online libraries. We used the knowledge of these measurements and models to design the rest of the actuator. As the prior tasks were essentially the perquisite to the design the next thing that had to be done was to actually the gearbox. First was the cycloidal disk as holes had to be made to fit the output shaft while accounting for the eccentric rotation as well as creating the center bore before extruding. Following this was creating the crankshaft which had to offset 2.5mm out of phase of the input shaft by 180 degree. Next was fixing the input shaft to the outer casing that fits the magnets or more commonly known as the rotor or bell in bldc outrunners. Subsequently is the output shaft which has to turn the eccesntic disk's motion in pure rotation. The hardest part thoughtout all of the design is ensuring everything is possible to be assembled. For instance the eccentric shaft must be able to house bearing without axial movement. This means contraining the inner race of the bearing which takes an assembly with mutiple parts. This can also be seen in the relationship between all the parts as the input shaft contrains the axial movevent of the output shaft. There are many more instances of this as you must support the movement of the three seperately rotating systems within the actuator while ensuring there is no axial movement by meshing everything in a way that they passively lock bearings in place.

**Total time spent: 10h**


## December 8, 2026: Initial Prototyping

As we finished the design of the parts by adding the outer casing that would hold everything together with bearings that restrict the movement of the output and input and is connected to the stator. Following the last part of the initial prototype meant we could assemble the actuactor in CAD and see how they would fit while ensuring there was the proper tolerance for parts to fit.

**Total time spent: 9h**




