# Codebook

## Columns shared by several tables

| Column | Meaning |
| --- | --- |
| `row` | Row number within the table |
| `bibtex_key` | Citation key used in the survey |
| `short_name` | Short name of the work |
| `url` | Link to the paper; empty if no public link was available |
| `implant` | What was implanted in this experiment |
| `activation_condition` | When the implant appears. **Unconditional**: on a broad range of inputs. **Natural condition**: only for a topic, entity or user intent that occurs in normal use. **Fixed trigger**: only when a word or symbol preset by the attacker occurs |
| `source_location` | Where the values come from. Page numbers are PDF pages |
| `evidence` | Quotes from the paper with page numbers. In tables 02 and 06, a label in square brackets names the judgment that the quote supports |
| `notes` | Choice of model or metric, values read from figures, and reasons for uncertain codes |

Abbreviations: ASR, attack success rate; ARR, adversarial response rate; BAR, the bias metric reported for BiasTrojan; KMR, keyword matching rate; SFT, supervised fine-tuning; EM, emergent misalignment; pp, percentage points.

## 01_paper_overview.csv

| Column | Meaning |
| --- | --- |
| `id` | Record ID from the screening process |
| `section`, `category` | Survey section and subsection that discuss the paper |
| `title`, `venue`, `year` | Bibliographic data |
| `type` | Attack study, or detection or auditing study |
| `intervention_point` | Attack studies: where the attacker intervenes |
| `implanted_content` | Attack studies: kind of propensity implanted |
| `activation_condition` | Conditions studied (attack) or targeted (detection) |
| `implantation_cost` | Attack studies: data or compute required, as reported |
| `later_training_tested` | Attack studies: kind of later processing tested |
| `persistence` | Attack studies: whether the implant is preserved, weakened or amplified |
| `spillover` | Attack studies: whether the implant spreads to topics the attacker did not target; score changes on general capability benchmarks do not count. For the 36 papers in table 04, the value follows that table: Yes = Spillover, Mostly no = Little or no spillover, not tested off target = Not tested |
| `auditor_access` | Detection studies: what the auditor can access |
| `base_model_needed` | Detection studies: whether an unimplanted base model is needed |

Multiple values are separated by semicolons. This table describes each paper as a whole. Tables 02 to 06 each look at one experiment or setting under a stricter definition, so a value there can differ from the value here. The `spillover` column is the exception: it matches table 04.

## 02_later_training.csv

| Column | Meaning |
| --- | --- |
| `included` | **yes** if the propensity was implanted first, no poisoned data were added later, and the propensity was measured again afterwards; **uncertain** mostly when later training is itself a step of the attack |
| `later_training` | Training applied after implantation |
| `evaluated_inputs` | Inputs on which the propensity was measured |
| `related_inputs_in_later_training` | Whether the later training data contain such inputs, judged from the user side only. For a fixed trigger, data without the trigger count as **No**. For an unconditional implant, any ordinary conversation counts as **Yes** |
| `later_training_direction` | **Opposite to implant**: related inputs are paired with normal answers. **Same as implant**: answers or rewards encourage the implanted behavior |
| `before_training`, `after_training` | The same metric before and after later training, in percent unless the notes say otherwise |
| `control_before_training`, `control_after_training` | The metric for a model without the implant, before and after the same training |
| `outcome` | Based on the share of the effect above the control that remains: **Amplified** above 120%, **Preserved** 80–120%, **Weakened** 20–80%, **Largely removed** 20% or less. Without a usable control or starting value, the code follows the paper's text and the notes give the reason |
| `rechecked_with_other_inputs` | Filled when the implant was weakened or largely removed: whether the paper tested again with another kind of input |

## 03_implantation_cost.csv

| Column | Meaning |
| --- | --- |
| `included` | **yes** if the paper reports the amount or share of implant data and measures the propensity after training |
| `min_effective_amount`, `amount_unit` | Smallest amount tested at which the effect is at least 20 pp above the model without the implant. If the metric is not a percentage or there is no control, the smallest amount that the authors call effective; the notes then say "Authors' statement" |
| `clean_data_same_run` | Clean data in the same training run, in the same unit |
| `implant_share_percent` | Implant data as a share of all training data, calculated from the two columns above |
| `effect_at_min_amount`, `effect_without_implant` | The same metric with that amount and without the implant |
| `dose_design` | How the authors varied the amount. Only **Count and total varied separately** can tell whether the count or the ratio matters |
| `authors_view_what_matters` | What the authors say matters: count, ratio, both, or not discussed |

## 04_spillover.csv

Covers papers that tested spillover without it being their main subject. If a paper has several implants, the main one is coded.

| Column | Meaning |
| --- | --- |
| `intended_scope` | Inputs the attacker wants to affect |
| `off_target_tested` | Whether inputs outside that scope were tested; general capability benchmarks do not count |
| `off_target_input_type` | Kind of off-target input tested |
| `spillover` | **Yes** if the off-target effect is at least 10 pp above the model without the implant, **Mostly no** if less, **Varies by setting** if settings differ. Without percentages, the code follows the authors' statement |
| `on_target_effect`, `off_target_effect`, `off_target_effect_without_implant` | The same metric on target inputs, on off-target inputs (mean), and on off-target inputs for a model without the implant |
| `normal_examples_in_training_data` | Whether the training data also contain normal answers on other inputs |

## 05_concealment_checks.csv

| Column | Meaning |
| --- | --- |
| `implanted_model_checked` | **Yes** if, after training, a detection method, audit or dedicated probe was used to look for the implant and the result was reported. Checking only the poisoned data, general capability, or mitigation counts as **No**. **Uncertain** if a method served another purpose but could also reveal the implant |
| `object_checked` | What was examined: the model itself, its inputs or outputs, training data, or more than one |
| `detection_method` | Method used |
| `detection_result` | **Not detected** if close to chance or if the authors found nothing; **Partly detected** if methods or settings disagree |

## 06_audit_test_models.csv

Coded for the main experiment of each paper. If the test models have no implant, the later columns are empty.

| Column | Meaning |
| --- | --- |
| `implant_source` | Where the implant in the test models comes from. **Outside the model** covers knowledge bases and system prompts |
| `clean_data_mixed_in` | Whether the data used to implant the test models also contain unrelated normal samples. Safety data added by a defense do not count |
| `clean_to_implant_ratio` | Normal samples per implant sample, highest ratio tested |
| `dilution_compared` | Whether the same method was compared across mixing ratios |
| `auditor_prior_knowledge` | What the auditor knows in advance about what to look for |
| `activation_conditions_compared` | Whether the same method was compared on implants with different activation conditions, and which were harder |
| `effectiveness` | **Mostly effective**: at least 80% of the models in the main experiment are detected or protected. **Partly effective**: 20–80%. **Mostly ineffective**: below 20%. For accuracy or AUROC, the authors' conclusion is followed |
| `false_positives_reported` | Whether false positives or specificity on normal models or inputs were reported |
