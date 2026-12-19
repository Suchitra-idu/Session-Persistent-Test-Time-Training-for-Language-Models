# Preregistration summary

A short restatement of `PREREGISTRATION.md`, which is the original text and governs where the two
differ. The main plan was written on 2026-11-02 before the confirmatory run, deviations were
appended after it, and Addenda A and B were written on 2026-11-03 before their results were read, A after an exploratory
look at the development cases at step 1049.

## What was fixed in advance

- **Models.** Gated carry, seeds 42 and 43, and the probe trained across documents, seed 42, all at
  step 600. The LoRA-only control is the reference for the holdout.
- **Cases.** 200 Wikipedia relatedness cases from shards 2 and 3 (development used shards 0 and 1),
  in a seeded order (seed 2027), each related article used for one target only. A case is skipped if its articles share at least five ten-word sequences with a
  Wikipedia training document. A new SlimPajama-6B holdout, with the development documents removed.
- **Conditions.** Reset, same article, related, random, other source, generic carry (mean of 200
  further articles, rescaled per layer to the median norm), in context, and chains of 1, 2, 5 and
  10 random articles.
- **Statistics.** Gains are differences of geometric-mean perplexity. Paired percentile bootstrap
  over cases, 10,000 resamples. Seeds reported separately, never pooled. No p-values. Headline
  contrasts, each seed: same minus generic, related minus generic, related minus random, and
  carry minus in context, with 95% and Bonferroni-adjusted 98.75% intervals.
- **Not tuned on the fresh cases.** Prime and target lengths, the mention rule, the generic-carry
  size, the chain lengths, the bootstrap settings and the case seed.

## Decision rules and outcomes

| Rule | Condition for the claim | Outcome (seed 42, seed 43) |
|---|---|---|
| Document-specific transfer | Related minus generic positive, 98.75% interval excludes zero, both seeds | Met: +0.015 [0.006, 0.024], +0.018 [0.007, 0.029] |
| Ordering replicates | Same > related > random > other source, and the 95% intervals of related minus random and random minus other source exclude zero, both seeds | Met |
| Interference accumulates | Chain 10 minus chain 1 negative, 95% interval excludes zero, both seeds | Not met: +0.017, +0.026. The conflict is reported as open |
| Training across documents removes the harm (seed 42) | Other-source and chain-10 contrasts positive with intervals excluding zero, related contrast not wholly below zero | Met: +0.120, +0.041, related +0.027. The between-slice gain falls by 0.052. The "probe learned to ignore the carry" check was not triggered |
| Carry against in context | Reported with a 98.75% interval | Inconclusive: the interval includes zero |

## Addenda (per-token analysis)

Same cases and models. Bootstrap over clusters of cases that share a prime. For A1 and A2, 97.5%
intervals decide, and a claim is reported only if it holds at both seeds. B1 uses a 95% interval and
is reported whatever its result.

| Hypothesis | Condition | Outcome |
|---|---|---|
| A1, gain front-loaded | Share of the gain on the first 31 scored tokens at least 0.40, lower bound at least 0.25, for same and related | Met: 54 to 56% |
| A2, not copying | Related beats random on tokens in neither prime, lower bound above zero | Met: 0.0022 and 0.0032 nats per token |
| A3, descriptive | Related carry against in context, per position bin, no threshold | Not reported |
| B1, specific part at the opening | Related minus generic over the first 31 tokens, 95% lower bound above zero | Met: 0.021 and 0.030 nats per token |
| B2, short targets | Short-target losses must match full-target losses within 1e-3 nats before their gains are reported | Failed. They match only to bfloat16 precision, and the carried texts' gains are reported as a deviation; in context is not reported |

## Deviations and later analyses

- The new holdout has 73 documents from five sources (ArXiv 17, C4 20, GitHub 20, StackExchange 5,
  Wikipedia 11) and no Book, so its results are pooled. The plan expected a shortfall only for Book.
- One case was skipped for overlap and replaced.
- The seed-43 probe and the gated carry at step 1049 were evaluated afterwards on the same cases
  and holdout, and the parameter-matched control on the holdout only. None is preregistered.
- A note appended on 2026-11-16, after the paper was written, corrects a typo in Deviation 1
  ("last 5,000 rows" to "last 15,000 rows", the value the code uses) and records the B2 result and
  the later analyses above.
