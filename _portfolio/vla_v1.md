---
title: "Flow Matching VLA for Robotic Manipulation"
project_type : research
permalink: /research/vla_v1
date: 2026-12-14
excerpt: 'Master''s research carried out at Northeastern University. Developed a flow matching based vision-language-action model for robotic manipulation. Encoded camera images and task instructions using pretrained CLIP. Trained a Diffusion Transformer to denoise action sequences conditioned on vision-language features and proprioception. Achieved 86.4% average success rate on Meta-World benchmark.<br><br><img src="https://adi3e08.github.io/files/research/vla_v1/metaworld_tasks.png" width="65%"/>'
author_profile: False
---
Adithya Ramesh.<br>
Master's research carried out at <a href="https://https://www.northeastern.edu//" target="_blank">Northeastern University</a>. 

## Abstract
Developed a flow matching based vision-language-action model for robotic manipulation. Encoded camera images and task instructions using pretrained CLIP. Trained a Diffusion Transformer to denoise action sequences conditioned on vision-language features and proprioception. Achieved 86.4% average success rate on Meta-World benchmark.<br>

## Robot learning approaches
Over the last decade, reinforcement learning (RL) has been the most popular approach for robot learning. RL can learn policies from scratch via environment interaction. However, RL
- requires careful reward engineering, and
- is sample inefficient.

## Imitation learning
We are given a dataset $\mathcal{D} = \{(o_t, a_t)\}$ of expert demonstrations. Here, simple supervised learning is not enough. We need to learn $p(a_t \mid o_t)$ using a generative model.

## Generative imitation learning
Diffusion and flow matching are two popular generative modeling approaches.
- Add noise to the ground truth actions and learn how to denoise them.
- At inference, start from random noise and generate actions.
- Diffusion learns a Stochastic Differential Equation (SDE), while flow matching learns an Ordinary Differential Equation (ODE), which is simpler and faster.

## Flow matching based imitation learning
We transport a sample from a simple source distribution to the expert action distribution over the flow time interval $\tau \in [0, 1]$. At $\tau = 0$ we have noise $\epsilon \sim \mathcal{N}(0, I)$, at intermediate $\tau$ we have a noisy action $a_t^{\tau}$, and at $\tau = 1$ we have the expert action $a_t$.

We follow a simple, constant velocity path given by,
\\[
a_t^{\tau} = \tau \, a_t + (1-\tau)\,\epsilon
\\]
\\[
\frac{d a_t^{\tau}}{d\tau} = a_t - \epsilon
\\]

We learn a vector field $v\_\theta(a\_t^{\tau}, o\_t, \tau)$ that predicts the flow velocity given the noisy action, observation and flow time. The loss function for training is the MSE between the predicted flow velocity and the true flow velocity,
\\[
\mathcal{L}(\theta) = \mathbb{E}\_{\tau \sim \mathcal{U}[0,1],  \epsilon \sim \mathcal{N}(0,I),  (o\_t, a\_t) \sim \mathcal{D}} \Big[ \big\Vert v\_\theta\big(\tau   a\_t + (1-\tau) \epsilon,  o\_t,  \tau\big) - (a\_t - \epsilon) \big\Vert^2 \Big]
\\]

At inference, we start from $\epsilon \sim \mathcal{N}(0, I)$ and numerically integrate the vector field over the flow time interval $\tau \in [0, 1]$ to get the predicted action $\hat{a}_t$.

