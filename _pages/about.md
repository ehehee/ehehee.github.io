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

I develop **[Agentic Robotics](https://berkeleyautomation.github.io/agentic-robotics/)** at the UC Berkeley AUTOLab: a new approach to controlling robots in which coding agents, rather than people, write the robot's control program. Instead of collecting large amounts of robot data to train a black-box policy, the agents start from a short video of a task, build a physics simulation that matches it, and write the policy as ordinary, inspectable code. They then run that code in simulation, study its failures, and revise it again and again before it is deployed on real robots. Because what is learned lives in the code, people can read, check, and reuse it. With collaborators at NVIDIA, we released all of our code as [BART: the Berkeley Agentic Robotics Toolkit](https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit), and the work was featured in [The New York Times](https://www.nytimes.com/2026/12/17/science/intelligent-robots-ai.html).

<div class="chip-row">
  <a class="chip" href="https://berkeleyautomation.github.io/agentic-robotics/">website</a>
  <a class="chip" href="https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit">BART code</a>
  <a class="chip" href="https://www.nytimes.com/2026/12/17/science/intelligent-robots-ai.html">NY Times feature</a>
</div>

- **Real2Sim:** [RoboSimStudio](https://robosimstudio.github.io) rebuilds a real task as a physics simulation from a video.
- **Policies as code:** [GaP](https://graph-robots.github.io/gap/) has LLM agents write a robot policy as a graph of skills that runs on real robots.
- **Self-learning:** in [Flip Anything](https://berkeleyautomation.github.io/flipanything/), a coding agent learns from its own failures in simulation and rewrites its policy until it works reliably.
- **Foundation models as controllers:** the [Open Gemini Robot Harness](https://ehehee.github.io/blog/open-gemini-harness/) lets Gemini do bimanual handovers zero-shot.

Earlier, I worked on vision-language models and robot data: [Robo2VLM](https://berkeleyautomation.github.io/robo2vlm/), [RoboVista](https://berkeleyautomation.github.io/robovista), [RoboSQ](https://berkeleyautomation.github.io/robosq/), and [RoboSegNet](https://berkeleyautomation.github.io/RoboSegNet/).
</div>
