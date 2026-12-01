---
title: "Thirty Claims per Request: The Whole Review for Ten Dollars, and a Reversed Result"
meta_title: "Agent Token Economics, Part 2"
description: "I rebuilt my citation benchmark on the whole review, grouped 30 claims per request and re-ran the same five Claude configurations. The run cost an eighth of the one-at-a-time estimate, and more thinking now helped instead of hurting."
date: 2026-12-01T12:00:00Z
image: "images/token-cost-quality-whole-review.svg"
authors: ["Giacomo Vaccario"]
tags:
- "Generative AI"
- "LLM"
- "Agentic AI"
- "Benchmarking"
- "Data science"
- "Automation"
draft: false
---

In the [previous post](/blog/tutorial-agent-tokens/) I turned my review on structural balance into a citation-grounding benchmark and ran five Claude configurations against it.
Two things came out of it.
First, between 71% and 88% of the cost was re-reading the same bibliography, one claim at a time, despite the caching.
Second, Opus at low effort beat Opus at default effort.

This post is the follow-up.
I rebuilt the benchmark on the whole review, fixed what I found wrong with the first version, and asked 30 claims per request instead of one. This grouping allows for similar costs while analyzing the whole review.

The headline numbers:

- **364 claims, five configurations, <span>$</span>10.47.** One claim per request would have cost an estimated <span>$</span>83.70.
- **More thinking helped this time.** Default effort beat low effort on both Opus and Sonnet.
- **Sonnet at default effort is the best value:** 90.4% accuracy for <span>$</span>1.85, three points below Opus default for 38% of its price.

# What I changed in the benchmark

The task is the same: a sentence from the review with its citation masked, one candidate reference, and the question whether that reference supports the claim.
What changed is the setup.

**Only sentences citing one work.**
A sentence citing three papers has no single right answer: each reference may support a different clause.
In the first experiment these sentences were 44% of the positives, but 67% of the items that three or more configurations failed.
The benchmark was measuring its own ambiguity.
So now every claim cites exactly one work.

**The sentence before and after, with their citations.**
Many claims do not stand alone.
"Real-world signed networks almost never do [CITATION], ..." means nothing if you do not know what they never do.
So every claim now comes with its context.
The context crosses paragraphs but stops at a subsection heading, and the citations in the neighbouring sentences stay visible.

**No answers given away by the context.**
Visible citations can introduce a problem.
If the sentence before cites the correct reference, the model can read the answer instead of judging the claim.
These claims are dropped: 67 of 431.
For the same reason, a wrong candidate is never drawn from a key that the context cites.

**Wrong candidates only from the bibliography shown.**
In the first run, 20 negatives used a reference that was not in the bibliography the model saw, so "this key is not there" was enough to answer "not supported".
Now every candidate is in the bibliography.

**Missing abstracts stay in.**
34 of 363 references have no abstract, and 22 candidates are among them.
I keep them, because this is what happens in practice: some information is just missing.
The prompt now says what to do about it.

{{< notice "info" >}}
**From 640 to 364 claims.**
The current version of the review has 640 claims that cite at least one work.
431 of them cite exactly one, and 364 remain after dropping the claims whose answer appears in their context.

Each claim becomes exactly one item:

- **182 positives**: the candidate is the reference I cited.
- **104 easy negatives**: a reference from a different section of the review.
- **78 hard negatives**: a reference from the same subsection.

The bibliography shown has 363 references: 141,558 tokens on Opus 5 and Sonnet 5, 95,917 on Haiku 4.5.
Same bytes, different tokenizers.
{{< /notice >}}

# What the request looks like now

The structure is the same as before: a cached **system block** with the instructions and the bibliography, then a **user turn** that changes per request.
The difference is that the **user turn** now carries 30 claims.

The system prompt:

```
You check whether citations in a scientific review are correctly placed.

The bibliography below is your reference library. You will be given several
numbered items. Each has a claim sentence, with [CITATION] where its reference
was removed, and the citation key of one candidate reference. For each item,
look the key up in the bibliography and decide whether the work it names
supports that claim.

An item may give the sentences just before and after its claim as CONTEXT, with
their own citations shown as [key]. Use them only to understand what the claim
refers to. Judge each claim alone, not its context, and judge each item
independently of the others.

Some entries end in "Abstract: (not available)". If no abstract is given, use
what you know about the work; if you don't recognise it, judge from the title.

Answer with one line per item, in order, in exactly this format:

1. SUPPORTED
2. NOT_SUPPORTED

Give no other text.
```

It is followed by the bibliography, in the same format as before, now with 363 entries:

