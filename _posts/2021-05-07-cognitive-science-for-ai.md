---
title: 'Studying AI Like a Mind'
date: 2021-05-07
last_modified_at: 2021-05-07
permalink: /posts/2021/05/cognitive-science-for-ai/
author_profile: false
tags:
  - AI
  - psychology
  - neuroscience
  - essays
---

This post argues that we should study large AI models with the tools of cognitive science.

Large language models are suddenly very good.
A year ago, OpenAI released [GPT-3](https://arxiv.org/abs/2005.14165){:target="_blank"}, and people have since used it to write essays, code, poetry and even entire newspaper op-eds.
Yet nobody, including the people who built it, can tell you exactly how it works.
We know the building blocks: matrix multiplications, attention layers, billions of parameters.
But knowing the building blocks does not tell you what the system will do when someone asks it for advice at 2am.

How do you understand a system like that?

## Two ways to study a mind

This is not a new question.
It is the question psychology and neuroscience have been asking about the human brain for well over a century.
And broadly, there have been two camps.

The first camp starts from the bottom.
Understand the neurons, the synapses, the circuits, and eventually you will understand behavior.
This is the reductionist dream of much of neuroscience.

The second camp starts from the top.
Do not worry (yet) about what is inside the box.
Instead, carefully design situations, observe how the system responds, and build theories from its behavior.
This is the tradition of experimental psychology, from Wilhelm Wundt's laboratory in Leipzig in 1879, through the behaviorists, to modern cognitive science.

Both camps have contributed enormously.
But for understanding behavior, the second camp has a much better track record than you might expect.
We learned a huge amount about memory, attention, decision-making and language long before we could see a single neuron fire in a living human brain.

## The problem with building blocks

The AI field is currently drawn to the first approach.
Interpretability researchers try to reverse-engineer neural networks, one neuron or circuit at a time.
The [circuits work](https://distill.pub/2020/circuits/zoom-in/){:target="_blank"} at OpenAI traces how individual neurons in vision models combine into curve and dog detectors, and in March they reported [multimodal neurons](https://distill.pub/2021/multimodal-neurons/){:target="_blank"} that respond to a concept like Spider-Man whether it appears as a photo, a drawing or the written word, much like the famous "Halle Berry neuron" found in the human brain.
This work is important and often beautiful.
But it faces the same problem neuroscience has always faced: scale.

GPT-3 has 175 billion parameters.
The human brain has around 86 billion neurons and trillions of synapses.
Finding a circuit that detects a single concept is impressive, but it is a long way from explaining why a model gives a different answer when you rephrase a question slightly.

There is a famous paper that makes this point well.
In [Could a Neuroscientist Understand a Microprocessor?](https://doi.org/10.1371/journal.pcbi.1005268){:target="_blank"}, Eric Jonas and Konrad Kording took a simple, fully known system, the chip that ran the classic Atari games, and applied standard neuroscience techniques to it: lesioning, recording, connectivity analysis.
The methods produced plenty of data and very little understanding.
Removing one transistor stopped Donkey Kong from running, but that did not mean it was the "Donkey Kong transistor".

If bottom-up methods struggle with a chip of a few thousand transistors that we designed ourselves, we should be humble about what they can tell us about a model with billions of parameters that we did not design in any meaningful sense, but trained.

A few years ago, John Krakauer and colleagues wrote a paper with a title that says it all: [Neuroscience Needs Behavior](https://doi.org/10.1016/j.neuron.2016.12.041){:target="_blank"}.
Their argument was that you cannot interpret what neurons do without first carefully describing what the organism does.
The same is true for AI.
Before we can make sense of what is inside a model, we need a much better description of how it behaves.

## We have 100+ years of tools

Here is the good news.
We do not need to invent the methods for studying the behavior of a complex, opaque system.
Psychology has spent more than a century building them.

We know how to design controlled experiments, with conditions that differ in only one respect.
We know how to build tasks that separate one cognitive process from another.
We have decades of work on memory, reasoning, biases, heuristics, theory of mind and language.
We know how to build questionnaires and test whether they actually measure what they claim to measure.
And we know, painfully, how easy it is to fool ourselves.

That last point matters a lot.
The most famous cautionary tale in psychology is Clever Hans, the horse that seemed to do arithmetic in early 20th century Berlin.
It turned out Hans was not counting at all; he was reading tiny, unconscious cues from his questioner.
Large language models are, in a sense, the ultimate Clever Hans: trained on human text, they are extraordinarily good at picking up on whatever cues we leave in our prompts.

This is already playing out.
In 2019, BERT seemed to reach near-human performance on a test of argument comprehension, until Timothy Niven and Hung-Yu Kao [showed](https://arxiv.org/abs/1907.07355){:target="_blank"} that it was exploiting statistical cues, like the word "not", and dropped to chance once those cues were removed.
The same year, Tom McCoy, Ellie Pavlick and Tal Linzen built a test set to catch models that were [right for the wrong reasons](https://arxiv.org/abs/1902.01007){:target="_blank"}, relying on shallow heuristics rather than understanding.
They named it HANS, after the horse.
And in March, Emily Bender, Timnit Gebru and colleagues warned that large language models are ["stochastic parrots"](https://doi.org/10.1145/3442188.3445922){:target="_blank"}, and that the fluency of their text makes it all too easy for us to read meaning into it.
Whether or not you agree, the debate itself shows why we need the careful experimental controls psychologists have refined over a century.

## Early signs

A small but growing group of researchers is already taking this approach.
Allyson Ettinger took stimuli from classic psycholinguistic experiments, the kind used to measure brain responses to surprising words, and [used them to test BERT](https://arxiv.org/abs/1907.13528){:target="_blank"}.
It handled some cases well, but was largely insensitive to negation: it was as happy to complete "a robin is not a" with "bird" as without the "not".
Marco Ribeiro and colleagues won a best paper award at ACL last year for [CheckList](https://arxiv.org/abs/2005.04118){:target="_blank"}, which borrows the logic of behavioral testing from software engineering to probe NLP models capability by capability.
And Iyad Rahwan and colleagues have argued for a whole new science of [machine behavior](https://doi.org/10.1038/s41586-019-1138-y){:target="_blank"}, studying AI systems the way ethologists study animals.

## Why this matters

There is a practical reason to care about this, beyond scientific curiosity.
Language models already sit behind products used by millions of people, from search engines to customer service chatbots, and startups are racing to build on GPT-3.
Sooner or later, one of them will be talking to someone in distress.
We cannot wait until interpretability research has mapped every circuit before we decide whether a model is safe for that.
Behavioral testing is something we can do today.

It also changes who gets a seat at the table.
If understanding AI is purely a matter of linear algebra, then it belongs to computer scientists.
If it is also a matter of behavior, cognition and psychology, then psychologists, cognitive scientists and clinicians have a great deal to contribute.

None of this means bottom-up work is wasted.
The history of neuroscience suggests the two approaches are strongest together: behavior tells you what to look for, and mechanism tells you why it happens.
But right now, the balance is off.
We are trying to understand the mind of a new kind of system by staring at its neurons, while ignoring a century of hard-won knowledge about how to study minds from the outside.

## Where to start

What would this look like in practice?
A few questions I would love to see studied with the rigor of a good psychology experiment:

1. Do language models show the same cognitive biases as humans, such as anchoring or framing effects, and do those biases shift as models get larger?
1. Is a model's "personality" stable, or does it change with a slight rephrasing of the prompt, the way answers on a poorly validated questionnaire would?
1. How does a model's behavior drift over a long conversation, and does it start to mirror the person it is talking to?
1. When a model seems to show empathy, which cues in the user's message is it responding to, and which is it missing?

None of these questions require access to a model's weights.
They require good experimental design, sensible controls and a healthy suspicion of results that look too good.
That is exactly what psychology is good at.

For most of history, the only complex minds we could study were human and animal ones.
Now we have built a new kind of system that behaves in ways we did not explicitly design and do not fully understand.
We could try to understand it from the bottom up, one parameter at a time.
Or we could do what psychologists have done for more than a century: watch carefully, design clever experiments, and let behavior lead the way.

## Further Reading

1. [Jonas & Kording](https://doi.org/10.1371/journal.pcbi.1005268){:target="_blank"} (2017). *Could a Neuroscientist Understand a Microprocessor?* PLOS Computational Biology.
1. [Krakauer et al.](https://doi.org/10.1016/j.neuron.2016.12.041){:target="_blank"} (2017). *Neuroscience Needs Behavior: Correcting a Reductionist Bias.* Neuron.
1. [Rahwan et al.](https://doi.org/10.1038/s41586-019-1138-y){:target="_blank"} (2019). *Machine Behaviour.* Nature.
1. [McCoy, Pavlick & Linzen](https://arxiv.org/abs/1902.01007){:target="_blank"} (2019). *Right for the Wrong Reasons: Diagnosing Syntactic Heuristics in Natural Language Inference.* ACL.
1. [Ettinger](https://arxiv.org/abs/1907.13528){:target="_blank"} (2020). *What BERT Is Not: Lessons from a New Suite of Psycholinguistic Diagnostics for Language Models.* TACL.
1. [Ribeiro et al.](https://arxiv.org/abs/2005.04118){:target="_blank"} (2020). *Beyond Accuracy: Behavioral Testing of NLP Models with CheckList.* ACL.
