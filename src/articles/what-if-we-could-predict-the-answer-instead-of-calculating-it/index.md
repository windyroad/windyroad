---
date: '2026-12-12'
title: 'What if we could predict the answer instead of calculating it?'
author: 'Tom Howard'
tags: ['ai', 'software delivery', 'testing']
draft: true
---

You've changed how a shopping cart rounds discounts. You run the tests to see whether anything broke. The full suite takes twenty minutes.

Suppose you start the suite and a language model reads the change at the same time. Five seconds in, the model flags a test for discounts across two line items. You can look at that case while the suite is still running. The timings are hypothetical. The warning gives you an early lead, and the test gives you the result.

<span data-pull>Can a prediction give you a useful lead before the test reports its result?</span> If the warning helps you find the problem sooner, it has done its job. The suite still runs as usual.

## An early warning

You could run the cart tests first. The code you changed gives you a reason to start there, and the runner tells you whether any of those tests fail. That's the benchmark a model's warning has to beat.

I'd start with one slow suite. Compare its usual run with two ways to get earlier feedback. First, run the tests you'd normally choose for a quick check, such as the cart tests, and report those results first. Second, while the usual run goes ahead, use a language model to estimate failures from the change and the relevant tests. Start with the same information available when the change was submitted. Use changed files and their test coverage, where known, to narrow down the tests the model reads. Count the time and computing cost of finding and running the focused tests, and of finding candidates, gathering context and issuing predictions. Use the full suite's results to check both approaches.

Every required test still runs in this first trial. I'd measure when a developer gets the first useful lead on a real failure, how long it takes until all required tests pass on the change, and how much investigation and repair time the developer spends. Count the cost of false alarms and include changes where the model gave no useful warning. If the focused run finds the failure as quickly and cheaply, use it. If the prediction helps, you can keep it as a hint and leave the way the suite runs exactly as it is. A team might stop here because false alarms take time or because changing the test schedule would add complexity.

