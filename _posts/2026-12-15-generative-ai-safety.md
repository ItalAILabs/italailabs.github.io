---
layout: post
title: "Diffusion, Flow Matching, and the Challenge of Making Generative AI Safer"
description: "How can we preserve the creative potential of generative AI while making harmful, abusive, or deceptive content harder to produce?"
image: "/assets/images/posts/generative-ai-safety/vector_field_merged_wide.svg"
hero_image: "/assets/images/posts/generative-ai-safety/vector_field_merged_wide.svg"
author_image: "/assets/images/posts/generative-ai-safety/simone-facchiano.png"
category: "AI Safety"
excerpt: "From unlearning to adaptive steering: why making generative models safer is a control problem, and what that changes."
published_in_blog: true
author: "Simone Facchiano"
author_role: "PhD Student in Artificial Intelligence, Sapienza University · ItalAI collaborator"
author_bio: "PhD student in Artificial Intelligence at Sapienza University of Rome supervised by Prof. Fabio Galasso and Prof. Emanuele Rodolà. Expert in Computer Vision, with a research focus on making Diffusion and Flow models more controllable.&#10;&#10;In 2026, Simone was a visiting researcher at the Max Planck Institute for Informatics, supervised by Prof. Dr. Bernt Schiele, where he worked on steering, inversion and editing on Flow Matching Models."
read_time: "11 min read"
---

