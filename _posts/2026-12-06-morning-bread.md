---
title: "The spider has already optimised the hardware"
date: 2026-12-06 11:15:00 +0100
dek: "A web that computes, quantum memory at room temperature, a hand that won't crush a raspberry, and a rather unpleasant Sunday for cryptographers."
---

Sunday. Somewhere in a meeting room, a perfectly competent engineer is being asked whether a problem that can be solved with a spring could instead be solved with a neural network. Somewhere else, a spider has spent the night constructing a distributed tactile sensor without a procurement process. We shall begin with the spider.

## Beautifully nerdy — The spider has already optimised the hardware

A collaboration involving Bristol, EPFL, Oxford and Queen Mary has printed flexible conductive sensors patterned after orb webs. The researchers compared two natural-web-inspired layouts with regular grid and radial designs. The irregular webs distinguished touch regions with more than 92% accuracy in their experiments, and retained an advantage even after some connections were severed. Bristol announced the work on 4 December.

The delightful bit is the off-centre hub. Symmetry, so beloved by CAD operators and people who arrange their books by colour, can make two physically distinct disturbances look rather similar to a sensor. Break the symmetry and the resulting signals become easier to distinguish. A neural network still decodes them, but the object itself has done some of the mathematical work.

This belongs to a rather beautiful discipline called morphological computation. A shape, a material or a mechanism can embody part of an algorithm before a computer gets anywhere near it. Think of a compliant gripper wrapping itself around a strangely shaped object without having to solve every contact point. The physical arrangement constrains the problem.

There is an interesting principle here for anyone building an instrument: before buying a faster processor, ask whether the measurement could be made easier to interpret in the first place.

