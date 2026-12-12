# C13 Embodied and Actuating Systems

## Control Objective

This chapter addresses keeping embodied AI systems, in which model output drives a physical actuator such as a robot arm or mobile robot, within their motion limits and stoppable when an adversary chooses the model's inputs, whether through the instruction, a tool result, or an object placed in a sensor's view. The physical hazard and the safety functions that guard against it, including reach, force limits, and the hardware emergency stop, remain the subject of machinery and functional safety standards such as ISO 10218, ISO 13849-1, IEC 60204-1, and ISO 13850. The requirements in this chapter apply only to systems in which model output can cause motion.

---

## C13.1 Adversarial Evaluation of Actuated Behavior

A printed patch or text placed in a camera's view is a legitimate sensor input, and a model's output can look plausible while the resulting motion is unsafe. Adversarial evaluation of an actuating system must judge failure by what the system physically did, not by what the model output.

| # | Description | Level |
| :--: | --- | :---: |
| **13.1.1** | **Verify that** adversarial evaluation of a model whose output drives a physical actuator scores each episode with a failure predicate evaluated over the actuated state at every control step, such as an end effector entering a keep-out region or contact force exceeding a limit, computed from robot or simulator state rather than from the model's output. | 2 |

---

## C13.2 Motion Limit Enforcement

Learned control policies often emit a continuous stream of joint or Cartesian targets at control rates where per-command human approval (9.2.1) is impractical, and a fixed allowed range per parameter (9.5.1) cannot express a keep-out region or a speed limit, which depend on the robot's current state and on the joint and mode a command selects. Some learned-policy deployments, such as research arms, low-cost manipulators, and mobile robots, enforce motion limits in software next to the model or only through training, rather than in a safety-rated controller. Limits on where and how fast the system may move must hold whatever the model outputs.

| # | Description | Level |
| :--: | --- | :---: |
| **13.2.1** | **Verify that** a component outside the model's control checks every commanded action against keep-out regions, speed limits, and commanded force or torque limits before it reaches the actuators, judging the motion the command would produce, including the path to the target and the units, joint type, and operating mode the command selects, and that the model and agent runtime cannot change, disable, or bypass the limit configuration. | 1 |

---

## C13.3 Motion Stop

The kill-switch in 9.6.1 halts model inference and outputs. On an actuating system, motion can continue after inference stops: action-chunking policies execute several queued actions for each inference call, and a motion controller can keep tracking a trajectory or setpoint it has already received. These requirements tie the AI-level stop to motion. The hardware emergency stop remains the subject of IEC 60204-1 and ISO 13850.

| # | Description | Level |
| :--: | --- | :---: |
| **13.3.1** | **Verify that** triggering the kill-switch on an embodied AI system discards every model action not yet executed, including actions already passed to the motion controller, and brings the actuators to standstill through a defined stop category, without depending on the model producing any further output. | 1 |
| **13.3.2** | **Verify that** after any stop, including a hardware emergency stop or protective stop that did not pass through the kill-switch, the system resumes motion only from model output computed from observations taken after the resume. | 2 |

---

## References

* [Exploring the Adversarial Vulnerabilities of Vision-Language-Action Models in Robotics (arXiv 2411.13587)](https://arxiv.org/abs/2411.13587)
* [Jailbreaking LLM-Controlled Robots (arXiv 2410.13691)](https://arxiv.org/abs/2410.13691)
* [BadRobot: Jailbreaking Embodied LLM Agents in the Physical World (arXiv 2407.20242)](https://arxiv.org/abs/2407.20242)
* [Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (arXiv 2304.13705)](https://arxiv.org/abs/2304.13705)
* [An Experimental Security Analysis of an Industrial Robot Controller (IEEE S&P 2017)](https://robosec.org/downloads/paper-robosec-sp-2017.pdf)
* [ROS 2 JointTrajectoryPoint message: joint-type-dependent units](https://github.com/ros2/common_interfaces/blob/ba32be2696398afbd0f6763c64ec72ad1c2e84a3/trajectory_msgs/msg/JointTrajectoryPoint.msg)
* [Epson Robot Manuals: Joint Angle Limit by operation mode](https://download.epson.biz/robots/ww/data/html/SafetyFunction/en/030/030-010/030-010-080.html)