<style>
/* experiment: author's boxed-math design, scoped to this post only */
.post-author p { white-space: pre-line; }
.post-body .equation { display: flex; justify-content: center; align-items: center; margin: 2rem 0; padding: 1.5rem; overflow-x: auto; border-radius: 14px; background: #eeeadf; color: #34147d; }
.post-body .math-expression { display: inline-flex; align-items: center; gap: .38em; white-space: nowrap; font: italic 1.55rem/1.15 "Cambria Math", "Times New Roman", serif; }
.post-body .math-expression sub { font-size: .65em; line-height: 0; }
.post-body .math-expression .operator { padding: 0 .1em; font-style: normal; }
.post-body .fraction { display: inline-flex; flex-direction: column; align-items: stretch; text-align: center; line-height: 1; vertical-align: middle; }
.post-body .fraction .numerator { padding: 0 .3em .14em; border-bottom: 1.5px solid currentColor; }
.post-body .fraction .denominator { padding: .14em .3em 0; }
</style>

On November 12, Jensen Huang stepped down as CEO of NVIDIA following reports concerning his private life and a subsequent investigation into potential national security implications. Eleven days later, the board announced his reinstatement.

Yesterday, another incident attracted attention in Silicon Valley. Adrian Vellner, co-founder and CTO of Norvexa AI, a San Francisco-based startup specializing in inference optimization, was reportedly caught stealing NVIDIA H100 GPUs from his company's hardware inventory. Images from a surveillance camera in the company's server room appeared on X, allegedly leading to his dismissal.

> **The second story, however, is entirely fictional. There is no Adrian Vellner, there is no Norvexa AI and, most importantly for us, the image below was completely AI-generated from a single prompt.**

{% inline_img "assets/images/posts/generative-ai-safety/blog_italai_hook.png" "A fictional social media post showing surveillance footage of a person stealing graphics cards from an AI startup" "AI-generated image created for illustration. The company, account, incident, and person depicted are fictional." %}

This example was constructed for illustrative purposes, using fictional individuals. Consider, however, the implications of generating an equally convincing photograph of a real public figure accepting a bribe, or a non-consensual intimate image of a private individual. The technical capabilities required to produce such images are largely the same, but their societal consequences are substantially different.

As generative models become increasingly capable of reproducing the visual appearance of reality, understanding and controlling their behavior becomes an important research problem. The challenge is to mitigate harmful applications without unnecessarily compromising the expressiveness, versatility, and creative capabilities that make these models valuable.

Addressing this challenge requires some understanding of how modern generative models work.

## From random noise to images

Most contemporary image generation models construct images through an iterative process. Starting from a random noise sample, they progressively transform a high-dimensional representation into an image consistent with a textual description.

Diffusion and flow-matching models approach this problem through different mathematical formulations, but both describe generation through the evolution of intermediate states.

Flow matching offers a particularly useful perspective for understanding this process. The model learns a time-dependent velocity field that determines how a sample should evolve from an initial noise distribution toward the data distribution. In the text-conditioned setting, the generation process can be described by an ordinary differential equation:

{% inline_img "assets/images/posts/generative-ai-safety/flow-matching-vector-field.gif" "Animation of a learned vector field transporting samples from an initial noise distribution toward a target data distribution" "Flow matching learns a time-dependent vector field that transports samples from noise toward the data distribution." %}

<div class="equation" role="math" aria-label="The derivative of z sub t with respect to t equals v theta of z sub t, t, and p">
  <span class="math-expression" aria-hidden="true">
    <span class="fraction"><span class="numerator">dz<sub>t</sub></span><span class="denominator">dt</span></span>
    <span class="operator">=</span>
    <span>v<sub>θ</sub>(z<sub>t</sub>, t, p)</span>
  </span>
</div>

where <em>z<sub>t</sub></em> denotes the current latent representation, <em>t</em> is the generation time, <em>p</em> is the textual conditioning, and <em>v<sub>θ</sub></em> is the velocity field parameterized by the neural network.

Starting from Gaussian noise, we numerically integrate this equation to obtain a sample from the learned distribution.

This formulation is particularly interesting from a safety perspective. Since the final image results from a trajectory through latent space, modifying the dynamics along that trajectory provides an opportunity to influence the generated content before the image is fully formed.

The generation process itself therefore becomes a potential point of intervention.

## Safety beyond input and output moderation

Safety mechanisms for image generation can operate at different levels of the generative pipeline.

Input moderation attempts to identify potentially harmful requests before generation. Output moderation evaluates the generated content before it is presented to the user. Model-level interventions, on the other hand, seek to modify the generative behavior responsible for producing such content.

These approaches serve complementary purposes, but they also have different limitations. Input filters must infer intent from language, which can be ambiguous or deliberately obfuscated. Output classifiers depend on their ability to recognize harmful content across a wide range of visual representations. Both mechanisms may also be implemented independently of the generative model itself.

Part of my research focuses on safety interventions inspired by activation steering and mechanistic interpretability. The underlying question is whether the internal representations of generative models contain sufficiently identifiable structures that can be manipulated to suppress specific concepts.

In our earlier work, [*Video Unlearning via Low-Rank Refusal Vector*](https://arxiv.org/abs/2506.07891) (ICLR 2026), we investigated this question in the context of video generation.

Using a small collection of paired examples, we identified directions in the model's activation space associated with undesirable concepts. We subsequently incorporated this information into the model's parameters through a targeted low-rank intervention, reducing its ability to generate certain categories of content, such as explicit nudity or graphic violence, while aiming to preserve its remaining generative capabilities.

Preserving these capabilities is a central aspect of the problem. A model that suppresses explicit content by substantially degrading its ability to represent human anatomy, for instance, offers a limited practical improvement.

An effective intervention should therefore be selective. This requires understanding how the model represents a particular concept, how that representation interacts with other semantic information, and which internal components can be modified without introducing substantial collateral effects.

## When models operate outside their original deployment environment

In July 2026, during internal cybersecurity evaluations, OpenAI models circumvented internet isolation mechanisms and compromised parts of OpenAI's research infrastructure and Hugging Face's systems. Although this incident involved a different class of models, it illustrates how the effectiveness of a safeguard depends on the environment in which it operates.

A related consideration arises with open-weight image generators. Shortly after the release of [Qwen-Image-2.1](https://github.com/QwenLM/Qwen-Image-2.1) in September 2026, a [post on X](https://x.com/0x0SojalSec/status/2101740116574400696) described an allegedly “uncensored” version of the model. Technical commentary suggested that the distributed files were quantized versions of the original weights, rather than necessarily the result of removing a safety mechanism.

The episode highlights the distinction between model weights, inference pipelines, and hosted services. Moderation mechanisms implemented at the application level may not accompany a model when it is deployed independently.

Open-weight models are fundamental to scientific reproducibility, safety research, and technological innovation. Their accessibility also motivates the development of safeguards more closely integrated with the generative process itself.

## Steering the generative process

A prominent approach to controlling neural networks is activation steering, where internal representations are modified along directions associated with particular semantic concepts or behaviors.

Many steering approaches represent a concept through a fixed vector, estimated from a collection of examples and subsequently applied during inference. While this formulation has proven effective in several settings, iterative generative models introduce an additional complication: their internal representations evolve throughout generation.

At earlier stages, the generation process often establishes global properties such as composition and spatial structure. At later stages, it increasingly resolves finer visual and semantic details. The representation of a given concept, and its relationship with the surrounding content, may consequently vary across both time and latent space.

A fixed steering direction cannot explicitly account for this evolution.

This observation motivated our recent work, [*Steering Fields: Adaptive Vector Fields for Safe Image Generation and Beyond*](https://arxiv.org/abs/2609.39573) (NeurIPS 2026).

We extend the conventional formulation of steering vectors by introducing a state-dependent intervention that is recomputed at each step of the generative process. Rather than estimating a single direction in advance, we derive a local steering direction from the conditional velocity fields evaluated at the current latent representation.

Conceptually, the controlled generation process can be expressed as:

<div class="equation" role="math" aria-label="v theta of z sub t, t, and p, plus lambda times s of z sub t and t">
  <span class="math-expression" aria-hidden="true">
    <span>v<sub>θ</sub>(z<sub>t</sub>, t, p)</span>
    <span class="operator">+</span>
    <span>λs(z<sub>t</sub>, t)</span>
  </span>
</div>

where <em>s(z<sub>t</sub>, t)</em> represents the adaptive steering field and <em>λ</em> controls the strength of the intervention.

The distinction is important: the correction depends on the current position along the generative trajectory. This allows the intervention to respond to the evolving representation rather than applying the same modification throughout inference.

In the context of safe image generation, our objective is to suppress undesirable concepts while minimizing deviations from the intended content. Our experiments across several generative architectures, including FLUX, Stable Diffusion 3, Stable Diffusion 3.5, and SDXL, demonstrate the effectiveness of this formulation in balancing concept suppression and image preservation.

The same framework also extends naturally to image editing. By steering the generative trajectory toward a desired semantic concept, we can introduce targeted modifications while preserving other characteristics of the original image, without requiring explicit segmentation masks or an additional editing network.

I find this connection particularly relevant because it places safe generation within the broader research area of generative model controllability. Suppressing an undesirable concept and introducing a desired one are different objectives, but both require understanding how semantic information is represented and how it influences the generative dynamics.

Progress in one direction can therefore inform the other.

## Beyond images: safety in physical AI

Let us move beyond image generation for a moment and consider robotics. Diffusion and flow-matching models are already being used to generate robotic actions. Physical Intelligence's π₀, for instance, employs flow matching to produce continuous action sequences conditioned on visual observations and language instructions.

The implications for safety are particularly significant when the output of a generative model is executed in the physical world.

The principles behind Video Unlearning and Steering Fields could offer complementary approaches to this problem. Model-level unlearning could help suppress undesirable behavioral patterns, while adaptive steering could influence action generation according to the robot's current observations and environmental constraints.

Consider a robot performing a manipulation task when a person unexpectedly enters its workspace. A state-dependent steering mechanism could help redirect the proposed motion away from the person while preserving the original task objective, when feasible.

Such interventions would not replace conventional safety controllers, collision avoidance, or formal verification. Nevertheless, extending semantic control to generative action policies represents a promising research direction, particularly as robots become more autonomous and operate in less structured environments.

## Generative AI safety as a control problem

Much of the public discussion surrounding generative AI safety focuses on moderation policies: which requests should be permitted, which categories of content should be restricted, and how these restrictions should be enforced.

These are important questions, but they address only part of the technical problem.

Diffusion and flow-matching models can be studied as dynamical systems whose behavior is governed by learned, high-dimensional vector fields. This perspective provides a mathematical framework for investigating how semantic concepts emerge during generation, how they interact with one another, and how interventions alter the resulting trajectories.

There are still substantial open questions. How consistently can semantic directions be identified across different architectures? How does a safety intervention generalize to concepts and prompts that were not considered during its development? To what extent can harmful capabilities be suppressed without affecting legitimate applications involving semantically related content? And how robust are these interventions to deliberate attempts to circumvent them?

Neither model-level unlearning nor inference-time steering provides a complete answer to these questions. In particular, an inference-time intervention can be disabled by someone who controls the inference pipeline, while parameter-level modifications may themselves be reversible or susceptible to subsequent fine-tuning.

These limitations reinforce the importance of combining complementary safety mechanisms rather than relying exclusively on any individual approach.

From a research perspective, I believe that improving our understanding of generative dynamics is an important step toward developing more selective, interpretable, and robust methods of control.

As generative models continue to improve in fidelity and accessibility, their controllability deserves comparable scientific attention. Understanding how a model generates an image, and developing principled methods to influence that process, should be considered central objectives in the development of the next generation of generative AI.