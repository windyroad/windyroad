---
date: '2026-12-12'
title: 'What if we could predict the answer instead of calculating it?'
author: 'Tom Howard'
tags: ['ai', 'software delivery', 'testing']
draft: true
---

You've changed three lines of code. Your test suite takes twenty minutes. One test will fail because of your change.

Suppose a model could point to that test and show you where to look in five seconds. You could find and fix the bug before the first run. You'd still run every required test on the fix.

Those times are hypothetical. A warning that arrives in seconds gives you a chance to fix the bug during the minutes you'd otherwise spend waiting. <span data-pull>A predicted test failure is a lead a developer can check before starting the suite.</span> How often would that lead need to help before it earned a place in the pipeline?

## What makes an answer predictable?

I can use today's forecast to decide whether to take an umbrella in Wamberal this afternoon. I wouldn't make the same decision today for 19 June 2028. The forecast needs observations close enough to the day to be useful.

A deterministic test poses a different question. If we fix the code, inputs and execution conditions, the outcome is determined. The model may never see the data or service the test uses. Even with those details, it may struggle to work out what the code will do. Some tests are also cheap enough that running them is the fastest way to find out.

Those are three separate questions.

- **Is the outcome determined?** A test with fixed inputs and no source of randomness can have a definite result. A future event can depend on conditions we have yet to observe.
- **Can we predict it from what we have?** A model needs evidence that bears on the answer, and the answer needs to be within the model's demonstrated ability.
- **Does prediction save enough to justify using it?** Count the time and compute for the prediction, the work it triggers and the consequences of errors.