The cart test has a definite answer if the code, inputs and execution conditions are fixed. In this trial, I'd withhold a warning when the model lacks test data or settings that could change the result. For example, if the rounding test depends on a setting the model can't see, let the test run without a prediction. Where it has enough evidence, it can estimate the chance of failure. Check those estimates against past results. Among tests given a 10% chance of failure, for example, roughly one in ten should fail. [SelectiveNet](https://proceedings.mlr.press/v97/geifman19a.html) explores when to decline a prediction. [Research on calibration](https://proceedings.mlr.press/v70/guo17a.html) and [what happens when the inputs change](https://proceedings.neurips.cc/paper/2019/hash/8558cb408c1d76621371888657d2eb1d-Abstract.html) explains why I'd check these estimates again as the code and tests change.

I haven't run the experiment. I'd try a general-purpose model first. A model trained on code, tests and past outcomes would have to earn its extra cost by improving the result.

<details>
<summary>How I'd run the early-warning trial</summary>

**Historical comparison.** For each change, give the model only information it would have had at submission. Use the recorded test results to train or evaluate it. If you train a model, use older changes. Choose when to warn on later changes and check that rule on the newest changes, whether you trained the model or used one off the shelf. Keep retries and near-duplicates together, set aside tests that sometimes fail without a relevant code change, and use changes with results from the full set under study. For a pretrained model, prefer changes it couldn't have seen. OpenAI's Decisions API uses GPT-6 Luna and can return probability estimates. I'd use it to try two questions, whether the evidence is sufficient and whether the test will fail. Withhold known required inputs to check the first answer and use actual test results to check the second. [Decisions API documentation](https://developers.openai.com/api/docs/guides/decisions).

**Warning measures.** Among failed tests, count the share with no warning. Among changes with a failing test, count the share where no failing test drew a warning. Both measures include failures outside the chosen tests and cases where the model declined to predict. Also report false alarms, the share of tests the model predicts and the share of changes that receive warnings.

**Live comparison.** Freeze inputs at submission and show a warning for a test only while its result is still unknown to the developer. Assign changes at random and keep the assignment through retries. If developers would share warnings, randomise by team and account for that in the analysis. Test copies of original submissions on a separate queue with results hidden from participants. This identifies changes that started with a failure without altering live feedback. Report elapsed and active time across all changes and among initially failing changes. Use the same observation window for every change and report how many changes never pass the full suite within it. If the estimates can't distinguish a worthwhile gain from no gain, call the trial inconclusive. If warnings help, compare a test name alone with a warning that also suggests a cause. Repeat on another repository before drawing broader conclusions.

</details>

## Running the likely failures first

Suppose the warnings have been useful on your suite. You could try a separate experiment. Use the model's estimates to choose which tests to run first. Now the prediction changes when the developer sees an actual result. Every test still runs.

Start with the cart. If the model ranks the two-item discount test first and it fails, you get a confirmed failure sooner. If the model gets the order wrong, a failure elsewhere can take longer to surface. Compare this with running the focused cart tests first and with a simple rule based on changed files or past failures. Look for a worthwhile gain in time to a confirmed failure and set a limit on how much later other checks can finish. If your project needs certain checks promptly, keep them in their usual place. If reordering misses either target, keep the model as a hint.

## When a prediction could replace a test run

Suppose reordering gives you faster results, but you still wait for the whole suite before merging. Could you make that decision sooner by running the rest of the tests later? Keep any test before merge if its result must be able to block the merge. At Facebook, researchers used past results to select potentially affected tests at merge time. The full suite ran later on the main branch. The authors reported that testing infrastructure costs fell by half compared with selection based on build dependencies. In an evaluation that excluded flaky results, the selected tests caught more than 99.9% of changes with a failing test and more than 95% of individual failures. [Predictive Test Selection](https://arxiv.org/abs/1810.05286).

For the tests you can defer, the question is how much time you gain and what you find out late. To see whether deferring checks is worth it, record which tests you would run before merge while still running them all as usual. Measure the time you would save before merge and the frequency and severity of failures you would find late. Only defer checks if both results meet limits you set in advance and the team can act on a failure found after merge.

Deferring tests can shorten the wait before merge while the full suite still runs. Leaving a test out altogether can save test-running time and gives up its result. Suppose the model predicts the cart's rounding test will pass. What would give you enough confidence to use that prediction in place of the test result?

Imagine 10,000 individual test runs, with ten failures. A model that always predicts a pass is 99.9% accurate. It misses every failure. I'd first record which tests the model would skip while still running them all. I'd compare the model's choices with a simple selection rule using the same information and the same limits. Then I'd ask three questions.

- Of the runs we'd skip, what share would have failed?
- Of the changes with a failing test, on what share would the tests we still run miss every failure?
- How much time would we save at that level of risk, after counting predictions and any extra runs needed to check them?

Decide which tests are eligible before looking at the results. Keep running any tests that must produce direct evidence and any whose failures would be too costly to miss. Set a limit for each kind of miss and check the rates across groups of eligible tests with similar consequences. Suppose the results tell you that few skipped cart tests would fail, but leave too much uncertainty about whether a change could get through with no failure detected. Keep running those tests. Proceed only on a small, eligible group where the evidence puts both risks below your limits. Where a team does start skipping runs, test every change in a random sample through the full suite to check both rates. Resume running affected tests after changes that could invalidate the evidence, such as a major dependency upgrade.

## From a test result to the rule itself

A predicted pass speaks for one existing test. Could the model find cases your existing tests miss? Start with something you can verify. Take another rule for the same cart. Discounts should never make the amount owed negative. Ask the model to suggest a cart that breaks it, then run the case.

Suppose the cart sets any negative total to zero after applying a coupon and then subtracts a loyalty credit. Each discount could have a passing test of its own. A model could propose a cart where both discounts apply and the amount goes negative. Run that case and you can verify the violation. The potential shortcut is finding a useful case sooner when you'd otherwise have many possible carts to try.

If you notice the interaction in the code, write the test directly. For rules where a failing combination is harder to spot, I'd compare the model with a property-based testing tool, which generates inputs to check a rule. Give both the same rule and test harness. Count the work to prepare the inputs and verify any proposed violations. Finding one reproducible violation is useful. You can stop at verifying the cases the model finds. If you want a model's judgement to stand in for checking the rule itself, you need evidence that covers what you claim, such as an exhaustive check over a small input space or a proof under stated assumptions.

## When prediction is worth the trade

The same trade applies to other computations. A study of how sunlight travels through the atmosphere measured both the speed of a substitute and its agreement with the original. Peter Ukkonen replaced one part of an existing calculation with a neural network. In the benchmark, this cut total calculation time by 25%. On a year of data kept aside for testing, the heating rate differed from the original calculation by an average of 0.02 kelvin per day in absolute terms. A model that replaced a different part of the calculation ran slower than the original. That error measures how closely the faster replacement matched the original on the test data. A team using the calculation would still have to decide how much error it could accept. [Atmospheric radiation study](https://doi.org/10.1029/2021MS002875).

For a fixed computation, you can measure the cost of a prediction and check it against what the original calculation produces for the same inputs. That's why I'd start with a calculation the team can rerun on the original inputs. For a forecast such as rain in Wamberal on 19 June 2028, we'd have to wait to observe the outcome.

Pick a calculation your team runs often to reach a decision. From a sample of past runs, record what was known beforehand, what it cost to get the result and what a wrong answer would have cost. Start by asking whether a prediction would help while you still run the calculation. If that's useful, you can stop there. If you want to go further, what evidence would let you rely on the prediction alone?