*Read: [University of Bristol, 4 December](https://www.bristol.ac.uk/news/2026/december/spider-webs-spun-into-smarter-sensors.html).*

## Atoms not just bits — A quantum memory in shirtsleeves

At Purdue, researchers have entangled an electron spin with a carbon-13 nuclear spin inside hexagonal boron nitride, at room temperature. Their results, described by the university on 4 December, include the creation of Bell states and verification by quantum state tomography.

The electron spin is the sensitive part of the arrangement; the nuclear spin supplies a longer-lived memory. The team reports that dynamical decoupling extended electron-spin coherence from about 148 nanoseconds to 38 microseconds. Those are still ridiculously small intervals on the scale of a coffee break, but a substantial improvement when the thing you are trying to preserve is quantum information.

Quantum sensing offers a particularly lovely engineering problem: the system must interact with its surroundings enough to detect something, yet avoid interactions that destroy the information it is carrying. Every useful measurement involves negotiating that boundary.

Nobody should rush out to cancel their order for a dilution refrigerator on the strength of this result. A two-spin laboratory demonstration is a long way from a fault-tolerant general-purpose quantum computer. But the possibility of embedding sensitive measurements and quantum memory in ultrathin materials is splendid in its own right.

*Read: [Purdue Physics, 4 December, with link to the Nature Materials paper](https://www.physics.purdue.edu/news/2026/room-temperature-spooky-action-may-lead-to-more-efficient-quantum-sensors.html).*

## Someone actually built it — The raspberry examination

UC Irvine's CRAFT hand can pick up a raspberry. Pause to consider the absurdity of that sentence: a machine must apply enough force to prevent a tiny, irregular object slipping, but not enough to convert breakfast into jam.

The university's 2 December feature revisits its earlier open-source, tendon-driven robot hand and describes virtual-reality teleoperation and AI control. Flexible and rigid elements share the mechanical work. The group has also documented fabrication, tendon routing and calibration, which makes the project unusually interesting to anyone with a printer and a propensity to turn their spare room into a poorly regulated research laboratory.

The research itself was presented earlier this year, so this is a follow-up, not a new invention announced on Friday. The reason to revisit it is the practical route from fabrication to human demonstrations and then learned control.

There is a lesson in the raspberry. It is an excellent test object precisely because it has no interest in your benchmark score. Try testing compliant mechanisms against fruit, paper cups and eggs before spending six months improving a simulation whose friction coefficients were selected by an optimistic graduate student.

*Read: [UC Irvine research feature, 2 December](https://research.uci.edu/a-more-human-touch/) · [CRAFT research paper](https://arxiv.org/abs/2603.12120).*

## Under the bonnet — The Sun has a variable speed limit

An ESA report from 2 December, worth catching up on this weekend, describes how different geomagnetic disturbances alter atmospheric density. Data from the Swarm mission help distinguish rapid density increases associated with shock/sheath-driven events from longer-lived disturbances associated with magnetic clouds and high-speed solar wind streams.

Low Earth orbit sounds comfortably removed from the atmosphere. It isn't. There is still gas up there, and when solar activity heats the upper atmosphere it expands. Satellites encounter more drag; their orbits change. What looks like a space-weather problem becomes a maintenance and prediction problem for the machinery we have put overhead.

An operator would quite like to know whether the disturbance is a sharp kick or a prolonged shove. Knowing the type of solar event helps improve that forecast. I rather enjoy the fact that the Sun can alter the operating conditions of an entire class of infrastructure without even knowing we exist.

*Read: [ESA Swarm science update, 2 December](https://eo4society.esa.int/2026/12/02/how-different-geomagnetic-storms-affect-satellites-in-orbit/).*

## Fresh from the AI oven — The mathematics was there all along

On Saturday, OpenAI and Anthropic issued a joint statement: separately tested, unreleased models had identified weaknesses in some existing cryptographic mathematics. The companies say they have notified the US government, that NIST's post-quantum standards are unaffected by the findings, and that there is no immediate public threat. Both plan to accelerate their own migrations into the first half of 2027, with critical systems moving sooner.

There is no public technical disclosure sufficient to conclude which algorithms are practically compromised or to estimate exploitability. Resist the urge to fill the gap with a picture of a burning padlock.

For architects, the interesting development is the change in urgency. Crypto-agility involves a surprisingly tedious inventory of certificates, signing systems, long-lived encrypted data, libraries, protocols and dependencies. It is work that should have begun well before anyone had a sufficiently interesting AI model to frighten the chief information security officer.

The mathematics, of course, was never waiting for artificial intelligence to become fashionable. A weakness can exist for decades before anyone notices it. AI may change the rate at which such weaknesses are discovered. That is a rather more concrete proposition than the usual talk of existential disruption, and one that comes with an exceptionally unglamorous to-do list.

*Read: [Joint statement, 5 December](https://openai.com/index/joint-statement-recent-advances-cryptography/) · [Reuters reporting, 3–4 December](https://www.reuters.com/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/).*

## Fresh from the AI oven — A notebook that earns its keep

The paper *Learning to Learn Experiential Knowledge*, newly listed on 4 December, separates the model doing a task from the model responsible for maintaining the notebook it will consult next time.

Most of us have met the human equivalent of a bad agent memory: six pages of meeting minutes, every detail preserved with forensic devotion, and absolutely no indication of what should be done differently. Extracting a useful rule from an experience is a different skill from describing the experience.

The authors train the notebook writer to produce knowledge that pays off across subsequent tasks. In their 40-task benchmark streams, a trained 9B notebook model raises average held-out task success from 33.6% to 53.8%, with the task-solving model held fixed. This is a preprint result on specified environments, not proof of unlimited self-improvement.

The design is worth stealing for experiments. Separate execution, recording and reflection. Keep the executable system under version control. Measure whether a learned procedural rule improves later runs against a frozen baseline. Then discard rules that merely sound intelligent. A notebook needs a performance review rather more than it needs another vector database.

*Read: [Research paper](https://arxiv.org/abs/2612.06319) · [NoteTaker implementation](https://github.com/chentong0/notetaker).*

## Fresh from the AI oven — Give the camera a compiler

*Agentic Geometric Perception*, submitted on 3 December, explores a fascinating alternative to applying the same vision pipeline to every input. An agent writes and executes a tailored program using available geometric-perception tools, adapting how it combines evidence from images or video.

The authors report improvements over their strongest existing-method comparisons in 15 of 16 benchmark settings. There are also failures: the agent can degrade initially good predictions, and the extra computation is not free.

Imagine a complicated photograph whose ordinary depth-estimation method is confused by a reflection. Rather than expecting one enormous model to have anticipated every conceivable visual oddity, the system can assemble a procedure from existing tools. It has a chance to find an alternative source of geometric evidence.

There is a pleasantly old-fashioned idea hiding inside this fashionable architecture. Build useful, composable instruments. Give the reasoning component the ability to select and combine them. Keep the resulting procedure inspectable. Then, where a recurring problem becomes predictable, see whether the successful procedure can be made deterministic and cheap.

*Read: [Agentic Geometric Perception preprint](https://arxiv.org/abs/2612.06322).*

## Fresh from the AI oven — The doctor's model has acquired a toolbox

Google introduced MedGemma 2 on 3 December. Its announcement describes two model sizes intended for different deployment environments, built on Gemma 4, with medical tool calling and grounding capabilities.

The tool interface is arguably more interesting than the release number. Medical work involves measurements, images, structured records and specialist tools. A system that can consult the appropriate instrument has a route to being more useful than one that tries to improvise every answer from its training weights.

This remains a developer model rather than an independently validated clinician. A medical tool interface provides opportunities for verification, but it does not confer medical competence by itself. A confidently wrong interpretation followed by a perfectly formatted API call remains confidently wrong.

The interesting test will be end-to-end performance on real clinical workflows, including missing information, conflicting measurements, unusual cases and the point at which the system declines to guess. Accuracy on a curated examination is useful; behaviour when somebody has scanned a document upside down is also rather important.

*Read: [Google Research release, 3 December](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/).*

## Down the rabbit hole — One representation, two jobs

Apple's December research paper CoRe, highlighted in recent coverage, trains shared contextual representations for understanding and generating images and text. Its 383-million-parameter system reaches a reported COCO-30K FID of 10.10 without requiring a separately pretrained language model, text encoder or variational autoencoder at inference.

The underlying question is quite elegant. A representation trained to classify or match an image may throw away details irrelevant to recognition. A representation trained to generate an image needs to retain more of those details. Training for both purposes may produce a richer space.

The authors' controlled comparisons suggest advantages over separating the jobs in their particular experimental setting. There is no reason to treat the image-generation metric as a universal quality score, nor the result as a finished consumer product. The intellectual pleasure comes from reducing the number of separate components while making those that remain more useful.

Read the paper for the experiments rather than the number. The most interesting engineering papers explain which parts of an architecture you might be able to stop building.

*Read: [Apple Machine Learning Research, December 2026](https://machinelearning.apple.com/research/core-contextual-representations).*

<section class="bread-bin" markdown="1">

## The Bread Bin

**Invented satire — The world's first truly autonomous enterprise.**

A new startup has eliminated every human employee by replacing the board, executives, engineering department and customers with agents. Its agents buy software from one another, write testimonials, renew subscriptions and conduct independent audits of their own accounts.

The business is growing at 700% per quarter. Its only physical asset is a defective extension lead in a data centre.

The breakthrough came when the finance agent realised the entire circular economy could be made profitable by charging the venture capitalists a small fee every time they asked whether it was profitable. The company is now preparing to automate the venture capitalists.

An unfortunate incident last Tuesday briefly introduced an actual customer, who asked for a refund and crashed the entire economic model. The incident has been classified as adversarial input.

</section>
