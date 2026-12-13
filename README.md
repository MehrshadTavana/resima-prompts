# ReSIMA agent prompts

These are the prompts used by the agents in:

> Mehrshad Tavana, Samridhi Vaid, Mohamed Abdalla, Randy Goebel, and J. Ross Mitchell.
> *ReSIMA: A Recursive Self-Improving Multi-Agent LLM-as-a-Judge Framework for Hallucination and Omission Detection and Correction in Clinical Notes.*
> W3PHIAI-27 (AAAI-27 workshop), Springer *Studies in Computational Intelligence*, to appear.

**What is and isn't here:**
- **Included:** prompt text and the note template only.
- **Not included:** data, model outputs, or code.
  - The emergency-department (ED) benchmark and the production notes are governed by data use agreements and are not public.
  - PriMock57 is a public corpus and is available from its authors.
  - Code and an extended version of the paper are available from the authors on reasonable request.

## Files

| File | Agent | What it compares | Inputs (placeholders) | Output |
|---|---|---|---|---|
| `prompts/hallucination.txt` | Agent 1: hallucination detection | note → transcript | `{transcript}`, `{note}` | JSON with `hallucination` and `irrelevant` lists |
| `prompts/omission.txt` | Agent 2: omission detection | transcript → note | `{transcript}`, `{note}` | JSON with an `omission` list |
| `prompts/factual_error.txt` | Agent 3: factual-error detection | transcript ↔ note | `{transcript}`, `{note}` | JSON with `errors` and `transcript_errors` lists |
| `prompts/correction.txt` | Correction agent | applies findings to the note | `{note}`, `{transcript_judging_llm_output}` (findings of Agents 1 and 3), `{omission_output}` (findings of Agent 2) | The refined note, as plain text |
| `prompts/self_improvement.txt` | Prompt self-improvement agent | reviews detection outcomes on a sample of cases | See *What you receive* in the prompt | JSON with one entry per detection prompt: `revise`, `systematic_weakness`, `rationale`, `revised_prompt` |
| `prompts/injection.txt` | Error injection (builds the synthetic benchmarks) | corrupts an original note | `{transcript}`, `{result_note}` (the original note), `{structure}` (the note template below) | The corrupted note, as plain text |
| `prompts/note_template_full_visit.txt` | Full-visit note template | — | none | Passed to the injection prompt as `{structure}` |

**Note template:**
- Every note in the study follows the full-visit template, which is written as a note-writing instruction followed by the section layout.
- Sections marked "omit if no data" are dropped when the encounter has nothing for them, so a missing heading is not by itself an omission.
- The correction agent's structure lock keeps these sections' headings and order.

**Placeholders and JSON fields:**
- Placeholders in braces are replaced with the case's text before each call.
- Each detection finding has the fields `location`, `error`, `rationale` and `exact_content`. `exact_content` is the verbatim span that findings are matched against.

## How the prompts fit together

The paper (Sect. 3) describes the full pipeline. It runs two loops.

**Pass loop (per case, at most 8 passes):**
- The three detection agents run in parallel on the transcript and the current note.
- The correction agent applies their merged findings to produce the next version of the note.
- Detection agents never see earlier findings.
- The loop stops when a pass reports nothing new.

**Prompt loop (per dataset, at most 8 rounds):**
- After each round, the self-improvement agent reviews a fixed sample of 8 completed cases.
- It may revise any of the three detection prompts.
- A revision is discarded if it drops a placeholder or renames a JSON field.

**Single-pass baseline (SP-1):** this is not a separate file. It is built from the three detection prompts:
- concatenate them;
- replace their boundary rules with one instruction to label each finding's `category`;
- merge the three JSON schemas into one;
- tell the judge to work through the note once (Sect. 3.3 of the paper).

The figures in the paper's extended version render these prompts with the placeholders shown as `[TRANSCRIPT]`, `[NOTE]`, `[HALLUCINATION_AND_ERROR_FINDINGS]` and `[OMISSION_FINDINGS]`.

## Citation

```bibtex
@incollection{tavana2027resima,
  title     = {{ReSIMA}: A Recursive Self-Improving Multi-Agent {LLM}-as-a-Judge Framework
               for Hallucination and Omission Detection and Correction in Clinical Notes},
  author    = {Tavana, Mehrshad and Vaid, Samridhi and Abdalla, Mohamed and
               Goebel, Randy and Mitchell, J. Ross},
  booktitle = {International Workshop on Health Intelligence (W3PHIAI-27)},
  series    = {Studies in Computational Intelligence},
  publisher = {Springer},
  year      = {2027},
  note      = {To appear}
}
```

## License

The prompt texts are released under the Creative Commons Attribution 4.0 International license (CC BY 4.0). See `LICENSE`.
