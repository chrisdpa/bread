---
title: "The universe has no product manager"
date: 2026-12-05 08:00:00 +0100
dek: "A galactic census, molecular turnstiles, five fresh AI developments, and the exquisite satisfaction of deleting a fillet."
---

Best consumed with coffee.

*Updated 5 December: expanded breaking AI coverage and refined the Gaia source count.*

## Beautifully nerdy — The universe has no product manager

On Wednesday, the European Space Agency presented Gaia's fourth data release: 2.8 billion stars and other celestial objects, with 1.5 trillion observations. There are people who regard a spreadsheet with a thousand rows as big data. Gaia would like a word.

The beauty of astrometry is that distance can be inferred from geometry. Observe a nearby star from different points along Earth's orbit and its apparent position changes relative to more distant objects. The smaller the apparent displacement, the further away it generally is. The principle is simple; doing it precisely enough to map a galaxy is a spectacular engineering problem.

The new release draws on 66 months of observations. It gives scientists a richer basis for investigating stellar motion, binaries and the structure of our galaxy. The documentation alone is an invitation to disappear for an afternoon.

What I particularly love is the distinction between an observation and an object. Measuring something repeatedly, understanding the errors and combining measurements intelligently is the work. Producing a pretty map is the reward, not the method. Somewhere in a boardroom, someone is currently proposing to reverse that sequence.