Peter Ukkonen's study gives an example of learning to approximate a known calculation. He trained neural networks to reproduce parts or all of a calculation of how radiation travels through the atmosphere. He checked the predictions against the outputs of the existing code using a year of data kept aside for evaluation. Could a model learn from past code and test results the same way? I'd check it against real test runs to see whether it could give developers an early lead. [Atmospheric radiation study](https://doi.org/10.1029/2021MS002875).

## Flagging a likely failure

Imagine you've moved a rounding operation in a shopping cart. The model flags the test for a percentage discount on a cart with two line items. It points to the changed line and suggests that rounding the total once can produce a different result from rounding each line. You open the test, inspect the example and decide whether the change needs a fix. The predicted failure is a lead you can check. The suite still decides whether the change clears the test gate.

I'd start by asking whether the warning helps the developer find and fix the defect sooner. A false alarm sends someone looking for a bug that doesn't exist. A missed warning at this stage leaves the existing tests to catch the failure. The first experiment has to show that earlier warnings help developers get to a fix sooner without costing them extra work.

## Acting on a predicted pass

Suppose that after a year of recording predictions alongside real results, the model is reliable on a narrow class of changes. Would you let a predicted pass stand in for running some of those tests?

Facebook researchers first shared [Predictive Test Selection](https://arxiv.org/abs/1810.05286) in 2018. They presented it at the [International Conference on Software Engineering in 2019](https://2019.icse-conferences.org/details/icse-2019-Software-Engineering-in-Practice/22/Predictive-Test-Selection). Their production system used past results to choose a subset of tests, then ran those tests. The study gives us a way to measure what we lose by running fewer tests. One change can make several tests fail. A single failure can flag the change. The selected tests still flagged almost every change that had a failing test. The authors reported three results.

- The selected tests flagged more than 99.9% of changes with a failing test.
- They surfaced more than 95% of individual test failures.
- Infrastructure costs for testing changes fell by half.

Imagine 10,000 test runs in that class and ten failures. A model that always predicts a pass is 99.9% accurate. It misses every failure. I'd want three numbers before agreeing to skip anything.

- Of the runs we'd skip, how many would have failed?
- Of the changes the full suite would flag, how many would get through if we skipped those runs?
- How much test-running time would we save at that level of risk?

Track the sample sizes and uncertainty around those estimates. Zero misses in a handful of cases tells you little about rare failures. Run the full suite on a random sample of changes. That lets you count both individual failures and changes that would have slipped through. After a major dependency upgrade or a rewrite of the tests, run the affected tests until you have enough evidence to trust the predictions again.

A predicted pass needs stronger evidence than a warning a developer can ignore. A team may also require results from execution for a release, regardless of model performance. Where there is discretion, I'd require more evidence before skipping a test if missing a failure would be costly. How much evidence would you need for the changes your team ships?

## When the model predicts and when it stands aside

A purpose-trained language model could use the code and test together to estimate what happens when the test runs. Its training examples would pair the code and test as they existed before a run with the observed result. The model would learn to estimate failure probabilities from those examples. A plausible explanation could help a developer investigate, but it would earn its place by being useful in practice.

1. **Check whether to predict.** Use cheap checks first. If the test depends on a live service or test data the model can't see, run it without a prediction. Start with a kind of test with enough past runs to measure accuracy on its own, such as tests of price calculations.
2. **Estimate the outcome.** Give the model the change, the relevant code and test, and any dependency or environment details known at the time. Predict the chance of failure. If it flags a line of code, check whether that lead helps developers find the cause.
3. **Decide how to use the estimate.** In the warning trial, show the warning only if the chance of failure is high enough to justify a developer's time. Run all the required tests. In a separate trial of predicted passes, the estimate would inform which runs a team considers skipping. The cost of letting a faulty change through sets a different threshold.

Set the thresholds before the trial. First calibrate the model's scores on past data. For example, among tests assigned a 10% chance of failure, check whether roughly one in ten fails. Use a separate set of past runs to check the rules you chose.

[SelectiveNet](https://proceedings.mlr.press/v97/geifman19a.html) is a precedent for training a model to answer some inputs and decline others. Its authors measured how error changes as the model answers more often. That same tradeoff matters here. A low error rate on a small fraction of cheap tests may save very little. [Research on calibration](https://proceedings.mlr.press/v70/guo17a.html) explains why a model's raw scores need checking against observed results. [Research on changing input distributions](https://proceedings.neurips.cc/paper/2019/hash/8558cb408c1d76621371888657d2eb1d-Abstract.html) shows why scores calibrated on yesterday's data can become unreliable as inputs change.

## A first experiment

I could use OpenAI's Decisions API to ask a general-purpose model two questions before training one of my own. Do the supplied files include the test data and settings that affect the result? How likely is the test to fail? The API uses GPT-6 Luna and can return probability estimates about supplied evidence. I'd verify the answers separately. For the first, I'd have someone familiar with each test check which code, data and settings it needs. Start with complete examples, then withhold a required input from some and see whether the model spots the gaps. For the second, compare the predicted probabilities with what the tests did. [OpenAI Decisions API documentation](https://developers.openai.com/api/docs/guides/decisions).

I'd start with one slow suite and make predictions about past changes using only what was known before each test ran. Use the oldest changes to train, the next period to calibrate scores and pick thresholds, and the newest period to evaluate. Keep retries and near-duplicate changes in the same period. Exclude later fixes, test logs and issue comments that reveal the answer. For a pre-trained model, prefer private changes the model hasn't had access to or examples created after the model's release. That reduces the chance it has seen the answers.

Use changes where the full set of tests under study ran. An unrun test has an unknown outcome. Keep flaky tests separate. A test that passes on one run and fails on another gives you an uncertain answer for the same change.

Compare early warnings from the purpose-trained model with three alternatives. Try the general-purpose API, a rule that flags tests whose input files changed, and a simpler model that uses past failures and changed paths. Judge them against the same full-suite results and compare their cost with running that suite. For the first live trial, take the simplest approach that meets the limits you set on errors and time to return a warning. Report missed failures per test and per change, and count false alarms. Record the share of all test runs the model makes a prediction for and the share of changes that trigger a warning. Count compute costs and elapsed time, including time spent gathering inputs and investigating warnings.

Using past runs can measure prediction quality. For a live trial, randomly assign changes to ordinary test feedback or test feedback plus early warnings. Show warnings before the first required run. Both groups would run the same required suite.

Measure time from first submission to the first passing run for every change. Keep a copy of each change as first submitted. In both groups, test that copy separately to identify changes that started with a failure. For both groups, record the time developers spend investigating and fixing each change, including time spent on false alarms. Keep that effort separate from elapsed time, which includes waiting. I'd choose the success criteria before the trial. For example, look for a shorter time to the first passing run without increasing average developer effort across all changes.

If a more complex model looks better on past runs, compare its warnings with the simpler approach in a follow-up trial. Use the same measures, criteria and required tests. I'd test another repository separately to see whether the model works there too. I haven't run these experiments.

## Checking behaviour against a specification

A test gives us evidence about a particular case. What I want to know is whether the software behaves as intended. If a specification states that intent precisely, could a model assess the implementation against it directly?

Take one rule for the same shopping cart. A discount must never take the amount owed below zero. Suppose the implementation raises a negative amount back to zero after applying a coupon, then subtracts a loyalty credit. Each discount might have a passing test on its own. A model could propose a cart where the discounts stack and the amount goes negative. Reproduce that case and you have a counterexample to the rule, found outside the original test suite.

The existing suite tells us what happened when those tests ran. To judge whether the cart follows the written rule in all cases, we'd need evidence that goes beyond those tests. If there are few enough possible inputs, you might be able to check every case. A proof can establish that a rule holds for all inputs under stated assumptions. A separate implementation of the rule can help check the cases you evaluate. Known counterexamples can show whether the model recognises violations.

The useful first question here is how often a model finds a new, reproducible counterexample. Whether a prediction can ever provide enough evidence to satisfy a particular requirement is a separate experiment.

## Where else could prediction pay?

In a 2023 study, [GraphCast](https://www.science.org/doi/10.1126/science.adi2336) generated a ten-day forecast in under a minute on specialised Google hardware. It was more accurate than the conventional forecast on about nine out of ten of the 1,380 comparisons. Those comparisons cover different weather measures, times into the forecast and, where relevant, heights in the atmosphere. The result applies to forecasts within that study's ten-day horizon.

An arrival estimate based on similar past trips might be enough to decide when to leave without calculating a full route. An estimate of cooking time might help me plan dinner given the dish, oven and temperature. I still need to make the trip and cook the meal. A forecast of loan default or insurance claim risk involves future events, much like the rain forecast. Evidence about how well a model reproduces a fixed computation tells us little about those events.

A practical place to start is a calculation you run often just to get an answer. Take a sample of past runs. Record what was known before each run and what it cost to get the answer. Estimate what a wrong answer would have cost. That gives you a baseline even if nobody trains a model.

I'd try early warnings on one slow test suite first. How often would a warning have to help you find a bug sooner before it earned a place in your pipeline?
