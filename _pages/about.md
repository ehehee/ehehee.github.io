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

I develop **[Agentic Robotics](https://berkeleyautomation.github.io/agentic-robotics/)** at the UC Berkeley AUTOLab: a paradigm for robot control in which LLM-based coding agents synthesize robot policies as executable programs. Instead of training end-to-end policies on large-scale demonstration data, the agents reconstruct a physics simulation of the target task from a short video (Real2Sim), generate a code-based policy, and iteratively refine it through closed-loop self-learning from simulated execution feedback prior to Sim2Real deployment. Because the learned behavior is encoded explicitly in program structure, the resulting policies are interpretable, verifiable, and reusable. In collaboration with NVIDIA, we open-sourced this pipeline as [BART: the Berkeley Agentic Robotics Toolkit](https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit), and the work was featured in [The New York Times](https://www.nytimes.com/2026/12/17/science/intelligent-robots-ai.html).

<div class="chip-row">
  <a class="chip" href="https://berkeleyautomation.github.io/agentic-robotics/">website</a>
  <a class="chip" href="https://github.com/BerkeleyAutomation/Berkeley-Agentic-Robotics-Toolkit">BART code</a>
  <a class="chip" href="https://www.nytimes.com/2026/12/17/science/intelligent-robots-ai.html">NY Times feature</a>
</div>

- **Real2Sim:** [RoboSimStudio](https://robosimstudio.github.io) reconstructs real-world manipulation tasks as physics simulations from video demonstrations.
- **Policies as code:** [GaP](https://graph-robots.github.io/gap/) represents robot policies as executable skill graphs that a multi-agent LLM system synthesizes, verifies, and deploys on real robots.
- **Self-learning:** [Flip Anything](https://berkeleyautomation.github.io/flipanything/) iteratively refines a code-based bimanual policy through automated failure analysis in simulation.
- **Foundation models as controllers:** the [Open Gemini Robot Harness](https://ehehee.github.io/blog/open-gemini-harness/) enables zero-shot bimanual manipulation with a vision-language model.

My earlier work studied vision-language models for robot learning and robot data curation: [Robo2VLM](https://berkeleyautomation.github.io/robo2vlm/), [RoboVista](https://berkeleyautomation.github.io/robovista), [RoboSQ](https://berkeleyautomation.github.io/robosq/), and [RoboSegNet](https://berkeleyautomation.github.io/RoboSegNet/).
</div>
