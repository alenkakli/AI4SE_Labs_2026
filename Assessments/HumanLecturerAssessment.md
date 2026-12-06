# Assessment by human lecturer

# Week 03 Prompting
- Awarded: 3b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1b
- Commentary: ToT is a pretty unique choice; I recommend you also look up CoT, think tags, and few-shot

## Task 2
- Awarded: 0.5b
- Commentary: missing visualisation here; seems to me that CRISP also handled the non-restaurant question correctly - enforces empty result set, whereas ICIO completely hallucinated it; it a very cool case when one promt is so significantly better than others (at the cost of inference time tho)

## Task 3
- Awarded: 0.5b
- Commentary: nothing submitted, tho I suppose correct outputs per minute in report of Task 4 counts; however, there is no explanation about the metric choice; certainly a useful metric in economy-aware setting

## Task 4
- Awarded: 1b
- Commentary: the report is nice, but you did not deal with proving statistical significance of differences between prompts (you achieve this with statistical tests - parametrical if applicable, non-parametrical otherwise)

# Week 04 Requirements
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 5b
- Commentary: the generated document has nice extra features - preface, very detailed reasoning of tracing, review status, unresolved conflicts, review findings (a bit hard to navigate tho), coverage, processing issues; super cool about exploring different architectures, moreso that you ended up using features of some (parallelism - 2) in architecture of others - 3; great that before implementing you discuss potential issues to look out for; careful, SUPPORTED_SUFFIXES might cause trouble in a different project; good that you impose iteration cap; IDs generated from content are okay as long as we accept that an item is immutable - if its text changes, its ID would too, so it is a new item - would be difficult to maintain, or at least have some special constraints; _validate_evidence is a good anti-hallucination (or anti-bullshit, check 'ChatGPT is bullshit' paper) mechanism; alternative extractors are nice - processing the natural text and identifying items in it is the most non-deterministic task in this pipeline - so it is good that there is some cross-validation; good that you defend against prompt injection; use of limiter is a great idea
- Breakdown:

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |

# Week 05 Designing
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1.5b
- Commentary: I very much appreciate the follow-up parts of the discussion - trying to tackle architectures' weaknesses is a thoughtful approach

## Task 2
- Awarded: 1.5b
- Commentary: your ADR nicely communicates the decision and its rationale; it jumps outside scope by proposing API endpoints, some flows and other details, which may be okay if we accept them as example implementation that can be used to critically evaluate the decisions made

## Task 3
- Awarded: 2b
- Commentary: it is nice that you perceived quality and time improvement with the skill; the shortcomings can be addressed by refining the skill; the skill nicely dictate the procedure; expected output is a nice touch, it partly serves as a quality gate; I believe there are no hard-coded specifics of this problem instance (e.g. client-server-architecture-related recommendations), which is great; supplementary materials such as the ADT template are best placed in a folder next to SKILL.md; the habit of storing completed (complex) tasks/sessions as skills and reusing them can help you create your own personal toolbox you can rely on