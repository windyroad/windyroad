---
date: '2026-12-12'
title: 'What if we could predict the answer instead of calculating it?'
author: 'Tom Howard'
tags: ['ai', 'software delivery', 'testing']
draft: true
---

You've moved a line of code in a shopping cart. Now the cart rounds a percentage discount once on the total, instead of rounding each line item. One test will fail. The suite takes twenty minutes.

Suppose a model could flag the right test in five seconds and point you to the rounding change. You could start investigating while you'd otherwise be waiting. You'd still run every required test on the fix.

Those times are hypothetical. There's a simpler way to get early feedback. Run the discount test first. If it finishes in seconds, you have an answer you can act on. An early warning buys time to investigate. A predicted pass raises a separate question. When would you trust it enough to skip the test?

## Early warnings and early test results

At Facebook, researchers used past results to choose which potentially affected tests to run at merge time. The full suite ran later on the main branch. The selected tests still flagged more than 99.9% of changes with a failing test and surfaced more than 95% of individual failures in an evaluation that excluded flaky results. Testing infrastructure costs fell by half compared with selection based on build dependencies. Their system chose which tests to run at a particular stage. For the early-warning trial, I'd use this idea to change the order in which the required tests run. [Predictive Test Selection](https://arxiv.org/abs/1810.05286).

I'd start with one slow suite and compare three workflows. Run it in its usual order, run likely failures first, or show model warnings before the usual run starts. Give all three the same test capacity and computing budget. Every required test still runs. The warning group gets any prediction ready during the usual wait before the first test starts. The suite starts as usual even if the model has no time to warn.

<span data-pull>A warning has to earn its place against running the relevant test first.</span> I'd measure how long it takes until all required tests pass on the change and how much time developers actively spend investigating and fixing each change. A faster result can be worth some extra investigation. Before the trial, set the smallest worthwhile gain in elapsed time and the most extra investigation time you would accept. Count time spent on false alarms as well as time saved on useful warnings. If running selected tests first gets people to a fix just as quickly for less work, I'd start there.

The cart test has a definite answer if the code, inputs and execution conditions are fixed. In this trial, I'd withhold a warning when the model lacks test data or settings that could change the result. For example, if it can't see how the cart rounds fractional cents, let the test run without a prediction. Where it has enough evidence, it can estimate the chance of failure. Check those estimates against past results. Among tests given a 10% chance of failure, for example, roughly one in ten should fail. [SelectiveNet](https://proceedings.mlr.press/v97/geifman19a.html) explores when to decline a prediction. [Research on calibration](https://proceedings.mlr.press/v70/guo17a.html) and [what happens when the inputs change](https://proceedings.neurips.cc/paper/2019/hash/8558cb408c1d76621371888657d2eb1d-Abstract.html) explains why I'd check these estimates again as the code and tests change.

I haven't run the experiment. I'd start with a simple rule based on changed files and past failures. A general-purpose model and then a purpose-trained model would have to improve on that. Even a model that predicts failures well on past changes still has to show that its warnings help someone fix the cart sooner.

<details>
<summary>How I'd run the early-warning trial</summary>

**Historical comparison.** Use only information available at submission, before any test runs. Train on older changes, choose when the model should warn on later changes and check those rules on the newest changes. Keep retries and near-duplicates together, set aside tests that sometimes fail without a relevant code change, and use changes with results from the full set under study. For a pretrained model, prefer changes it couldn't have seen. OpenAI's Decisions API uses GPT-6 Luna and can return probability estimates. I'd use it to try two questions, whether the evidence is sufficient and whether the test will fail. Withhold known required inputs to check the first answer and use actual test results to check the second. [Decisions API documentation](https://developers.openai.com/api/docs/guides/decisions).

**Warning measures.** Among failed tests, count the share with no warning. Among changes with a failing test, count the share where no failing test drew a warning. Both measures include cases where the model declined to predict. Also report false alarms, the share of tests the model predicts and the share of changes that receive warnings.

**Live comparison.** Assign changes at random and keep the assignment through retries. If developers would share warnings, randomise by team and account for that in the analysis. Test copies of original submissions on a separate queue with results hidden from participants. This identifies changes that started with a failure without altering live feedback. Report elapsed and active time across all changes and among initially failing changes. Use the same observation window for every change and report how many changes never pass the full suite within it. If the estimates can't distinguish a worthwhile gain from no gain, call the trial inconclusive. If warnings help, compare a test name alone with a warning that also suggests a cause. Repeat on another repository before drawing broader conclusions.

</details>

## When a prediction could replace a test run

Early warnings change when you learn about a possible failure. To replace a test run, a predicted pass would have to carry enough weight on its own. Suppose the model predicts that the cart's rounding test will pass. What would you need to know before skipping that run?

Imagine 10,000 individual test runs, with ten failures. A model that always predicts a pass is 99.9% accurate. It misses every failure. I'd first record which tests the model would skip while still running them all. Then I'd ask three questions.

- Of the runs we'd skip, what share would have failed?
- Of the changes with a failing test, on what share would the tests we still run miss every failure?
- How much test-running time would we save at that level of risk?

Set a limit for each kind of miss in advance. If there are too few failures to tell whether the risk is below both limits, keep running the tests. Where a team does start skipping runs, test every change in a random sample through the full suite to check both rates. Resume running affected tests after changes that could invalidate the evidence, such as a major dependency upgrade.

A study of how sunlight travels through the atmosphere shows what that trade can look like. Peter Ukkonen replaced one part of an existing calculation with a neural network. In the benchmark, this cut total calculation time by 25%. On a year of data kept aside for testing, the heating rate differed from the original calculation by an average of 0.02 kelvin per day in absolute terms. A model that replaced a different part of the calculation ran slower than the original. Where you substitute a prediction matters. [Atmospheric radiation study](https://doi.org/10.1029/2021MS002875).

## Checking the cart against the rule

So far the model has been predicting the results of tests we already have. It could also help us decide what new cases to test. Take another rule for the same cart. Discounts should never make the amount owed negative. Could the model find a case where the cart breaks that rule?

Suppose the cart floors the amount at zero after applying a coupon and then subtracts a loyalty credit. Each discount could have a passing test of its own. A model could propose a cart where both discounts apply and the amount goes negative. Run that case and you can verify the violation.

I'd give a model and a property-based testing tool the same time to find new counterexamples. The tool generates inputs to check the rule. Finding a reproducible violation would be useful even if the model couldn't say whether the rule holds for every input. For that broader claim I'd want independent evidence, such as an exhaustive check over a small input space or a proof under stated assumptions.

## When prediction is worth the trade

For a fixed computation, you can measure what a prediction costs and how much it differs from a reference answer. A forecast can help you decide before the answer exists. I can use today's forecast to decide whether to take an umbrella in Wamberal. For 19 June 2028, I'd need observations closer to the date. Whether I'm planning a trip, timing dinner or waiting for a test, the estimate is useful only if it reaches me in time to change what I do.

Pick a calculation your team runs often to reach a decision. From a sample of past runs, record what was known beforehand, what it cost to get the result and what a wrong answer would have cost. Try the cheapest way to get the result sooner. Replacing a run earns a separate decision. What evidence would let you rely on the prediction alone?