```
BIBLIOGRAPHY

[Abell2009] Structural balance: A dynamic perspective. Peter Abell and Mark Ludwig. Journal of Mathematical Sociology 2009. Abstract: The paper presents results derived from a series of simulations of signed networks (i.e., networks containing positive and negative links) subject to a balancing process. ...

[... 362 more entries ...]
```

Note that the reply has changed too.
In the first run the model gave a verdict and a one-sentence reason.
Now it gives only the verdict, one line per claim.
This keeps the output short, and with 30 claims per request the output is the thing that grows.

The user turn, from one of the real requests.
Item 6 is the example from the first post, now with its context:

```
ITEMS

1. CONTEXT BEFORE
   Two corresponding extensions of balance measures are discussed in Sec. [ref].

   CLAIM
   In weighted frustration measures, the magnitude scales the cost of a frustrated edge, so that strong relations are more expensive to violate than weak ones [CITATION].

   CONTEXT AFTER
   In walk-based measures, edge magnitudes weight the contribution of closed walks, so that walks contaning weak ties contribute less [talaga_polarization_2023].
   CANDIDATE CITATION KEY
   [aref_weightedFrustration]

[... items 2 to 5 ...]

6. CONTEXT BEFORE
   Structural balance as originally formulated is a yes/no property: by the theorems of [harary1953notion] and [davis1967clusteringSB] (Sec. [ref]), a network either admits the required partition or it does not.

   CLAIM
   Real-world signed networks almost never do, which is why they are described as being in a state of partial balance [CITATION], and measures of structural balance provide quantitative descriptions of partial balance in observed signed networks.

   CONTEXT AFTER
   We now provide an overview of these measures; their main properties are summarized in Table [ref] at the end of Sec. [ref].
   CANDIDATE CITATION KEY
   [aref2017measuring]

[... items 7 to 30 ...]

Give 30 verdicts, one per line.
```

With context, a claim costs about 221 tokens of user turn instead of 103.
That is still tiny compared to the bibliography.

# How many claims per request?

Grouping is a trade-off with two extremes.

**One claim per request** has no technical bottleneck, but it is expensive even with caching: every request reads the whole bibliography again.
On the whole review that is 364 reads of 141,558 tokens per configuration.

**All claims in one request** reads the bibliography once, but it runs into technical limits.
Between the two there is a sweet spot. I did three considerations to make the choice.

**1. The output limit without streaming.**
The Python SDK refuses a request that is not streamed when it expects it to run longer than ten minutes.
It estimates this from `max_tokens` alone, and the threshold is `max_tokens` = 21,333.
Leaving 25% room, the output per request must stay below about 16,000 tokens.
In the first run Opus at default effort thought up to ~485 tokens per claim, so 16,000 / 485 gives k ≤ 33.

**2. No claim may give away another claim's answer.**
Claims that are close in the review often cite each other's references: the CONTEXT AFTER of one claim can be the next claim, citation included.
With consecutive groups of 10, 158 of 364 items had their answer printed in another item of the same request.
So groups are not slices of the review.
They are built once from a seeded shuffle, under two rules: no item's candidate or correct key is cited in another item's context, and no candidate key appears twice in a request.
At k = 30 this is possible; from about k = 70 it is not.
In other words, there is a limit of how many claims can be grouped together design if one wants to avoid spillovers from the context.

**3. The context window.**
At k = 30 the largest request is about 163,000 tokens on Opus and Sonnet (141,558 + 30 × (221 + 485)), well inside their 1M window, and about 101,000 on Haiku, inside its 200K.

Rate limits are not a constraint here.
The lowest standard tier already allows 2M uncached input tokens per minute, and cached reads do not count towards it.

So I used **k = 30**: 13 requests per configuration (eleven of 30, one of 27, one of 7).
The groups are saved to a file and every configuration sees the same 13 requests, so all comparisons stay paired.

<!-- For Opus at default effort I raised `max_tokens` to 64,000, which needs streaming.
The change is small:

```python
if max_tokens > 21_333:                      # the SDK refuses non-streamed requests above this
    with client.messages.stream(**kwargs) as s:
        resp = s.get_final_message()         # the same Message object as create()
else:
    resp = client.messages.create(**kwargs)
```

In hindsight it was not needed: the largest single reply was 14,100 tokens, under the limit. -->

# What it costs

For one configuration, with N claims, k claims per request and R = ⌈N / k⌉ requests:

```python
R = ceil(N / k)                  # 13 requests for N = 364, k = 30
cost = (P * write                # the first request writes the cache
        + (R - 1) * P * read     # every other request reads it
        + N * t * input          # the claims, never cached
        + N * o * output)        # thinking and verdicts
```

