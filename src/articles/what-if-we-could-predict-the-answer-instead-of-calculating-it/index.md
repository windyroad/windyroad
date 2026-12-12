---
date: '2026-12-12'
title: 'What if we could predict the answer instead of calculating it?'
author: 'Tom Howard'
tags: ['ai', 'software delivery', 'testing']
draft: true
---

You've changed three lines of code. Your test suite takes twenty minutes. One test will fail because of your change.

Suppose a model could point to that test and show you where to look in five seconds. You could find and fix the bug before the first run. You'd still run every required test on the fix.

Those times are hypothetical. A warning that arrives in seconds gives you a chance to fix the bug during the minutes you'd otherwise spend waiting. <span data-pull>A predicted test failure is a lead a developer can check before starting the suite.</span> A predicted pass raises the stakes. Would you rely on it enough to skip a test?

## What makes an answer predictable?

I can use today's forecast to decide whether to take an umbrella in Wamberal this afternoon. I wouldn't make the same decision today for 19 June 2028. The forecast needs observations close enough to the day to be useful.

A deterministic test poses a different question. If we fix the code, inputs and execution conditions, the outcome is determined. The model may never see the data or service the test uses. Even with those details, it may struggle to work out what the code will do. Some tests are also cheap enough that running them is the fastest way to find out.

- **Is the outcome determined?** A test with fixed inputs and no source of randomness can have a definite result. A future event can depend on conditions we have yet to observe.
- **Can we predict it from what we have?** A model needs evidence that bears on the answer, and the answer needs to be within the model's demonstrated ability.
- **Does prediction save enough to justify using it?** Count the time and compute for the prediction, the work it triggers and the consequences of errors.

