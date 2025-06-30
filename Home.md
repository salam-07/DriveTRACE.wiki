# DriveTRACE
_**Traffic Replication And Control Environment**_

DriveTRACE is a simulation which uses video footage from local roads at different times and days to replicate the traffic in a
3D simulation, providing a realistic environment along with real-time feedback.

## Prototype:
The prototype features a 2D simulation environment, and creating traffic datasets from road footage. 

The system uses cameras placed on overhead bridges or existing safe-city infrastructure to
collect traffic footage at different times, days, and conditions. Computer vision techniques
detect and classify vehicles, track their positions and speeds, and map their trajectories. This
data is stored and then replicated in a simulation environment where a learner can safely
navigate real, time-specific traffic scenarios.
The simulation includes crash detection, traffic rule violation monitoring, lane discipline
checks, and dangerous behavior tracking (sudden turns, braking, etc.). Real-time feedback is
given to the learner, followed by a performance summary at the end of each session.