P is the cached prefix (instructions and bibliography), t the user turn per claim, o the output per claim, and `write`, `read`, `input`, `output` the four prices from the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing).
P and t come from the free `count_tokens` endpoint, so the only unknown before a run is o.

The bibliography term is the one that grouping attacks: it goes from 364 reads to one write and twelve reads.

Here are the first two requests of the Opus low-effort run, from the log:

| | Request 1 | Request 2 |
|---|---|---|
| `input_tokens` (30 claims) | 6,570 | 6,690 |
| `cache_creation_input_tokens` | 141,540 | 0 |
| `cache_read_input_tokens` | 0 | 141,540 |
| `output_tokens` | 360 | 330 |
| **Cost** | **<span>$</span>0.927** | **<span>$</span>0.113** |
| **Cost per claim** | **<span>$</span>0.031** | **<span>$</span>0.004** |

In the first post, a cached request with one claim cost <span>$</span>0.021 on a bibliography four times smaller.
Here a cached request costs <span>$</span>0.004 per claim.

The estimate before the run, and what the run actually cost:

| Configuration | One claim per request | 30 per request (estimate) | 30 per request (measured) |
|---|---|---|---|
| Opus 5, default | <span>$</span>29.58 | <span>$</span>4.16 – 6.54 | <span>$</span>4.81 |
| Opus 5, low | <span>$</span>27.66 | <span>$</span>2.65 | <span>$</span>2.39 |
| Sonnet 5, default | <span>$</span>11.55 | <span>$</span>1.25 – 1.70 | <span>$</span>1.85 |
| Sonnet 5, low | <span>$</span>11.11 | <span>$</span>1.03 – 1.22 | <span>$</span>1.01 |
| Haiku 4.5 | <span>$</span>3.80 | <span>$</span>0.30 | <span>$</span>0.41 |
| **All five** | **<span>$</span>83.70** | **<span>$</span>9.39 – 12.40** | **<span>$</span>10.47** |

{{< notice "tip" >}}
Run one configuration at a time and look at the result before starting the next.
Each configuration took less than four minutes, so there is no reason to launch all five at once and find a problem five times.
{{< /notice >}}

# The results

All five configurations on the same 364 claims, in the same 13 requests.
No verdict was missing or unreadable, and no request was cut off.

![Cost versus accuracy for five configurations, 30 claims per request](/images/token-cost-quality-whole-review.svg)

| Configuration | Accuracy [95% CI] | Positives / easy / hard negatives | Cost | Per correct answer | Thinking per claim |
|---|---|---|---|---|---|
| **Opus 5, default** | **93.4%** [90.4, 95.5] | 96 / 97 / 83% | <span>$</span>4.81 | <span>$</span>0.0141 | ~288 |
| **Sonnet 5, default** | **90.4%** [86.9, 93.0] | 88 / 97 / 86% | <span>$</span>1.85 | <span>$</span>0.0056 | ~267 |
| Opus 5, low | 86.5% [82.6, 89.7] | 93 / 92 / 64% | <span>$</span>2.39 | <span>$</span>0.0076 | ~22 |
| Sonnet 5, low | 78.8% [74.4, 82.7] | 74 / 90 / 76% | <span>$</span>1.01 | <span>$</span>0.0035 | ~36 |
| Haiku 4.5 | 76.6% [72.0, 80.7] | 82 / 82 / 58% | <span>$</span>0.41 | <span>$</span>0.0015 | 0 |

Thinking text is not returned by Opus 5 and Sonnet 5 by default, but it is billed as output.
So I estimate the thinking tokens as output tokens minus the visible reply.

As in the first post, I compare configurations with McNemar's exact test on the items where they disagree, and correct for running several comparisons on the same data with Holm-Bonferroni:

<table>
<thead>
<tr><th>A vs B</th><th>A right, B wrong</th><th>B right, A wrong</th><th>p</th><th>After correction</th></tr>
</thead>
<tbody>
<tr style="background: rgba(245, 158, 11, 0.18);"><td>Opus <strong>default</strong> vs Opus <strong>low</strong></td><td><strong>31</strong></td><td>6</td><td>&lt; 0.0001</td><td><strong>significant</strong></td></tr>
<tr style="background: rgba(245, 158, 11, 0.18);"><td>Sonnet <strong>default</strong> vs Sonnet <strong>low</strong></td><td><strong>55</strong></td><td>13</td><td>&lt; 0.0001</td><td><strong>significant</strong></td></tr>
<tr><td>Opus default vs Haiku</td><td>71</td><td>10</td><td>&lt; 0.0001</td><td>significant</td></tr>
<tr><td>Sonnet default vs Haiku</td><td>66</td><td>16</td><td>&lt; 0.0001</td><td>significant</td></tr>
<tr><td>Opus low vs Haiku</td><td>55</td><td>19</td><td>&lt; 0.0001</td><td>significant</td></tr>
<tr><td>Opus low vs Sonnet default</td><td>16</td><td>30</td><td>0.054</td><td>not significant</td></tr>
<tr><td>Opus default vs Sonnet default</td><td>18</td><td>7</td><td>0.043</td><td>not significant</td></tr>
</tbody>
</table>