Peter Ukkonen's study gives an example of learning to approximate a known calculation. He trained neural networks to reproduce parts or all of a calculation of how radiation travels through the atmosphere. He checked the predictions against the outputs of the existing code using a year of data kept aside for evaluation. Could a model learn from past code and test results the same way? I'd check it against real test runs to see whether it could give developers an early lead. [Atmospheric radiation study](https://doi.org/10.1029/2021MS002875).

## Flagging a likely failure

Imagine you've moved a rounding operation in a shopping cart. The model flags the test for a percentage discount on a cart with two line items. It points to the changed line and suggests that rounding the total once can produce a different result from rounding each line. You open the test, inspect the example and decide whether the change needs a fix. The predicted failure is a lead you can check. The suite still decides whether the change clears the test gate.

I'd start by asking whether the warning helps the developer find and fix the defect sooner. A false alarm sends someone looking for a bug that doesn't exist. A missed warning at this stage leaves the existing tests to catch the failure. I'd measure how much sooner developers get to a fix and how much extra work the warnings demand.

## When the model predicts and when it stands aside

A purpose-trained language model could use the code and test together to estimate what happens when the test runs. Its training examples would pair the code and test as they existed before a run with the observed result. The model would learn to estimate failure probabilities from those examples. A plausible explanation could help a developer investigate, but it would earn its place by being useful in practice.

1. **Check whether to predict.** If the test depends on a live service or test data the model can't see, run it without a prediction. Start with a kind of test with enough past runs to measure accuracy on its own, such as tests of price calculations.
2. **Estimate the outcome.** Give the model the change, the relevant code and test, and any dependency or environment details known at the time. Predict the chance of failure. If it flags a line of code, check whether that lead helps developers find the cause.
3. **Decide how to use the estimate.** In the warning trial, show the warning only if the chance of failure is high enough to justify a developer's time. Run all the required tests. The same estimate could inform a later study of predicted passes. The cost of letting a faulty change through would set a different threshold.

First calibrate the model's scores on past data. For example, among tests assigned a 10% chance of failure, check whether roughly one in ten fails. Then choose the thresholds for issuing warnings. On a separate set of past runs, measure the missed failures and false alarms those thresholds produce. Fix the thresholds before the live trial.

[SelectiveNet](https://proceedings.mlr.press/v97/geifman19a.html) is a precedent for training a model to answer some inputs and decline others. Its authors measured how error changes as the model makes predictions for a larger share of inputs. That same tradeoff matters here. A low error rate on a small fraction of cheap tests may save very little. [Research on calibration](https://proceedings.mlr.press/v70/guo17a.html) explains why a model's raw scores need checking against observed results. [Research on changing input distributions](https://proceedings.neurips.cc/paper/2019/hash/8558cb408c1d76621371888657d2eb1d-Abstract.html) shows why scores calibrated on yesterday's data can become unreliable as inputs change.

## A first experiment

I haven't run these experiments. I could use OpenAI's Decisions API to ask a general-purpose model two questions before training one of my own. Do the supplied files include the test data and settings that affect the result? How likely is the test to fail? The API uses GPT-6 Luna and can return probability estimates about supplied evidence. I'd verify the answers separately. For the first, I'd have someone familiar with each test check which code, data and settings it needs. Start with complete examples, then withhold a required input from some and see whether the model spots the gaps. For the second, compare the predicted probabilities with what the tests did. [OpenAI Decisions API documentation](https://developers.openai.com/api/docs/guides/decisions).

### Predicting outcomes on past changes

I'd start with one slow suite. Use only what was available at submission, before the first required test starts. That cutoff applies to the model and every comparison. Use the oldest changes for training, later changes to calibrate scores and choose thresholds, and the newest changes to check those choices. Keep retries and near-duplicates together. For a model trained elsewhere, use private changes it could never see or changes made after that model version was released.

Use changes where the full set of tests under study ran. An unrun test has an unknown outcome. Keep flaky tests separate. A test that passes on one run and fails on another gives you an uncertain answer for the same change.

Start with the general-purpose model and a rule that ranks tests by which files changed. A simpler model might also use past failures. Train a purpose-built model if there is room to improve on those approaches. Use held-out runs to compare how much time and compute each candidate needs to return a warning.

Of the tests that failed, measure the share that drew no warning. Of the changes with a failing test, measure the share with no warning about any of their failing tests. Include cases where the model declined to predict. Count false alarms as warnings about tests that would have passed. Also report the share of test runs the model predicted and the share of changes that triggered a warning. A system that warns only about the easiest cases may look precise while leaving most failures to the suite.

### Comparing early warnings with early test results

The simplest way to get earlier feedback might be to run a few relevant tests first. I'd compare three ways to handle a new change under the same limits on test runners and computing time. Choose the warning approach using the results on past runs.

| Group | Test execution | What the developer sees |
| --- | --- | --- |
| Ordinary test feedback | Run the required tests in their usual order. | Report results as usual. |
| Selected tests first | Rank tests by changed files and past failures. Run the highest-ranked tests first, then the rest. | Show results from the highest-ranked tests as soon as they finish. |
| Model warnings | Start prediction at submission and queue the required tests as usual. | Show any warning ready before the first test starts. Report test results as usual. |

All three groups run the same required tests. If the model needs more time than the usual wait before tests start, let the tests start and record that the change received no warning. Assign changes to groups at random and keep the same assignment through retries. If developers are likely to share warnings, assign whole teams at random and account for that when estimating uncertainty.

Start the clock at the first submission. Save that version and run the suite on it separately to find which changes started with a failure. Keep those results hidden from developers and off the queue serving the trial. Across all submitted changes, track elapsed time to a passing run and active time spent investigating and fixing changes. Report the results for initially failing changes as well. Use the same fixed observation window for both measures. Report changes that never pass in that window alongside the time results so they don't disappear from the comparison.

Before starting, agree on the smallest time saving worth adopting, how much extra work a developer can reasonably spend on warnings and how many changes are needed for a useful estimate. Account for related changes from the same developer or team. If the plausible range of results includes both a worthwhile improvement and no improvement, call the trial inconclusive.

If the model identifies the right tests but developers get to a fix just as quickly by running those tests first, use the simpler workflow. If warnings save time, try showing the test name alone and then with a suspected cause in a separate comparison. That would tell us whether the explanation helps. Repeat the evaluation on another repository before drawing broader conclusions.

## Acting on a predicted pass

Suppose early warnings prove useful. Can a predicted pass stand in for running a test? I'd start by recording which runs the model would skip while still running the full suite. That gives us the outcomes we'd otherwise lose.

Facebook researchers first shared [Predictive Test Selection](https://arxiv.org/abs/1810.05286) in 2018. They presented it at the [International Conference on Software Engineering in 2019](https://2019.icse-conferences.org/details/icse-2019-Software-Engineering-in-Practice/22/Predictive-Test-Selection). At merge time, their system used past results to choose which potentially affected tests to run. The full suite ran later on the main branch. The study gives us a way to measure what we lose by running fewer tests. One change can make several tests fail. A single failure can flag the change. The selected tests still flagged almost every change that had a failing test. The authors reported three results.

- The selected tests flagged more than 99.9% of changes with a failing test.
- They surfaced more than 95% of individual test failures.
- Infrastructure costs for testing changes fell by half compared with choosing tests based on build dependencies.

Imagine 10,000 individual test runs, ten of which fail. A model that always predicts a pass is 99.9% accurate. It misses every failure. I'd want three numbers before agreeing to skip anything.

- Of the individual runs we'd skip, what share would have failed?
- Of the changes with at least one failure in the full suite, what share would have no failures left to flag them?
- How much test-running time would we save at that level of risk?

Before looking at the results, set two limits. Set the maximum share of skipped test runs you can accept turning out to be failures, and the maximum share of failing changes you can accept going unflagged. Zero misses in a handful of cases tells you little about rare failures. If the uncertainty still includes more risk than you can accept, keep running those tests. If you go on to skip some runs, keep running the full suite on a random sample of changes to measure both kinds of misses. After a major dependency upgrade or a rewrite of the tests, resume running the affected tests until you have fresh evidence.

A predicted pass needs stronger evidence than a warning a developer can ignore. A team may also require results from execution for a release, regardless of model performance. Where there is discretion, I'd require more evidence before skipping a test if missing a failure would be costly. How much evidence would you need for the changes your team ships?

## Checking behaviour against a specification

A test gives us evidence about a particular case. What I want to know is whether the software behaves as intended. If a specification states that intent precisely, could a model assess the implementation against it directly?

Take one rule for the same shopping cart. A discount must never take the amount owed below zero. Suppose the implementation raises a negative amount back to zero after applying a coupon, then subtracts a loyalty credit. Each discount might have a passing test on its own. A model could propose a cart where the discounts stack and the amount goes negative. Reproduce that case and you have a counterexample to the rule, found outside the original test suite.

The existing suite tells us what happened when those tests ran. To judge whether the cart follows the written rule in all cases, we'd need evidence that goes beyond those tests. If there are few enough possible inputs, you might be able to check every case. A proof can establish that a rule holds for all inputs under stated assumptions. A separate implementation of the rule can help check the cases you evaluate. Known counterexamples can show whether the model recognises violations.

I'd compare the model with a property-based testing tool, which generates inputs to check a stated rule. Give both the same time to find a new, reproducible counterexample. Whether a prediction can ever provide enough evidence to satisfy a particular requirement is a separate experiment.

## Where else could prediction pay?

In a 2023 study, [GraphCast](https://www.science.org/doi/10.1126/science.adi2336) generated a ten-day forecast in under a minute on specialised Google hardware. It was more accurate than the conventional forecast on about nine out of ten of the 1,380 comparisons. Those comparisons cover different weather measures, times into the forecast and, where relevant, heights in the atmosphere. The result applies to forecasts within that study's ten-day horizon.

An arrival estimate based on similar past trips might be enough to decide when to leave without calculating a full route. An estimate of cooking time might help me plan dinner given the dish, oven and temperature. I still need to make the trip and cook the meal. A forecast of loan default or insurance claim risk involves future events, much like the rain forecast. Evidence about how well a model reproduces a fixed computation tells us little about those events.

A practical place to start is a calculation you run often just to get an answer. Take a sample of past runs. Record what was known before each run and what it cost to get the answer. Estimate what a wrong answer would have cost. That gives you a baseline even if nobody trains a model.

I'd try early warnings on one slow test suite first. How much sooner would you need to get useful feedback, and how much investigation would you trade for it?
