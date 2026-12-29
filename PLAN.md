# Policy cheating

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Find where a robot policy scores well inside a learned world only by exploiting the model's mistakes, before or while training on it.

**Shared test.** Four ideas are the same underlying problem, so there is already a joint plan in [SHARED_PLAN.md](SHARED_PLAN.md).

## Has anyone done it?
Only in papers. Several papers reduce or study robot policies that win only through a world model's mistakes, but I found no company selling a check for it, and the firm closest to the problem, Fern, simply compares the old and new policy on real robots.

## What is still missing
A check that works with any world model and policy, says before or during training which high scores depend on a model mistake, points to that mistake, and is proven on real robots. No buyer was found asking for it. I read most papers as abstracts only and could not see how Runway, 1X, NVIDIA or Google DeepMind handle this internally.

## The simplest thing people would do instead
Keep imagined runs short, discard or down-weight unreliable ones, and run the finished policy against the old one on the real robot, in-house or through a paid service at about $12 per episode.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
