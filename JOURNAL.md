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

**Total time spent: 2h**
