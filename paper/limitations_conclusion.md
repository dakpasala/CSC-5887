# Draft: Limitations and Conclusion

Rough draft for paraphrasing. Numbers are test-set results from `paper/experiments.md`. Target length: about ¾ of a page
for both sections combined.

---

## VII. Limitations

**What the predictions mean.** Our model estimates the deadlift that lifters with similar recorded characteristics
usually achieve at the same meet. It does not forecast future strength, estimate a lifter's maximum, recommend attempts,
or diagnose weaknesses. Errors and residuals should not be read as evidence of under- or over-performance by any
individual. All input effects are predictive associations, not causal effects. This applies especially to equipment
and federation, whose populations differ in age, sex, and experience.

**Data and identity.**

- **Identity errors.** Lifters are identified by name plus OpenPowerlifting's "#n" disambiguation suffix. Same-name
  athletes who were never split, or one athlete recorded under two spellings, could place one person in both training
  and test. The audit flags 2.0% of lifters (16,094) with inconsistent birth years.
- **Recording gaps.** Attempts are reported for only about 46% of results. Age is still missing for 30% after
  filling from age classes. Equipment is a rules category, not what the lifter actually wore.
- **Scope.** We study successful full-power results only, so findings do not extend to failed lifts, other events,
  or lifters outside competitive powerlifting.

**Model choices.**

- **First-time lifters.** About 13 kg error remains, and with only same-meet inputs the ResNet trails LightGBM
  slightly (by 0.2 kg).
- **Unseen equipment.** The network transfers poorly to equipment categories absent from training (+2 to +4.5 kg). Its
  *unknown* input is never active during training, so it has no learned default for a new category. Trees degrade far
  less.
- **Limited tuning.** The ResNet uses default settings, the neural-network searches were small (6–8 trials), and some
  architectures were not tested, including FT-Transformer and the ResNet without skip connections. Larger searches
  might recover a few tenths of a kilogram at most, given how close all model families ended up.

**Evaluation.**

- **Follow-ups chosen after seeing test results.** Later experiments were designed after earlier protocol-A test
  results were known, so protocol-A gains may be slightly optimistic. Protocol B, never used for any choice, shows the
  gains hold (0.26 kg on B versus 0.12 kg on A). Even so, there is no fully untouched final test set.
- **Correlation within meets.** Confidence intervals resample whole lifters but not meets, so meet-level correlation
  is not captured.
- **Transfer and ranges.** Transfer results use one seed. The 80% ranges hold on average and across major
  subgroups, but they are not guaranteed for every individual lifter.

---

## VIII. Conclusion

We studied how accurately a powerlifter's competition deadlift can be predicted from information available before
the lift, using 2.59 million OpenPowerlifting results from 788,075 lifters. We built a leakage-controlled pipeline and
evaluated it on unseen lifters, later meets, and never-seen federations and equipment.

**Main findings.**

- **Same-meet accuracy (RQ1).** From squat, bench, bodyweight, age, sex, and equipment alone, our tabular ResNet
  reaches 14.3 kg mean absolute error. That is about a third less than a squat-ratio rule.
- **Inputs (RQ2).** Every input group adds accuracy, with shrinking returns. The network needs more inputs than tree
  models to catch up, but overtakes them once context features are added.
- **History (RQ3).** Lifter history is by far the most valuable information. It cuts error for returning lifters by
  6.3 kg, to 8.07 kg, and beats simply repeating the last deadlift by 5.4 kg.
- **Generalization (RQ4).** Accuracy holds on meets up to two years after training (9.09 kg) and on unseen
  federations (+0.3 to +1.2 kg). Unseen equipment categories remain the main weakness for the network.

Overall, two ResNet specialists, one for first-time and one for returning lifters, achieve **9.59 kg** on unseen
lifters, with calibrated 80% ranges (80.2% test coverage, about ±14 kg).

**Architecture matters less than information.** Our most consistent finding is that the model choice mattered far
less than what the model sees:

- **Model families:** trees, embedding MLPs, residual networks, and sequence models all land within about 0.1 kg once
  history is included.
- **Capacity and tuning:** 25× larger networks, 10× more data, and tuning each changed the error by 0.2 kg or less.
- **Added information:** lifter history, by contrast, reduced error by over 6 kg.

A simple residual network is therefore enough. The remaining error is likely limited by what competition records
contain, such as deadlift-specific strength and day-to-day variation, rather than by model capacity.

**Future work.**

- **Mask categories during training.** Randomly replacing categories with *unknown* would teach the network a sensible
  default and likely fix its weakness on unseen equipment.
- **Add new information.** Training data, deadlift style, or body measurements would add information that no
  architecture can extract from current records.
- **Calibrate per lifter.** Uncertainty that is calibrated for each individual, not just on average, would make the
  ranges more useful as reference values for athletes and coaches.

---

## Notes for the team

- **If space is tight:** keep the Limitations bullets on "What the predictions mean," "Follow-ups chosen after seeing
  test results," and "Unseen equipment," since reviewers look for these. Cut "Correlation within meets" first.
- **Conclusion length:** the "Architecture matters less than information" paragraph is the paper's main takeaway. Keep
  it even if the RQ summary gets shortened to one line each.
- **Headline number:** the conclusion reports the **ResNet's 9.59 kg** as the main result. If you also want the blend,
  add: "a validation-weighted blend of all models reaches 9.54 kg."