# More thinking made it better

In the first post, Opus at low effort beat Opus at default effort 9 to 0 on the items where they disagreed.
Here it is the other way around: default effort is right on 31 items where low effort is wrong, and wrong on only 6.
Sonnet shows the same, 55 to 13.
Both survive the correction.

Most of the gain is on hard negatives, the wrong reference from the same subsection.
That is exactly where telling a plausible reference from the right one needs some reasoning: Opus goes from 64% at low effort to 83% at default.

I don't think one of the two experiments is "the truth" and the other a fluke.
The setups differ in too many ways.
The first benchmark had sentences citing several works, 20 items answerable by "key not found", fewer abstracts and no context.
All of these make the task less about judging the citation.
My reading, which I have not tested: when the item itself is ambiguous, more thinking gives the model more room to argue itself out of the right answer.
On a cleaner benchmark, the extra thinking goes where it should.

The lesson that survives both experiments: **the effort setting is not a default you can set once.**
It changed direction with the benchmark.
Test it on your own task every time.

# Sonnet at default effort is the best value

Sonnet default scores 90.4% for <span>$</span>1.85.
Opus default scores 93.4% for <span>$</span>4.81, 2.6 times more.
The three points between them are not robust: p = 0.043 on its own, which would not survive the correction for seven comparisons on the same data.

Sonnet default is also at least as accurate as Opus at low effort (90.4% against 86.5%), and cheaper.
So on this task Opus low has no reason to be chosen.

# Where the money goes now

![What each configuration pays for, 30 claims per request](/images/token-cost-configurations-whole-review.svg)

<!-- Same numbers as the chart:
| Configuration | Cache write | Cache read | Claims | Thinking | Verdicts |
|---|---|---|---|---|---|
| Opus 5, default | 18% | 18% | 8% | **54%** | 1% |
| Sonnet 5, default | 19% | 18% | 9% | **53%** | 1% |
| Opus 5, low | 37% | 36% | 17% | 8% | 2% |
| Sonnet 5, low | 35% | 34% | 16% | 13% | 2% |
| Haiku 4.5 | 59% | 26% | 13% | 0% | 2% |
-->

In the first post the bibliography was 71–88% of the costs.
Grouping changes the picture depending on effort.

**At default effort, thinking is now the relevant cost.**
More than half of the cost is thinking tokens, billed at the output price.
The bibliography is about a third.
I would this is good as we are leveraging the model's reasoning instead of paying for re-reading the same text.

**At low effort, the bibliography still dominates.**
Cache writes and reads are about 70% of the costs.
For Opus low, that is one write (<span>$</span>0.88) and twelve reads (<span>$</span>0.85).
Even read only 13 times, a 141,000-token prefix is not free.

**The cache writing (not only reading) is a large share.**
With 364 requests one write disappears among the reads.
With 13 requests it is half of the bibliography cost.
This also means that letting the cache expire costs real money.
<!-- 
# Grouping changes thinking, depending on effort

Compared to one claim at a time, the thinking per claim was about the same at low effort (Opus 1.0×, Sonnet 0.8×), but higher at default effort (Opus 1.3×, Sonnet 2.6×).
With 30 claims in front of it, Sonnet at default effort thinks more about each of them.

This is the part of the cost that cannot be counted in advance, and it is why Sonnet default ended above its estimate.
It does not undo the saving: at default effort the grouped run is still about a sixth of the one-at-a-time estimate.

I cannot say from this run whether the extra thinking is what made the default configurations more accurate.
The benchmark changed at the same time as k. -->

# The same accuracy can hide opposite errors

| Configuration | Wrongly accepted | Wrongly rejected | Answers "supported" |
|---|---|---|---|
| Opus 5, default | 8.8% | 4.4% | 52% |
| Sonnet 5, default | 7.7% | 11.5% | 48% |
| Opus 5, low | 19.8% | 7.1% | 56% |
| Sonnet 5, low | 15.9% | 26.4% | 45% |
| Haiku 4.5 | 28.6% | 18.1% | 55% |

