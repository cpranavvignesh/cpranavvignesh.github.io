---
title: "Research"
permalink: /research/
author_profile: true
---

Advancements in language modeling have shown that large-scale pretraining can yield generalist systems, and that reinforcement learning (RL) post-training is a promising approach for further improving these models. I want to explore how this paradigm can be adapted to robotics to develop generalist robot policies which can enable widespread automation. Below I describe the work that shaped this direction and the questions I want to pursue next.

## RL post-training of robot foundation models

I work on robotics in [Prof. Max Simchowitz](https://msimchowitz.github.io)'s group at Carnegie Mellon University. In my first project there, I was also fortunate to collaborate with [Dr. Andrew Wagenmaker](https://wagenmaker.github.io) from Physical Intelligence. Our objective was to investigate whether multi-task RL post-training could improve robot foundation models on unseen tasks.

I focused on achieving this by post-training with policy extraction methods. I implemented OGPO and AWR, two policy extraction methods, to post-train π<sub>0.5</sub>, and demonstrated that joint post-training with explicit policy updates could lead to generalist improvement on unseen tasks, with significantly better performance than the other post-training strategies considered in the paper. This improvement, however, was not uniform across tasks: the post-trained policy improved only on unseen tasks close to the training distribution, while exhibiting some forgetting on more distant tasks. This work is part of [Reinforcement Learning Enables Scaling Generalist Robot Policy Improvement](https://arxiv.org/abs/2611.06905) (ICLR 2027).

While this project demonstrated promising results, it considered a relatively limited set of tasks. I am currently studying multi-task training for longer-horizon tasks, which I see as an opportunity to turn this work into practical techniques that can be used by industry.

## 3D vision

Before moving to robotics, I worked on 3D vision at the Vision and AI Lab (VAL), Indian Institute of Science, advised by [Prof. R. Venkatesh Babu](https://cds.iisc.ac.in/faculty/venky/). I chose 3D vision because I felt it was relevant to both learning-based computer vision and learning-based robotics.

At VAL, I worked on enhancing 3D consistency in novel view synthesis (NVS) diffusion models by incorporating information from a coarse 3D reconstruction of the scene, generated using feedforward reconstruction models. I saw this as using richer geometric information available in the data-scarce 3D modality to guide foundation models that operate in a data-rich but geometrically less explicit 2D modality. To achieve this, I developed a geometry-guided denoising method that corrects intermediate diffusion predictions using renderings of the reconstructed scene onto the target views. This method is one of the two components of GeoNoise (3DV 2027), a training-free framework that improves 3D consistency in NVS models.

## Directions I want to pursue

My aim is to work toward generalist robot policies that enable widespread automation. Specifically, I want to work on RL post-training for robot foundation models, along the following directions.

**Uneven improvement from post-training.** In my post-training work, the improvements were often uneven: improvement on training tasks and on unseen tasks close to the training distribution, and forgetting on other tasks. This motivates two questions.

- *How little data is enough?* Since improvements depend on the training task distribution, it becomes important to understand what minimal data across tasks is needed during post-training to achieve generalist improvement on the distribution of tasks needed for deployment. Understanding this can allow us to minimize data collection during post-training, which is expensive in real-world deployments.
- *How can forgetting be avoided?* Pre-trained policies often exhibit uneven proficiency across tasks, yet selectively post-training on underperforming tasks can degrade performance on others. This motivates research on post-training and pre-training strategies that minimize this forgetting, so that a policy can be post-trained on only the tasks where it performs poorly while preserving its other good behaviors.

**Beyond task success.** Seeing unsafe behaviors during policy rollouts and evaluation made me realize that optimizing task success alone is insufficient for practical deployment. I would also like to explore methods that ensure policies learn to satisfy other constraints, such as safety and human preferences, during both training data collection and deployment.
