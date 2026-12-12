---
date: '2026-12-12'
title: 'What if we could predict the answer instead of calculating it?'
author: 'Tom Howard'
tags: ['ai', 'software delivery', 'testing']
draft: true
---

You've changed how a shopping cart rounds discounts. The test suite takes twenty minutes. Will any test fail? If one does, which one? You can see the diff and read the tests. Working out which test will fail is part of the job.

Suppose a language model could read that same material and flag a likely failure in five seconds. It might point you to a test for discounts across two line items. You could inspect that case and look for the bug while the suite runs. The times are hypothetical. The proposal is to estimate an answer that's expensive to get through execution.

<span data-pull>The test you most want to run is the one you're trying to identify.</span> A warning might give you a useful answer sooner. A predicted pass raises a separate question. When would you trust it enough to skip a run?

## Finding the failure sooner

If you already had a good reason to suspect a particular test, you could run it first. A test ordering rule can use changed files and past failures to make that choice. At Facebook, researchers used past results to select which potentially affected tests to run at merge time. The full suite ran later on the main branch. The selected tests still flagged more than 99.9% of changes with a failing test and surfaced more than 95% of individual failures in an evaluation that excluded flaky results. Testing infrastructure costs fell by half compared with selection based on build dependencies. That study measured how many failures the selected tests caught once they ran. [Predictive Test Selection](https://arxiv.org/abs/1810.05286).

I'd start with one slow suite. Compare its usual run with two ways to get earlier feedback. One ranks the tests and runs the highest-ranked ones first. The other has a language model estimate which tests will fail while the usual run goes ahead. Start with the same submission-time evidence, including the diff, tests and available history. Count the time and computing cost of choosing tests and running them, or collecting inputs, scoring candidate tests and issuing warnings. Use the execution results to check both approaches after the fact.

Every required test still runs in this first trial. I'd measure when a developer gets the first useful lead on a real failure, how long it takes until all required tests pass on the change, and how much investigation and repair time the developer spends. Count the cost of false alarms and include changes where the model gave no useful warning. If the ranking rule finds the failure as quickly and cheaply, use it. If prediction wins, we have evidence that it can give us an earlier answer on this suite.

The cart test has a definite answer if the code, inputs and execution conditions are fixed. In this trial, I'd withhold a warning when the model lacks test data or settings that could change the result. For example, if it can't see how the cart rounds fractional cents, let the test run without a prediction. Where it has enough evidence, it can estimate the chance of failure. Check those estimates against past results. Among tests given a 10% chance of failure, for example, roughly one in ten should fail. [SelectiveNet](https://proceedings.mlr.press/v97/geifman19a.html) explores when to decline a prediction. [Research on calibration](https://proceedings.mlr.press/v70/guo17a.html) and [what happens when the inputs change](https://proceedings.neurips.cc/paper/2019/hash/8558cb408c1d76621371888657d2eb1d-Abstract.html) explains why I'd check these estimates again as the code and tests change.

I haven't run the experiment. I'd try a general-purpose model first. A model trained on code, tests and past outcomes would have to earn its extra cost by improving the result.

<details>
<summary>How I'd run the early-warning trial</summary>

**Historical comparison.** Use only information available at submission, before any test runs. Train on older changes, choose when the model should warn on later changes and check those rules on the newest changes. Keep retries and near-duplicates together, set aside tests that sometimes fail without a relevant code change, and use changes with results from the full set under study. For a pretrained model, prefer changes it couldn't have seen. OpenAI's Decisions API uses GPT-6 Luna and can return probability estimates. I'd use it to try two questions, whether the evidence is sufficient and whether the test will fail. Withhold known required inputs to check the first answer and use actual test results to check the second. [Decisions API documentation](https://developers.openai.com/api/docs/guides/decisions).

**Warning measures.** Among failed tests, count the share with no warning. Among changes with a failing test, count the share where no failing test drew a warning. Both measures include cases where the model declined to predict. Also report false alarms, the share of tests the model predicts and the share of changes that receive warnings.

**Live comparison.** Freeze inputs at submission and show a warning for a test only while its result is still unknown to the developer. Assign changes at random and keep the assignment through retries. If developers would share warnings, randomise by team and account for that in the analysis. Test copies of original submissions on a separate queue with results hidden from participants. This identifies changes that started with a failure without altering live feedback. Report elapsed and active time across all changes and among initially failing changes. Use the same observation window for every change and report how many changes never pass the full suite within it. If the estimates can't distinguish a worthwhile gain from no gain, call the trial inconclusive. If warnings help, compare a test name alone with a warning that also suggests a cause. Repeat on another repository before drawing broader conclusions.

</details>

## When a prediction could replace a test run

Early warnings change when you learn about a possible failure. To replace a test run, a predicted pass would have to carry enough weight on its own. Suppose the model predicts that the cart's rounding test will pass. What would you need to know before skipping that run?

Imagine 10,000 individual test runs, with ten failures. A model that always predicts a pass is 99.9% accurate. It misses every failure. I'd first record which tests the model would skip while still running them all. Then I'd ask three questions.

- Of the runs we'd skip, what share would have failed?
- Of the changes with a failing test, on what share would the tests we still run miss every failure?
- How much time would we save at that level of risk, after counting predictions and any extra runs needed to check them?

Decide which tests are eligible before looking at the results. Keep running any tests that must produce direct evidence and any whose failures would be too costly to miss. Set a limit for each kind of miss and check the rates across groups of eligible tests with similar consequences. If there are too few failures to tell whether a group meets both limits, keep running those tests. Where a team does start skipping runs, test every change in a random sample through the full suite to check both rates. Resume running affected tests after changes that could invalidate the evidence, such as a major dependency upgrade.

A study of how sunlight travels through the atmosphere shows what that trade can look like. Peter Ukkonen replaced one part of an existing calculation with a neural network. In the benchmark, this cut total calculation time by 25%. On a year of data kept aside for testing, the heating rate differed from the original calculation by an average of 0.02 kelvin per day in absolute terms. A model that replaced a different part of the calculation ran slower than the original. The average error describes how closely that substitute matched the original on the measured data. A team using the calculation would still have to decide how much error it could accept. [Atmospheric radiation study](https://doi.org/10.1029/2021MS002875).

## Checking the cart against the rule

So far the model has been predicting the results of tests we already have. It could also help us decide what new cases to test. Take another rule for the same cart. Discounts should never make the amount owed negative. Could the model find a case where the cart breaks that rule?

Suppose the cart floors the amount at zero after applying a coupon and then subtracts a loyalty credit. Each discount could have a passing test of its own. A model could propose a cart where both discounts apply and the amount goes negative. Run that case and you can verify the violation. The potential shortcut is finding a useful case sooner when you'd otherwise have many possible carts to try.

I'd give a model and a property-based testing tool the same time to find new counterexamples. The tool generates inputs to check the rule. Finding a reproducible violation would be useful even if the model couldn't say whether the rule holds for every input. For that broader claim I'd want independent evidence, such as an exhaustive check over a small input space or a proof under stated assumptions.

## When prediction is worth the trade

For a fixed computation, you can measure the cost of a prediction and check it against what the original calculation produces for the same inputs. That's why I'd start with a calculation the team can rerun on the original inputs. For a forecast such as rain in Wamberal on 19 June 2028, we'd have to wait to observe the outcome.

Pick a calculation your team runs often to reach a decision. From a sample of past runs, record what was known beforehand, what it cost to get the result and what a wrong answer would have cost. Try the cheapest way to get the result sooner. Replacing a run earns a separate decision. What evidence would let you rely on the prediction alone?
