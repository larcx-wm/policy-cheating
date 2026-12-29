# What was found: Policy cheating

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Only in papers.

## Signs anyone wants it
Only indirect. Papers report the harm and build defences, and a theory paper argues exploitation is essentially unavoidable over large sets of policies (https://arxiv.org/abs/2605.15960). Positronic's chief executive writes that policies exploit simulator shortcuts that vanish on hardware, but about physics simulators and as marketing for his service (https://blog.positronic.ro/preventing-simulator-overfitting-in-robotic-policy-training). Fern's customer wanted real-robot proof, which it got from an ordinary side-by-side trial. No one was found asking to buy this check.

## Who might pay
Possibly teams training robot policies inside learned worlds, and the firms that sell such training. The pool looks small, and these teams can add the published fixes themselves. This is my inference.

## What the second check changed
The answer and the promise of 2 both hold after four more searches with different words. The first answer missed WoVR, which limits how training uses unreliable imagined runs and reports gains on several real robot platforms, so the fix is already part of a training method. It also missed a November 2026 audit of a learned walking simulator. That audit supports the pain: all 18 retrained simulators it tested predicted better than the original over short spans, yet 13 of them produced failing policies, and it did not settle whether any cheap check can tell good simulators from bad ones. That is a real unsolved research question, but it covers one robot in simulation only. Fern's case study points the other way: 2,000 real-robot episodes confirmed the improvement seen in its world model, so that paying customer got its proof from an ordinary side-by-side trial.

## Closest matches
- [WoVR: World Models as Reliable Simulators for Post-Training VLA Policies with RL](https://arxiv.org/abs/2602.13977) (paper, near): Trains robot policies inside a world model while limiting the damage from its false predictions, by starting imagined runs from key moments and updating the world model along with the policy; it reports gains on several real robot platforms.
- [Auditing a Learned Simulator for Legged Robots: The Robotic World Model on ANYmal D](https://arxiv.org/abs/2611.23118) (paper, near): Trains policies inside many versions of a learned simulator and tests them in a separate physics simulator, finding that better short-term prediction did not mean the robot could walk; no hardware was used.
- [WorldEcho / WorldSync](https://arxiv.org/abs/2608.24885) (paper, near): Measures how badly world models follow actions that differ from expert demonstrations, which is where a learning policy tends to wander, and retrains them; it reports better policies in simulation and on real robots.
- [Fern case study (re-checked)](https://fern.bot/case-studies/rl-in-the-world-model) (company, loose): Trained a customer's policy only inside a learned simulator, then confirmed it with 2,000 paired real-robot episodes; the part I read describes no separate check for policies that exploit simulator mistakes.
- [HaWMPO: Hallucination-Aware World Model-based Policy Optimization](https://arxiv.org/abs/2609.09941) (paper, near): Scores how unreliable each imagined clip is and lowers its influence while a robot policy trains inside the world model; two real tasks on a G1 robot rose from 67.5% to 80.0% average success.
- [World-VLA-Loop](https://arxiv.org/abs/2602.06508) (paper, near): Trains the world model on near-miss attempts as well as successes, then keeps updating it with runs from each improved policy so the policy cannot drift into the model's blind spots.
- [Theoretical Foundations and Effective Algorithms for Policy-Aware Simulator Learning](https://arxiv.org/abs/2605.29032) (paper, same): Trains an opposing policy whose goal is to find where the learned simulator is most wrong, then collects data there to repair it; tested on continuous control tasks.
- [CriticHack](https://arxiv.org/abs/2610.02527) (paper, near): Predicts before training whether a robot policy will exploit a learned reward model, for example by acting on the wrong object, and offers a repair; the effect also appeared on a physical robot. It covers the scoring model, not the world model.
- [Fern (Ishiki Labs)](https://fern.bot/case-studies/rl-in-the-world-model) (company, loose): Sells training of robot policies inside a learned world model, and checked one result with 2,000 paired real-robot episodes, reporting 30% more successful completions per robot-hour; it does not describe a separate check for exploits.
- [Positronic Robotics](https://positronic.ro) (company, near): Sells independent scoring of robot policies on real robots and in ordinary simulators, paid per episode, which would reveal a policy that only won in imagination but not where the world model is wrong.

## Turned out not to match
- CriticHack is about a learned scoring model that judges robot videos, not a world model, so it only shows that a similar problem exists nearby.
- Positronic does not look for world-model mistakes: it scores finished policies on real robots and in ordinary simulators, so it is the simple alternative and not a seller of this idea.

## World model companies whose pages mention it
- [Odyssey](https://odyssey.ml/introducing-prowl-2) (does it in house): A check compares imagined runs with recorded real ones and keeps badly wrong ones out of policy training, so agents do not learn from the world model's mistakes; tested in StarCraft and simulated four-legged robots.
- [Infinigence AI](https://arxiv.org/abs/2602.13977) (does it in house): The WoVR paper, which lists Infinigence AI among its affiliations, says robot policies trained inside a world model learn to exploit its errors, and limits this by starting imagined runs near critical moments and updating the world model alongside the policy; it reduces the problem during training and is not a separate detector or a sold product.
- [Tutor Intelligence](https://research.tutorintelligence.com/ti0-1) (does it in house): It found its policy scoring well by gripping bricks in a way only the simulator allowed, corrected the contact physics, and re-tested the same frozen policies to confirm the trick stopped working; the world was a fitted physics simulator, not a learned one.

## LLM companies it came from
Preference Model, Labelbox, Sparta, Lemma, Bespoke Labs, Aemon, Deccan AI, Plato
