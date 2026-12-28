# Allen Li

MSc Systems and Control, TU Delft · Delft, NL · [LinkedIn](https://www.linkedin.com/in/allen-li-767913163)

I work on robot control and robot learning, and I compare learned policies with tuned controllers on the same tests.

- **On hardware:** LQR, LQI and constrained MPC on a cart-pendulum at TU Delft, and embedded C++ force control on a haptic glove during an internship (that code is not public).
- **In simulation:** legged locomotion, deformable-object manipulation and real-time execution of vision-language-action (VLA) policies.

<a href="https://github.com/chorched/robot-learning-portfolio"><img src="https://raw.githubusercontent.com/chorched/robot-learning-portfolio/main/media/banner_v2.gif" width="100%" alt="Three simulation clips: a quadruped dropped on its back rolls over and stands on two legs, a quadruped pushed sideways at 1.5 m/s stays up, and two controllers twist the same piece of dough, one to 2.31 turns and one to 2.80, target 2.8"></a>

<sub>Simulation. Hind-leg walking: the better of two training seeds. The dough piece was picked because one method fails on it; a tuned hand-written rule also succeeds there (2.79 turns).</sub>

## Projects

| Project | Main result | |
|---|---|---|
| [Fixed-rate control loop for a legged robot](https://github.com/chorched/robotics-control-portfolio/tree/main/projects/legged-control-loop) | C++ and ROS 2: convex MPC at 50 Hz, whole-body control at 500 Hz; 12 of 640,000 control cycles missed on a desktop PC | Simulation, code |
| [Quadruped on its hind legs](https://github.com/chorched/robot-learning-portfolio/tree/main/projects/quadruped-hind-legs) | Survived 1030 of 1036 pushes of 1-2 m/s (best of two training seeds) | Simulation, code |
| [Closed-loop dough twisting](https://github.com/chorched/dough-manipulation-sim) | 58 of 64 random pieces twisted correctly with depth-camera feedback, against 35 for a tuned fixed program (idealised grip) | Simulation, code |
| [Real-time execution of a VLA policy](https://github.com/chorched/robot-learning-portfolio/tree/main/projects/vla-realtime) | Success from 0/24 to 15/24 after fixing how late actions are dropped | Simulation, code |
| [Inverted pendulum](https://github.com/chorched/robotics-control-portfolio/tree/main/coursework/inverted-pendulum-hardware) | MPC tracks with 24-26% lower RMSE than LQR and LQI | **Real hardware**, course project |

## What I took away

1. **Identify first, then randomise.** Randomising the simulator did not help when its ranges missed the real behaviour. A few identification tests fixed the ranges.
2. **Latency is often the whole error.** It decided the result both for a camera above a moving belt and for a slow VLA policy.
3. **A learned policy has to beat a good baseline.** Several of mine beat a fixed program, but not a well-tuned rule. I report both.