## Training on Meta-World
We train a single model on all 50 tasks in [Meta-World](https://meta-world.github.io/), using 50 expert episodes per task, i.e., 2500 episodes of expert data in total.
<p align="center">
<img src="https://adi3e08.github.io/files/research/vla_v1/metaworld_tasks.png" width="100%"/>
</p>

**Observation** $o_t$ :
- Proprioception : end-effector 3D position and gripper 1D position.
- Vision : 224 x 224 RGB images from a 3rd person camera and a wrist camera.
<p align="center">
<img src="https://adi3e08.github.io/files/research/vla_v1/image_3rd_person.png" width="40%"/>
<img src="https://adi3e08.github.io/files/research/vla_v1/image_wrist.png" width="40%"/>
</p>
- Task description : a language instruction, e.g., "Push a mug under a coffee machine".

**Action** $a_t$ : end-effector 3D displacement and gripper 1D displacement.

## Model architecture
**Vision and language encoders** : We use a pretrained CLIP to process vision and language data. The CLIP vision encoder splits each image into non-overlapping patches, embeds them (along with a learned [CLS] token) and passes them through a bidirectional transformer encoder, producing one embedding per patch in a shared embedding space. The CLIP text encoder tokenizes the task description and passes it through a causal transformer encoder, producing one embedding per token in the same shared embedding space.
<p align="center">
<img src="https://adi3e08.github.io/files/research/vla_v1/clip_vision.png" width="45%"/>
<img src="https://adi3e08.github.io/files/research/vla_v1/clip_text.png" width="45%"/>
</p>

**Proprioception and flow time** : The proprioception $q_t$ is passed through a linear layer to get the proprio embedding. The flow time $\tau$ is converted to sinusoidal features and passed through a linear layer to get the flow time embedding. The noisy action is passed through a linear layer to get the action embedding.
<p align="center">
<img src="https://adi3e08.github.io/files/research/vla_v1/embeddings.png" width="60%"/>
</p>

**Diffusion Transformer** : We use a Diffusion Transformer (DiT) as the vector field backbone, with $d_{model} = 512$, 8 attention heads and 6 layers. It operates on a chunk of noisy actions, with a prediction horizon $T_{pred} = 16$, of which the first $T_{act} = 8$ actions are executed. The inputs to the transformer are,
- Noisy action sequence $A_{t:t+T}^{\tau}$, shape (B, 16, 512), with position encoding.
- CLIP image embedding sequence, shape (B, 2, 49, 512), i.e., 49 patch embeddings for each of the 2 cameras, with modality and camera encodings.
- CLIP text embedding, shape (B, 1, 512), with modality encoding.
- Proprio embedding, shape (B, 1, 512), and flow time embedding, shape (B, 1, 512), which condition the transformer through adaptive layer norm.

Each transformer block consists of self attention, cross attention and an MLP. The output is the predicted flow velocity $v$, shape (B, 16, 512), which is mapped back to the action space.
<p align="center">
<img src="https://adi3e08.github.io/files/research/vla_v1/dit.png" width="100%"/>
</p>

## Results
We evaluate on all 50 Meta-World tasks, which are grouped into four difficulty levels. Our model achieves **86.4%** average success rate over all tasks.

| Difficulty level | Success rate (%) |
|------------------|------------------|
| Easy (28 tasks) | 96.4 |
| Medium (11 tasks) | 88.2 |
| Hard (6 tasks) | 38.3 |
| Very hard (5 tasks) | 84.0 |
| Average across difficulty levels | 76.7 |
| Average across all 50 tasks| 86.4 |

<!--
For reference, we show success rates of other methods on Meta-World, as reported in the SmolVLA paper.

| Method | Pretrained | Easy | Medium | Hard | Very Hard | Avg. |
|--------|:----------:|:----:|:------:|:----:|:---------:|:----:|
| Diffusion Policy (Chi et al., 2023) | No | 23.1 | 10.7 | 1.9 | 6.1 | 10.5 |
| TinyVLA (Zhou et al., 2024) | No | 77.6 | 21.5 | 11.4 | 15.8 | 31.6 |
| π<sub>0</sub> (3.5B-Paligemma) | No | 80.4 | 40.9 | 36.7 | 44.0 | 50.5 |
| π<sub>0</sub> (3.5B) | Yes | 71.8 | 48.2 | 41.7 | 30.0 | 47.9 |
| SmolVLA (0.24B) | No | 86.43 | 46.36 | 35 | 60 | 56.95 |
| SmolVLA (0.45B) | No | 82.5 | 41.8 | 45.0 | 60.0 | 57.3 |
| SmolVLA (2.25B) | No | 87.14 | 51.82 | 70 | 64 | 68.24 |
-->

## Videos
We show the behaviour learnt by our model below.
<div align="center">
 <video title="Meta-World" style="outline:none; width:40%;" controls>
  <source src="https://adi3e08.github.io/files/research/vla_v1/results.mp4" type="video/mp4">
</video>
</div>

## Code
You can find the code used in this project here, <a href="https://github.com/adi3e08/flow_matching_VLA_v1" target="_blank">code</a>.
