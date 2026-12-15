# PROJECT PARASITE

**P**ower **A**ccounting for **R**emote **A**nd **S**hared **I**nference **T**hrough **E**nergy-systems analysis

[Computational Sustainability and Architectural Longevity](../research/CSAL.md) · Research proposal · 13 December 2026

**Status** — No trials have been run. Professor Ron remains unplugged.

## Whose socket are we measuring?

Professor Ron received academic credit for [twenty-five published laws](RON-LAWS.md) while other computers did the work. A meter beside Ron would have recorded none of that electricity.

Does the ranking of AI inference systems change when we count the energy used beyond the user’s device? We predict that at least one pair of systems will reverse order between B0 and B2 for the same workload. We will report unchanged rankings and inconclusive comparisons too.

## Proposed comparisons

| Inference setup | Candidate |
|---|---|
| Repurposed enterprise server | [Ron](RON.md), subject to commissioning |
| Repurposed workstation | Manhattan Project |
| Distributed inference across legacy machines | SKYNET |
| Modern local inference | Energy-efficient reference hardware to be selected |
| Remote inference | Commercial cloud service with a documented model version |

## Accounting boundaries

| Boundary | What counts |
|---|---|
| B0 · User device | Electricity used by the client, including inference if it runs on that device |
| B1 · Local site | B0 plus local servers, networking and cooling |
| B2 · End-to-end operation | B1 plus external networks, remote compute and facility overhead, including cooling |
| B3 · Lifecycle | Operational impacts plus allocated manufacturing, replacement and disposal impacts |

Count each component once. Report electricity in Wh per accepted task. Report emissions separately in g CO₂e per accepted task, documenting electricity mix, equipment lifetime and utilisation assumptions. Compare operational and lifecycle emissions in the same units.

## Proposed protocol

1. Fix the tasks, scoring rubric, acceptance threshold and response deadline before testing. Use identical model weights and settings where possible. Report comparisons across different models separately.
2. Repeat each workload in randomised order. Record wall energy, idle baseline, elapsed time, tokens per second, network traffic, output quality and failures. Include energy spent on retries and rejected responses in the total.
3. Divide total energy by the number of accepted tasks. If none pass, report the result as undefined. An unplugged server cannot win by abstaining.
4. Label each input as measured, estimated or unknown. Where cloud telemetry is unavailable, publish plausible ranges with their sources or leave the result unresolved. Never enter zero for missing data.
5. Compare pairwise differences at B0 and B2. Count a reversal only when the differences have opposite signs and both uncertainty intervals exclude zero. Publish trial logs, configurations, scoring rules and sensitivity analyses.

*Professor Ron has delegated the measurements.*
