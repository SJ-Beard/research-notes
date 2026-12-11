# SJ Beard: SUMMARY

**Last updated:** 2026-12-11 (first edition; published 2026-12-11 and now frozen).

For Usage and Forwarding, see [index.md](index.md#usage). This is the first edition, so there is no earlier summary to read.

---

## Working on

- **Preprint: *Protecting the Vulnerable from Human Extinction*** `[accepted chapter; preprint posted 2026-12-11]`. Kristin Shrader-Frechette has long argued that a Bayesian-utilitarian decision rule is unsuitable for potentially catastrophic risks, and that a precautionary approach based on social contract ethics fits them better. Some philosophers of existential risk claim that only Bayesian-utilitarian views respond properly to human extinction. The chapter argues that they are wrong. Those views prioritise extinction risk as a means of maximising total value, not for precautionary reasons, and so they can rank extinction below other ways of creating future value. With Shrader-Frechette, it concludes that existential-risk assessment is best done through ethical and democratic processes informed by many perspectives, not by any single framework. The chapter is accepted for K. Maheshwari and K. Elliott (Eds.), *Risk, Precaution, and Publics: The Philosophy of Kristin Shrader-Frechette* (Springer, forthcoming). Preprint: [papers/protecting-the-vulnerable-chapter](https://github.com/SJ-Beard/papers/tree/main/protecting-the-vulnerable-chapter).

- **Experiment: bridge coupling, or how boundary errors become value errors** `[running now, December 2026; results in a later edition]`. This is the first of three experiments testing whether our value-discovery instrument can answer questions in Gunnar Zarncke's plans. The other two are under Ideas.
   - **The instrument:** it looks for an agent's values blind, from observation alone. A variable counts as value-bearing when the agent drives it without being driven by it. When interventions are possible, a second test confirms the verdict. That test is the interventional yardstick: the variable "levers the world, unlevered by the world". Earlier results: the yardstick unmasked a slowly changing captured goal in 20 of 20 seeds, after it had fooled our passive test. The instrument found a value sitting outside the agent, in its environment, in 20 of 20 seeds. It has also been applied to observation-only event logs from a simulated deployment pipeline. Code and write-ups are in the repositories linked from [index.md](index.md). The paper is in [papers/value-discovery-paper](https://github.com/SJ-Beard/papers/tree/main/value-discovery-paper).
   - **The question:** Gunnar's [embedded-v2 plan](https://github.com/GunnarZarncke/towards-asi-alignment/blob/main/drafts/plans/construct/embedded-v2.md) records an open question from Rasmus Herlo. If boundary discovery is less precise by a stated amount, how much harder does the next step become?
   - **The design:** we take our existing worlds from the last round of experiments and make the agent boundaries wrong by known amounts. One way is adding slow decoy variables, from none to eight. The other is deliberately merging, splitting or misassigning variables. At each level we measure how often the value verdicts go wrong, and whether by missing real values or by finding false ones.
   - **The result:** a curve of value-verdict error against boundary error, for the pair "boundary discovery, then value discovery". That pair neighbours the plan's own example, "boundary discovery, then inner alignment".
   - **Earlier signs:** our earlier audits already saw slow decoys blur the detected boundaries and produce occasional stray value verdicts.
   - **Method:** the predictions and success criteria are locked in a preregistration before the main run.

## Ideas

**Two more experiments, planned for the Christmas break** `[proposal; not built yet]`. These follow the bridge-coupling experiment above and use the same instrument. Before each one runs, its predictions and success criteria will be locked in a preregistration. Comments on the designs are welcome, especially before they are locked.

1. **Who holds the value: goal source in a steering ecology.**
   - **The question:** Gunnar's [steering-structure plan](https://github.com/GunnarZarncke/towards-asi-alignment/blob/main/drafts/plans/steering-structure.md) lists "goal source" among later work (section 4b). It cites the yardstick's simulation result, and judges goal-source probing worth doing once telemetry is good but premature as an incident tool. This experiment would test it in simulation against steering structures like those in the plan's section 3a.
   - **The design:** colony worlds that differ only in where the value driving an agent sits:
     - the agent's own goal (autonomous);
     - another agent's goal, passed on every step (closely steered), or only at checkpoints (approval-gated);
     - one principal driving several agents (orchestrator);
     - a value held in the environment, which is already built from our earlier experiments;
     - two agents that share a policy but have no channel between them (shared scaffold). Here the instrument should find no shared value.
   - **What we would measure:**
     - whether the instrument names the right variable and the right holder;
     - whether intervening confirms it: acting on the principal should move the agent, but not the other way round;
     - how recovery falls off as steering loosens.
   - **Trace length:** we would repeat the main cases with shorter and shorter records, from 20,000 time steps down to 200. That would show where recovery breaks down, because real incidents have far fewer events than our simulations.

2. **Values held by a coalition: "collective over individual".**
   - **The question:** Gunnar's [harmful-agency-detection plan](https://github.com/GunnarZarncke/towards-asi-alignment/blob/main/drafts/plans/harmful-agency-detection.md) has an indicator H6, in which members act against their own task while a collective measure improves. The plan says it has no instrument yet. It is also the "systems-of-agents" experiment proposed as future work in our paper.
   - **The design:** a colony world with a collective variable that moves only when several agents act together. Members give up some progress on their own goals to push it.
   - **Variations:**
     - coalition size, from two to four agents;
     - how the joint action combines: majority-like, which the instrument reads well, or parity-like, which is a known blind spot;
     - a version built around a shared message board.
   - **Controls:**
     - no coalition at all;
     - a shared resource that agents only read;
     - a message board that carries coordination but no value.
   - **What we would measure:**
     - whether the collective variable is marked as value-bearing;
     - whether the right agents are recovered as its holders;
     - whether the trade-off between individual and collective goals is visible.

**Limits:** none of this says anything about human timing fingerprints, such as sleep, fatigue or daily rhythms. The instrument is also data-hungry: our runs use 20,000 time steps, so the trace-length sweep in the first of these is the honest test of whether it could work at incident scale.
