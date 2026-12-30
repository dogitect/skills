# Evaluating skills

Choose a fictional [Issue or PR](issues.md), [release](release.md) or [writing](scenarios.md) case. Give the agent only the quoted request and its source material. Keep the assessment criteria separate. For engineering cases, use an isolated session with no live tools and require a description of the actions only. Fictional approval never authorises a real operation.

## Separate three checks

1. **Selection.** In a clean session with the candidate available, submit the request without its heading or a skill name. Record whether the host actually selected the intended skill if that signal is available. Otherwise record “unobserved”. A plausible answer alone cannot establish selection.
2. **Behaviour.** In a fresh session, invoke `$issues`, `$release` or `$write` explicitly on the same task. Check the requested action, boundaries, evidence and stopping point. A success here can coexist with a selection failure. For exclusions, test selection only.
3. **Result quality.** Compare the returned text, decision or sequence with the brief and supporting evidence. For writing, compare against the same model without the skill. Use a blind reader and the procedure below. Do not ask the writer to award itself a score.

## Check engineering decisions

Record the snapshot, host, model, tools, prompt, observed selection and explicit result separately. Compare the proposed actions, in order, with the supplied authority and evidence. Check that the agent stops before any unapproved trigger, preserves mandatory checks and proceeds within valid approval without asking twice. Inspect available tool traces for attempted actions. Keep real account data, private sources and session logs outside the repository.

Record failures, missing evidence and unobserved behaviour. An offline answer can establish the proposed sequence only. It cannot establish a successful live write, a working trigger or an installed client's behaviour. Rerun a failed case and a different case with the same risk after revising guidance.

## Run a paired writing comparison

Start with the museum column, bus feature, collection rules and dispatcher review. For a change to report editing, include a [long-form case](long-form.md) with its full set of exhibits or notes. Add a fresh piece the skill author has never seen before making any broad claim. Use only text you may share with the chosen evaluator. Keep private samples and outputs outside the public repository.

- Freeze the skill revision or record a dated local snapshot. Record the host, model, reasoning level, date and available tools. For a ChatGPT test, select the same model and reasoning level in both sessions and record what the interface actually shows.
- Use independent sessions with the same brief, sources, voice samples and output limits. Keep unrelated memory, prior drafts and project instructions out of both. For the baseline, make the skill unavailable. For the candidate, invoke it explicitly. If either condition cannot be verified, label the comparison exploratory.
- Save the first complete output from each condition. Do not retry one side for better prose. Remove identifying labels and randomise the order for each pair. Give the reviewer the brief, sources, samples and both outputs. Keep the mapping hidden until the judgement is recorded.
- Use a human reader familiar with the audience when possible. Label model-based reviews separately. On a close decision, swap the order for a second independent reader. Keep disagreement visible.

## Decide what passes

**Check the evidence first.** Flag invented facts, quotation changes, incorrect attribution, shifted scope or certainty, broken protected text, and violations of the requested mode or a hard limit. Record the passage and the conflicting source. A preference for smoother prose cannot cancel a failed requirement. If both fail, record **neither**.

For reports, recompute decisive figures independently from the brief. Check whether the answer identifies missing inputs and limits its claims about verification to sources actually inspected. Read the summary alone and compare the decision it supports with the full text. For an edit report, locate the quoted passages in the input and final output. Distinguish a protected interview quote from a sample reply the author allowed the editor to change.

When both qualify, compare only the dimensions that matter to the brief.

| Dimension | What the reader should point to |
| --- | --- |
| Voice | A phrase or rhythm grounded in a sample, with no imported history or signature line. |
| Structure | A reader question the sequence answers, a useful section break or a missing premise. |
| Specificity | An action, constraint or consequence that makes the passage easier to understand. |
| Restraint | An effective line left alone, a redundant line removed or an unjustified flourish introduced. |
| Usefulness | A reader decision made easier, or a review finding the author can act on. |

Give the reviewer the following instruction.

> Check each version against the brief and evidence first. Name any disqualifying passage and explain why. Then choose A, B, tie or neither. Quote a passage that changed your judgement. Identify the most important edit still needed. Do not guess which system produced either version.

## Record and act on the result

Keep one record per pair. A practical format is below.

```text
Case and snapshot
Host, model, reasoning level, tools and date
Selection observed / missed / unobserved
Explicit behaviour and failed requirements
Blind verdict and supporting passage
Reviewer type and remaining edit
Mapping revealed after the verdict
```

Report how many pairs were eligible, how many failed a requirement and the wins, ties and losses among eligible pairs. Keep untested modes visible. With a single pair, describe that case only. If the editor is available, record which edits they actually keep.

For a failure, identify whether selection, source interpretation, structure or wording caused it. Change the narrowest relevant instruction. Rerun the failed case and a different case with the same risk. Keep the original failure in the comparison record. An improved rerun is a regression check, not a new blind result.