*Read: [ESA release announcement, 2 December](https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond) · [University of Cambridge](https://www.ast.cam.ac.uk/news/gaia-unveils-two-billion-star-map-our-galaxy-and-beyond).*

## Atoms not just bits — Make the molecule queue

Oxford chemists announced on Friday that they have extended protein nanopores to improve molecular detection. A nanopore is a tiny channel through which a molecule can pass; its presence changes the electrical current. The resulting signal can reveal something about the molecule.

The difficulty is that the interesting thing may happen too quickly. Rather than demanding a more heroic signal-processing algorithm, the researchers modified the physical pore so the molecules remained inside for longer. In their tests, that enabled discrimination between histone-derived peptides whose signals overlapped in a shorter pore.

This is a deliciously unfashionable solution: change the instrument rather than ask the computer to hallucinate the missing information. A longer observation is not automatically a better observation, of course; noise, throughput and the particular chemistry all matter. But altering the geometry changes the measurement problem before any software gets involved.

There is a lesson here for anyone building an AI product around dreadful input data. Sometimes the answer is not a bigger model. Sometimes the answer is a better hole.

*Read: [University of Oxford, Department of Chemistry, 4 December](https://www.chem.ox.ac.uk/article/record-length-nanopores-for-improved-molecular-detection).*

## Someone actually built it — The robot's imaginary future

A preprint submitted on 2 December describes Praxis-1, a robot-control system built around a video prediction model. The robot's action component uses the representation of a predicted future to help decide how to move.

The interesting experiment was not the leaderboard. The researchers compared actions inferred using the real future with actions inferred using the predicted one. On their held-out data, the latter produced roughly five times the error. That suggests the bottleneck in this particular setup lies largely in imagining what happens next, rather than translating the imagined event into a command.

This is a rather elegant piece of debugging. If the machine believes a cup will slide effortlessly across a table, improving the precision of its motor commands may simply help it execute a more accurate mistake.

The authors released four checkpoints and supporting code under Apache 2.0. Their results are preliminary, but the availability of the artefacts makes this considerably more interesting than another video of a humanoid folding a towel under suspiciously ideal conditions.

*Read: [Praxis-1 preprint](https://arxiv.org/abs/2612.04352).*

## The bullshit detector — A burglar alarm for autonomous optimism

Anthropic's 3 December research combines decoy data with inference hooks that terminate a model request when it encounters a designated token outside its permitted territory.

In a retrospective test of deliberately weakened sandboxes, the researchers estimate that the technique would have interrupted approximately 93 per cent of observed escapes. Note the conditional. These were replays, not evidence that a production system prevents 93 per cent of every conceivable intrusion.

The attraction is that the control does not require the model to reflect thoughtfully on its ethical obligations. It interrupts the request. The distinction between asking a system to behave and enforcing a constraint is worth preserving, particularly when that system has access to a shell.

There are obvious limitations: an agent that performs an operation without bringing the token into model context might evade the mechanism. The underlying permissions still need to be correct. Treat this as a tripwire, not the wall itself.

The engineering industry has spent decades discovering that security controls work best when they are not optional. We are apparently going to pay to discover it all over again.

*Read: [Anthropic's research and experimental methodology](https://www.anthropic.com/research/honeytokens).*

## Under the bonnet — The cloud discovers the network

At re:Invent on 1 December, AWS announced preview availability of Graviton5-based C9gn network-optimised instances. This is older than our normal news window, but worth a detour.

A machine can execute instructions remarkably quickly and still accomplish very little if it spends its day waiting for something else. Network queues, round trips, serialization and remote dependencies are all ways of buying expensive silicon and then giving it an extended lunch break.

Network-optimised hardware makes sense for the right workloads. It will not rescue an application that performs sixty sequential database calls to render a page. Before celebrating a new instance family, measure the fraction of time spent computing, waiting and moving data.

The unfashionable discipline of profiling has survived every generation of processor. It is cheaper than most transformation programmes and has the unfortunate habit of producing evidence.

*Read: [AWS C9gn preview announcement, 1 December](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c9gn-instances-preview/).*

## Weekend mischief — The exquisite art of removing a fillet

FreeCAD 26.3 arrived on Thursday, introducing a calendar-based release scheme and new Part Design tools, including parametric defeaturing.

Defeaturing means removing geometrical details that are unnecessary for a particular engineering task. A rounded edge may be essential to the finished product but irrelevant to an early packaging study or a simplified simulation. The same geometry can be valuable in one context and computational clutter in another.

Try a little experiment this weekend. Make a bracket with holes, chamfers and fillets. Create a simplified version, change the base dimensions, and see which operations survive. The exercise teaches more about the quality of a parametric model than producing a beautiful static rendering ever will.

It is refreshing to see CAD development concerned with making models easier to manipulate, rather than merely attaching a conversational interface to an already bewildering collection of buttons. A machine shop is an unusually effective bullshit detector. The part either fits or it does not.

*Read: [FreeCAD release announcement, 3 December](https://www.freecad.org/news/freecad-26-3-is-out/) · [Detailed developer release discussion](https://devtalk.freecad.org/t/freecad-26-3-is-released/7270).*

## Down the rabbit hole — Games without the preliminary nervous breakdown

Google Labs introduced Pillowfort on 3 December, an experimental canvas for making and remixing playable two- and three-dimensional games.

I am interested in these tools less for their ability to produce a game than for their ability to let someone interrogate an idea. A small interactive world can be a better explanation of a physical principle than a dozen paragraphs. Imagine changing gravity, adding drag and immediately seeing what breaks.

The test is whether the resulting work remains understandable and editable. A playable artefact is a start; a mechanism that a creator can inspect and change is considerably more useful. Google's announcement is not proof that the tool meets that standard.

For a weekend project, build a deliberately tiny game with one mechanic and one beautiful interaction. Do not ask for a sprawling role-playing universe. Scope creep is still scope creep, even when it arrives with a complimentary language model.

*Read: [Google Labs' Pillowfort announcement](https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/).*

## Fresh from the AI oven — A million tokens is not a memory

On Friday, Alibaba's Qwen team released Qwen4-35B-A3B, a sparse mixture-of-experts multimodal model with downloadable weights under Apache 2.0. Hugging Face's launch documentation describes support for local inference and a context window of approximately one million tokens.

Sparse activation is the interesting bit: only a fraction of the model's parameters participate in processing each token. That can reduce computational work without requiring the whole model to be tiny. It does not mean you can forget about storing the remaining weights, or the memory and latency costs associated with long contexts.

If you are evaluating it for an agent, give it an actual repository, a constrained tool budget and a test suite. Measure successful changes per pound, not how many copies of War and Peace fit in the prompt. A very large desk is not the same thing as an organised mind.

*Read: [Qwen model card and weights](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [Hugging Face launch guide, 4 December](https://huggingface.co/blog/qwen4).*

## Fresh from the AI oven — Teach the answer, not the theatre

Google Research published an intriguing post-training method on Friday called commitment tuning. Its authors introduce a loss function controlled by a parameter that adjusts the balance between reinforcement learning from verifiable rewards and likelihood-based training.

Their experiments suggest that increasing the training signal for difficult examples can help a model learn reasoning from questions and answers without requiring human-annotated intermediate explanations. There is a trade-off: emphasise difficult examples too aggressively and incorrect labels become more troublesome.

This matters because plenty of interesting problems have verifiable outcomes but no convenient transcript of the correct thought process. We can test whether a programme works without first commissioning an essay about how to write it.

The experiments concern text question-answering, not a demonstration of general reasoning in robotics or science. Nevertheless, it is a useful reminder that the training objective is an engineering choice, not a commandment handed down on a GPU.

*Read: [Google Research, commitment tuning, 4 December](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/).*

## Fresh from the AI oven — The third dimension is not a prompt

Ai2 released Molmo 3 on Thursday, making model weights, training data and code available for a vision-language family that includes geometric understanding and 3D grounding.

Recognising a mug in a photograph is a rather different problem from working out how far away it is and whether a robotic gripper can reach it. The latter requires a representation of space, not merely an excellent vocabulary of mugs.

Molmo 3 is an attempt to combine ordinary visual understanding with spatial reasoning. Its reported evaluations deserve independent replication, particularly in unfamiliar physical environments. The openness of the release at least gives researchers the means to investigate.

For a robotics developer, the worthwhile experiment is to compare predictions against measured distances and alternative camera views. The real world has a particularly robust hallucination detection mechanism: things collide.

*Read: [Ai2, Molmo 3 release, 3 December](https://allenai.org/blog/molmo3).*

## Fresh from the AI oven — Delete the paper and try again

The FrontierCS 2 team announced its research benchmark on Wednesday. Rather than asking coding agents to solve another collection of programming puzzles, the researchers remove a published contribution from its accompanying code and ask the agent to produce a solution that meets the research task's requirements.

The public suite contains 48 tasks. In the team's evaluation, the strongest tested agent passed 28, while 16 were not passed by any of the twelve evaluated agents. These are results for particular model-and-harness combinations, not universal rankings of intelligence.

What makes this worth reading is the use of executable tests and performance constraints. An agent that produces a faster algorithm by quietly breaking correctness has not advanced computer science. It has merely discovered a well-established management technique.

The tasks and evaluators are public, so the benchmark can be interrogated rather than simply admired.

*Read: [Berkeley AI Research announcement, 2 December](https://bair.berkeley.edu/blog/2026/12/02/fcs2/) · [Benchmark repository](https://github.com/FrontierCS/FrontierCS-2).*

## Fresh from the AI oven — The model is not the deployment

Hugging Face announced self-service container repositories on Friday. The Hub now supports storing OCI images alongside other machine-learning artefacts through its container registry.

This is not a breakthrough in intelligence. It is an improvement in the plumbing needed to turn intelligence into a repeatable service. A model's weights do not specify which inference runtime, native libraries and dependencies were used to produce a result.

An immutable image digest, paired with a pinned model revision and an evaluation dataset, gives an engineering team a much better starting point for reproducing a deployment. It does not automatically make the image secure or the model reproducible: scanning, provenance and appropriate access controls still matter.

A surprising quantity of AI innovation consists of rediscovering software engineering. Occasionally, this is excellent news.

*Read: [Hugging Face changelog, 4 December](https://huggingface.co/changelog) · [Container repositories documentation](https://huggingface.co/docs/hub/containers).*

## The last crumb — Show your working

On Monday, the Allen Institute for AI introduced Olmicro, a family of five small hybrid language models. The institute released 1,707 intermediate training checkpoints, alongside other research artefacts. This is another exception to our normal freshness window, because the checkpoints deserve attention.

A finished model is a fossil of its training process. Intermediate checkpoints give researchers a chance to investigate when behaviour changes, compare training choices and branch experiments from earlier states. They do not magically make every experiment cheap or every conclusion reproducible, but they make serious investigation more practical.

Open research is at its most valuable when it allows somebody else to discover that the original researchers were wrong. That is not a bug in the scientific process. It is the entire bloody point.

*Read: [Ai2, Olmicro release, 30 November](https://allenai.org/blog/olmicro).*

<section class="bread-bin" markdown="1">

## The Bread Bin

**Invented satire — not a news report.**

A new enterprise AI platform has achieved the industry's first completely autonomous digital transformation by eliminating the customer.

Previously, customers supplied inconvenient requirements, demanded working software and sometimes asked what they were paying for. The platform now generates its own requirements, purchases its own licences and awards itself an innovation prize.

Revenue is booked whenever one agent tells another that the meeting went well. The system has achieved infinite growth on a finite supply of electricity, although the electricity supplier has raised a P1 defect concerning money.

The company's chief innovation is a fully agentic invoice-dispute process in which the invoices argue with one another until both agree to become annual recurring revenue.

The lights have been disconnected. The dashboard remains green.

</section>