"Wrongly accepted" is the share of the 182 bad citations judged supported; "wrongly rejected" is the share of the 182 good ones judged not supported.

Haiku and Sonnet low are about two points of each other in accuracy.
But Haiku accepts more than a quarter of the bad citations, while Sonnet low rejects more than a quarter of the good ones.
For a citation checker these are very different systems: letting a wrong citation through puts an error into a paper, rejecting a good one costs a few minutes of checking.
<!-- 
The models also moved compared to the first run.
There, Haiku was the most skeptical configuration (38% "supported") and Sonnet low the most credulous (72%).
Here every configuration answers "supported" between 45% and 56% of the time.
Removing the ambiguous multi-citation claims and telling the model what to do without an abstract both remove reasons to say "no".
The context may add reasons to say "yes": the surrounding sentences are on the same topic and cite related work, which can make a reference from the same subsection look plausible.
That would fit the drop on hard negatives for the two models that now lean towards "supported" (Opus low 90% → 64%, Haiku 86% → 58%), but it is not tested yet. -->
<!-- 
# Did the labels leak this time?

In the first project I threw away a perfect 24 out of 24 from a Claude Code agent.
The labels alternated with the item position (odd supported, even not), and the agent, which saw the items side by side, could read the answer off the order.

Grouping 30 claims per request brings back exactly that risk: the model sees many items side by side.
So I checked before trusting the numbers:

- **Position.** "Supported" is 50% at odd and 50% at even positions, and the label changes from one item to the next 49% of the time (a fair shuffle gives about 50%; the old leak gave 100%). Guessing from position alone gives 50.3%.
- **Ids and labels in the prompt.** No pair ids, claim ids, labels or difficulty tags appear in any of the 13 prompts.
- **Key not found.** Every candidate is in the bibliography shown.
- **Answer in the context.** No claim has its correct key or its candidate in its own context, and no item's key is cited in another item's context in the same request.
- **Too good to be true.** Only 1 of the 78 requests (13 per configuration, six runs) came back fully correct, which is what you expect from a configuration at 93%.

The structural difference from the 24/24 case: that was an agent with access to files.
Here each model gets only the prompt through the API, with no tools and no files, so it cannot open the file that holds the labels.

These checks rule out the leaks I know about.
They cannot prove that none exists. -->

# What this doesn't tell you

**What grouping does to accuracy.**
A small departure from the scientific method: I changed the data, the prompt, and grouping *all at once*.
As a result, we cannot isolate the effect of grouping 30 claims into one request. Any difference from the first experiment could be due to any (or all) of the changes.
The obvious control experiment would be to run the original configuration on the same 364 claims, one at a time. You know, change one thing at a time. However, this would cost an estimated <span>$</span>83.70 for the full experiment, and I did not want to spend that much. I write this blog for fun.

**Small differences.**
I ran Haiku twice with identical requests.
Accuracy was 76.6% and 77.7% with an almost identical error profile, but 28 of 364 verdicts (7.7%) changed between the two runs.
Differences of a few points, like Opus default against Sonnet default, need repeat runs before I would rely on them.

**Missing abstracts.**
With and without an abstract for the candidate, accuracy is within a few points for every configuration (Opus default: 94% against 91%).
But only 22 items have no abstract, too few to say more.

**Agents.**
This is still a single call in, verdicts out.
No agent loop, no tools, no idle gaps.

# Conclusion

**Grouping is the biggest saving I found.**
Thirty claims per request cost an eighth of one at a time: <span>$</span>10.47 for five configurations on the whole review, against an estimated <span>$</span>83.70.
It is a larger saving than moving down a model tier, and it costs one numbered list in the prompt.

**Grouping has limits, and they are technical.**
The output must stay under what the SDK accepts without streaming, the request must fit the context window, and no item may give away another one's answer.
The last one is specific to my benchmark, but the general point is not: putting items side by side creates new ways for them to interact.

**Once the shared context is cheap, thinking is the bill.**
At default effort more than half of the cost is now thinking.
The next lever is effort, and effort is not a free choice: on this benchmark, less thinking cost seven points of accuracy for Opus and twelve for Sonnet. So you have to ask yourself whether the savings are worth it.

**Re-run your conclusions when the test changes.**
The finding I would have defended most after the first post, low effort beating default on Opus, reversed on a cleaner benchmark.
The cost mechanics carried over unchanged; the accuracy findings did not.

---

*Rates and endpoint behaviour verified against the Claude platform documentation in December 2026. All figures measured unless marked as estimates.*
