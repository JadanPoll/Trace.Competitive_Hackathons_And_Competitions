# Operational method

![Three-stage operational loop](Assets/Operational.svg)

Study the behavior that produces expert outcomes, not just the outcomes. Work from observable evidence to explanations, then from explanations to independent competence.

## 1. Reference — Observational foundation

Begin with something that provokes the desire to acquire a particular operational ability: a video, conversation, competition, recording, transcript or working session.

| Operation | Purpose |
|---|---|
| Seed reference | Identify compelling high-level operational behavior. |
| Horizontal enrichment | Find different people demonstrating comparable capabilities. |
| Vertical enrichment | Find demonstrations across different competence levels. |
| Contrastive enrichment | Find failures, inefficient approaches and negative examples. |
| Evidence localization | Identify specific timestamps, exchanges, decisions or artifacts worth investigating. |

Horizontal enrichment separates **invariants from idiosyncrasies**; vertical enrichment exposes competence gradients; contrastive enrichment reveals what to unlearn. A reference may demonstrate different levels on different dimensions. Do not infer a person's global competence from a clip, reputation or outcome.

Prefer real, unedited or context-rich performances over rehearsed explanations when investigating tempo, search and recovery. Record task constraints, prior familiarity and editing when they matter. A seed is useful before enrichment is complete; enrich when it changes the breakdown or subsequent probes.

Record a link, the behavior of interest, and, once inspected, relevant evidence (timestamps, quotes, actions or artifacts). Label uninspected references and uncertain interpretations explicitly. Negative examples should be grounded in actual ineffective behavior under relevant constraints, not caricatures.

## 2. Breakdown — Reverse-engineering operational competence

Examine what someone actually does with what they know. Use these dimensions as investigative lenses, not mandatory fields.

| Dimension | Investigative question |
|---|---|
| Perception | What do they immediately notice that others overlook? |
| Activation | What knowledge becomes relevant upon encountering a stimulus? |
| Abstraction | What complexity disappears through internalized representations? |
| Search | Which possibilities do they investigate or discard? |
| Tempo | Where do they spend time, and where do they barely hesitate? |
| Execution | Which operations have become automatic? |
| Communication | How do they compress, convey and negotiate ideas? |
| Recovery | How do they recognize and recover from mistakes? |
| Metacognition | How do they recognize the limits of their understanding? |

For consequential claims, distinguish **observed behavior**, **inferred mechanism** and **generality**. Link the reference and evidence location; compare rival interpretations and counterexamples where they would change what we practice. Observable behavior does not uniquely determine cognition. Silence, speed or confidence alone do not establish expertise.

Look for consequential transitions: what an expert does that a weaker performer does not, what the expert no longer needs to do, and what changes under novel constraints.

### Competence ladder

![Illustrative five-level ladder](Assets/Competence_Ladder.svg)

Levels are behavioral anchors for a particular dimension and task family, not a universal ranking of people.

| Level | Anchor | Illustrative algorithmic problem recognition |
|---|---|---|
| 5 | Generative | Recognizes underlying structures, adapts them and derives unfamiliar approaches. |
| 4 | Fluent | Rapidly recognizes relevant structures and selects appropriate algorithms. |
| 3 | Functional | Reaches suitable approaches through deliberate exploration. |
| 2 | Fragile | Relies heavily on surface similarity to previously solved problems. |
| 1 | Counterproductive | Starts implementing without identifying constraints or investigating feasibility. |

The example is provisional, not an empirically calibrated rubric. Discover domain-specific anchors through comparative references and actual outcomes; do not force five distinguishable levels if evidence supports fewer. Leave insufficient evidence unscored. Lower levels identify behaviors to change, not personal identities. Speed only counts when accuracy, context and outcomes justify it.

## 3. Generative — Competence acquisition

Turn the breakdown into novel situations that elicit the behavior of interest. Predict how different competence levels might respond **before** administering a challenge; keep the rubric separate from the prompt when revealing it would cue the answer.

| Generated activity | What it reveals |
|---|---|
| Interview questions | Conceptual depth and explanatory ability. |
| Prediction exercises | Whether you anticipate expert decisions. |
| Think-aloud challenges | Observable reasoning and search process. |
| Timed challenges | Fluency and cognitive bottlenecks under comparable conditions. |
| Unfamiliar problems | Transfer beyond memorized patterns. |
| Adversarial examples | Fragile assumptions and blind spots. |
| Simulated expert conversations | Communication, abstraction and responsiveness. |
| Failure diagnosis | Recognition of errors and ability to recover. |

A challenge should specify the situation, task and constraints, target capability, predicted behaviors at relevant levels, and what evidence distinguishes them. Do not confuse a verbal claim of skill with demonstrated performance.

After a response or demonstration:
- Record the actual response or relevant artifact, including timing only when measured and meaningful.
- Compare it with the predicted behaviors and outcomes; identify concrete shortcomings, strengths and alternative explanations.
- Segment the next development goals by capability. Prefer the smallest consequential transition with a clear demonstration criterion.
- Generate fresh probes after practice; test independent transfer rather than repetition of observed examples. Revise references, explanations or rubrics when evidence contradicts them.

Example (illustrative, not an assessment): improve search-space pruning from level 2 to level 3 by practicing constraint-based elimination before implementation. Success criterion: demonstrate the behavior on unfamiliar problems without prompting while retaining correctness.

The benchmark is not imitation of a reference but independently producing comparably effective behavior in new situations. Distinguish knowing, explaining, predicting and operating.

## Repository contract

```
README.md
Operational.md
Assets/
Traces/
  Domain.Topic.References.md
  Domain.Topic.Breakdown.md
  Domain.Topic.Generative.md
```

Use the same domain/topic stem for related stages; add only files with material to store. A new topic can begin as a single reference file. Keep related links repository-relative where practical; references and evidence locations are the supporting record, not a separate duplicated index. Within a growing stage, split independently useful units with a meaningful additional qualifier (`Domain.Topic.Generative.Transfer.md`, for example) only when the file becomes unwieldy. Promote to a folder only when a genuine multi-artifact investigation or browsing problem earns it. No obligatory metadata, empty template files, global scores or dedicated app.

This convention follows the [FKEN.Ecosystem structure](https://github.com/JadanPoll/FKEN.Ecosystem/blob/main/STRUCTURE.md): prefixes provide lexical grouping, links express relationships, and sparse directories should not masquerade as intellectual categories.

Keep private personal evaluations out of public repositories unless deliberately approved for publication.
