---
layout: about
title: about
permalink: /
subtitle: PostDoc @ UCB, Ph.D. @ TAMU 

profile:
  align: right
  image: photo.jpg
  image_circular: true # crops the image to make it circular

news: true  # includes a list of news items 
latest_posts: false  # includes a list of the newest posts
selected_papers: true # includes a list of papers marked as "selected={true}" 
# social: true  # includes social icons at the bottom of the page
---
<div class="chip-row">
  <a class="chip" href="mailto:syxie@berkeley.edu">email</a>
  <a class="chip" href="https://scholar.google.com/citations?user=nrnJBX0AAAAJ&hl=en">google scholar</a>
  <a class="chip" href="https://www.linkedin.com/in/syxie-/">linkedin</a>
  <a class="chip" href="https://x.com/shuangyu0_0xie">x / twitter</a>
</div>

I am a Postdoctoral researcher in the [AUTOLab](https://autolab.berkeley.edu/) at UC Berkeley, working with [Prof. Ken Goldberg](https://goldberg.berkeley.edu/). Prior to joining UC Berkeley, I obtained my Ph.D. and M.S. degree from Texas A&M University, advised by [Prof. Dezhen Song](https://mbzuai.ac.ae/study/faculty/dezhen-song/).  My research aims to make robots more capable and resilient in unstructured environments, spanning applications in manipulation, mobile manipulation and agricultural robotics. 


<div class="section-block" markdown="1">
<h2 class="section-title">Research Highlights: Agentic Robotics</h2>

My research focuses on **[Agentic Robotics](https://berkeleyautomation.github.io/agentic-robotics/)**, a new approach to controlling robots that I am developing with Ken Goldberg at the UC Berkeley AUTOLab and with NVIDIA. Instead of collecting large amounts of robot data to train a black-box policy, coding agents build a physics simulation of the task, write the robot policy as ordinary, inspectable code, and improve that code through self-learning in simulation before it runs on real robots. All of our code is open in **[BART: the Berkeley Agentic Robotics Toolkit](https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit)**, and the work was featured in [**The New York Times**](https://www.nytimes.com/2026/12/17/science/intelligent-robots-ai.html).

<div class="chip-row">
  <a class="chip" href="https://berkeleyautomation.github.io/agentic-robotics/">website</a>
  <a class="chip" href="https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit">BART code</a>
  <a class="chip" href="https://www.nytimes.com/2026/12/17/science/intelligent-robots-ai.html">NY Times feature</a>
</div>

- **Real2Sim: from a video to a simulation.** [RoboSimStudio](https://robosimstudio.github.io) (CoRL 2026 LBR; Oral, PhysWM Workshop) is an interactive toolkit that lets an agent rebuild a real manipulation task as a physics simulation that matches the input video. [Paper](https://arxiv.org/abs/2610.18835) · [Code](https://github.com/robosimstudio/robosimstudio)
- **Policies as code.** [GaP: Graph-as-Policy](https://graph-robots.github.io/gap/) (CoRL 2026, <em>Spotlight</em>; with NVIDIA) represents a robot policy as an executable behavior graph. A team of LLM agents writes the graph from a plain-language task description, grounds it in an open skills library, and improves it in NVIDIA Isaac simulation before running it on real UR5e and Franka robots, reaching 0.93–0.99 success under pose variation across grocery fulfillment, packing, cable insertion, and bimanual crate washing. [Paper](https://arxiv.org/abs/2607.05369) · [Code](https://github.com/graph-robots/graph-as-policy)
- **Self-learning in simulation.** In [Flip Anything](https://berkeleyautomation.github.io/flipanything/) (CoRL 2026 LBR), a coding agent writes a bimanual policy that turns industrial hand tools face down. It groups its own simulated failures by cause and rewrites the code, raising success from 24.7% to 95.0% over 36 policy versions. [A Controlled Study of Models, Skills, Feedback, and Curriculum in Agentic Robotics](https://graph-robots.github.io/agentic-self-learning/) measures what each of these ingredients contributes when a coding agent self-learns policy graphs on MimicGen and VABAR tasks. [Paper](https://arxiv.org/abs/2611.09030)
- **Agentic data curation.** In [Agentic Data Curation](https://yolandaxzhu.com/agentic-data-curation/), a coding agent writes privileged code for a task, collects demonstrations and trains a policy, then refines the code, the data and the training recipe until the learned policy reaches the success rate of the privileged code. [Paper](https://arxiv.org/abs/2612.06252) · [Code](https://github.com/YolandaXZhu/agentic-data-curation)
- **Agentic hardware design.** [AGCCD](https://agentic-design.github.io/) co-designs a gripper and its controller: from a task description, agents build an underactuated gripper mechanism and its control code, trace failures in simulation to their causes, and revise both.
- **Benchmarking agentic robotics.** [VABAR](https://berkeleyautomation.github.io/vabar-website/) is a Variational Automation Benchmark for Agentic Robotics with six industrial task classes (tool sorting, tool hanging, gear meshing, syringe packing, cable insertion, and cable routing), each at two levels with 30 seeded instances. [Code](https://github.com/BerkeleyAutomation/VABAR)
- **Foundation models as robot controllers.** The [Open Gemini 4 Argon Robot Harness](https://ehehee.github.io/blog/open-gemini-harness/) is an open, bimanual implementation of the harness in Google's Gemini 4 Argon robotics report. On two YAM arms, Gemini handed over and placed a tape roll and a spring clamp zero-shot, with no task-specific training. [Code](https://github.com/ehehee/open-gemini-robot-harness) · [Video](https://x.com/Shuangyu0_0Xie/status/2112947017236258997)

Agentic robotics builds on my earlier work on **Vision-Language Models and robot data**: [Robo2VLM](https://berkeleyautomation.github.io/robo2vlm/) (NeurIPS 2025, <em>Spotlight</em>) turns in-the-wild robot datasets into grounded VQA data; [RoboVista](https://berkeleyautomation.github.io/robovista) (RSS 2026) benchmarks VLMs across real robot deployments with a public [leaderboard](https://berkeleyautomation.github.io/robovista/leaderboard.html); and [RoboSQ](https://berkeleyautomation.github.io/robosq/) (ICRA 2026) and [RoboSegNet](https://berkeleyautomation.github.io/RoboSegNet/) (CVPR 2026) use language and vision to curate and segment large robot datasets.
</div>
