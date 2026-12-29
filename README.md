<p align="center">
  <a href="./assets/Aaron_Resume.pdf">Resume</a>
  &nbsp;•&nbsp;
  <a href="https://www.linkedin.com/in/aaronjacobs04/">LinkedIn</a>
  &nbsp;•&nbsp;
  <a href="mailto:aaronj0315@gmail.com">aaronj0315@gmail.com</a>
</p>

# Aaron Jacobs

Computer Vision • Machine Learning • Robotics

M.S. in Computer Vision student at Carnegie Mellon University.

## Featured Work

### LEO: Memory for Robot Policies

<p>
  <a href="https://jacobs-aar.github.io/Jacobs-Aar/assets/demos/leo-memory-head.mp4"><img src="./assets/demos/leo-memory-head.gif" width="480" alt="LEO memory head demo: a car is hidden behind a wall and the model still points to the matching car on the table"></a>
</p>

**[Watch the demo](https://jacobs-aar.github.io/Jacobs-Aar/assets/demos/leo-memory-head.mp4)** • [Project page](https://brianchen886.github.io/leo/) • [Paper](./assets/papers/LEO.pdf)

A standard robot policy (ACT) acts only on what its cameras see right now. I led
the memory head on a team of 6: a 1M-parameter module on frozen DINOv2 features
that remembers objects after they are hidden and predicts where the arm should
make contact next. It raised success from 2% to 16% on Observe and Pick Up and
from 11% to 68% on Put Back Block (one training seed each).

<sub>In the clip, a car is shown and then hidden by a wall. Yellow boxes are the
image patches the head remembers. The red box is its predicted next contact, which
stays on the matching car. Predictions are overlaid on an expert demo the head never
trained on.</sub>

PyTorch • DINOv2 • Imitation Learning • Robot Memory

### Before Contact: Early Human Grasp Prediction

<p>
  <a href="https://jacobs-aar.github.io/Jacobs-Aar/assets/demos/before-contact.mp4"><img src="./assets/demos/before-contact.gif" width="800" alt="Before Contact demo: two reaches side by side with the model's probability for each object updating before the hand touches anything"></a>
</p>

**[Watch the demo](https://jacobs-aar.github.io/Jacobs-Aar/assets/demos/before-contact.mp4)** • [Code](https://github.com/Jacobs-Aar/before-contact) • [Paper](./assets/papers/Before_Contact.pdf)

Predicts which object a person will grasp before they touch it. I was technical
lead on a team of 4. With two RGB cameras it is 84.2% accurate halfway through the
reach, versus 74.5% with one RGB-D camera, on people it never trained on and on hard
cases where the object layout points to the wrong answer.

<sub>Left: right from the start. Right: torn between the bowl and the gelatin box,
then locks on as the hand moves. Slowed down, with pauses along the reach. Footage
from <a href="https://dex-ycb.github.io">DexYCB</a>
(<a href="https://creativecommons.org/licenses/by-nc/4.0/">CC BY-NC 4.0</a>), with
overlays added.</sub>

PyTorch • Pose Estimation • 3D Reconstruction • Human-Robot Interaction

### Autonomous Racing Go-Kart

[Code](https://github.com/Jacobs-Aar/F1Tenth-System-Architecture)

Containerized ROS 2 autonomy stack on a Jetson Orin Nano with a 50 Hz closed-loop
control pipeline, using ZED 2i visual-inertial SLAM and neural depth. Validated with
autonomous laps on an F1Tenth car.

C++ • Python • ROS 2 • SLAM

### Light-Bulb Changing Autonomous Drone

Quadrotor built from a custom 3D-printed airframe up, with onboard vision that finds
and tracks ceiling lights, a 100 Hz flight-control loop, path planning, and a custom
manipulation mechanism.

Computer Vision • Flight Control • Embedded Systems

### Backdoor Mitigation via Knowledge Distillation

Cut BadNets backdoor attack success on CIFAR-10 from about 90% to 32% with knowledge
distillation, while clean accuracy fell from 91% to 84%.

PyTorch • Deep Learning • Adversarial ML

## Currently Interested In

- Computer Vision
- Robot Learning
- Autonomous Vehicles
- Embodied AI
- 3D Vision
