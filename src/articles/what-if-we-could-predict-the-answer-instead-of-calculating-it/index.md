---
date: '2026-12-12'
title: 'What if we could predict the answer instead of calculating it?'
author: 'Tom Howard'
tags: ['ai', 'software delivery', 'testing']
---

You've changed three lines of code. Your automated test suite takes 20 minutes to run. Somewhere in those thousands of tests is one that will fail because of your change.

What if you could identify that failure in five seconds, without running a single test?

You could fix the problem, check the prediction again, and run the tests when you have reason to believe they'll pass. Your quality gates remain intact. You've avoided an unnecessary feedback cycle.

The five seconds and 20 minutes are hypothetical. But the difference between the cost of predicting an outcome and the cost of determining it through execution is worth exploring.

How far could we take this?

## Predicting the predictable

I wouldn't expect an AI model to tell me whether it will rain in Wamberal on 19 June 2028. There isn't enough information available today to make that prediction reliably.

Whether it will rain this afternoon is a different question. Given sufficient information about current atmospheric conditions, we can make a useful prediction.

Whether a deterministic software test will pass is different again. Given the code, test, inputs and execution environment, the outcome is already determined.

These distinctions matter. There are at least three questions to consider:

- Is the outcome determined or inherently uncertain?
- Do we have enough information to predict it reliably?
- Can we make that prediction for less than the cost of determining the outcome through conventional means?

Determinism alone doesn't make something easy to predict. Some computations may offer no practical shortcut. Others may have patterns that a trained model could exploit.

It's those patterns I'm interested in.

## Predicting test failures

Consider a software development workflow where a predictive model examines each code change before the test suite runs.

The model has access to the implementation, the proposed changes, the tests, relevant dependencies and execution conditions.

It identifies a test that is highly likely to fail and points to the code responsible.

The developer investigates, fixes the problem and asks the model to assess the revised implementation. Once the predicted failure has been resolved, the test suite runs as usual.

Every change still has to pass the same tests before it can be released. The prediction changes when we execute those tests, rather than what we require of the software.

There is already related work in this area.

In 2019, researchers from Facebook published [Predictive Test Selection](https://arxiv.org/abs/1810.05286). Their production system used historical test outcomes to identify which tests were most worth executing for a given change. They reported halving testing infrastructure costs while continuing to detect more than 99.9% of changes that introduced test failures.

Their approach prioritised running tests likely to fail. I'm interested in exploring whether a purpose-built language model could identify those failures with enough precision to make correcting the code before execution worthwhile.

False alarms would have a cost. A model that repeatedly sends developers looking for defects that don't exist could make the feedback cycle worse. Its predictions would need to be accurate enough to justify acting on them.

But suppose we could establish that reliability.

Would you be comfortable using it?

## Predicting test success

Now suppose the model has been operating alongside the test suite for a year. Every prediction has been recorded and compared with the corresponding test result.

For certain classes of changes, it has demonstrated exceptionally high accuracy.

Would you still run every test?

Some teams would. Their systems, customers or regulatory obligations require evidence from execution. Other teams might be comfortable accepting predictions for particular changes while continuing to execute tests for everything else.

The important question is how much additional confidence executing a test provides, relative to its cost.

Imagine a model that can predict test success with 99.9% accuracy across a well-defined subset of changes. That figure sounds impressive until you consider the consequences of the remaining errors.

If failures are rare, overall accuracy can also be misleading. A model that predicts every test will pass might achieve a high accuracy score while being useless at detecting regressions.

We would need to measure how often a predicted pass conceals a failure, how often an entire faulty change escapes detection, and how those rates vary across different types of changes.

We would also need to continue executing a sample of tests to detect changes in the model's reliability as the codebase evolves.

The threshold for accepting a prediction would depend on the system and the consequences of being wrong.

Some teams might never cross that threshold. Others might find that they can substantially reduce test execution without exceeding their acceptable level of risk.

Where would you draw the line for your software?

## Predicting conformance to a specification

Why do we write tests in the first place?

We want evidence that our software behaves as intended.

A test encodes some of that intent in an executable form. It describes a situation, exercises the software and checks the result against an expectation.

Consider a specification for a shopping cart:

- Discounts cannot reduce the total below zero.
- Removing an item removes its contribution to the total.
- Changing an item's quantity recalculates the total.

We could write tests for each of these requirements.

But if a predictive model can examine the implementation and predict the results of those tests, could it examine the implementation and the specification directly?

Instead of asking whether a particular test will pass, we could ask whether the implementation conforms to the specified behaviour.

The model might identify a combination of discounts and quantities that violates the specification, even though none of the existing tests covers that combination.

Or it might find sufficient evidence that a particular change conforms to the specification without requiring an executable test for every relevant case.

This is a more substantial proposition than predicting test results.

Test results provide observable training labels. Conformance to a specification is harder to establish. Passing every existing test does not establish that the implementation is correct under every possible condition.

A model trained solely on passing tests would inherit that limitation.

Training and evaluating a model for specification conformance would require stronger evidence: known counterexamples, independently verified implementations, formal proofs where available, and observations of software behaviour under relevant conditions.

The specification itself would also need to be sufficiently precise. A model cannot establish conformance to requirements that nobody has articulated.

But suppose those problems could be addressed.

If a model could establish sufficient confidence that the implementation conforms to the specification, would we still need to encode every expectation as an executable test?

For some systems, the answer may always be yes.

For others, testing could become one of several ways to gather evidence, alongside predictive analysis, static analysis and formal verification.

The objective remains the same throughout: confidence that the software behaves as intended.

## Building a model for prediction

Large language models are trained to predict tokens. That training produces capabilities that extend well beyond completing sentences, including the ability to analyse code and reason about relationships between concepts.

I want to explore what happens when we train language models specifically to predict computational outcomes.

Rather than asking a general-purpose chatbot whether a test will pass, we could train a model using examples of code, specifications, changes, execution conditions and observed outcomes.

The architecture could have three stages.

### 1. Assess predictability

Before attempting a prediction, determine whether the available information is sufficient and whether the problem falls within a class of problems the model has demonstrated an ability to predict.

Missing dependencies, unfamiliar programming constructs, external service behaviour and nondeterministic execution could all reduce predictability.

The assessment itself would need to be inexpensive. Spending more on deciding whether to predict an outcome than on executing the original computation would defeat the purpose.

### 2. Predict the outcome

For suitable inputs, a specialised model predicts the result.

In the testing example, that could be a probability of failure for each relevant test, along with a suspected cause.

The model could be trained against observed outcomes using an objective that rewards accurate probability estimates, rather than the production of persuasive explanations.

Language-model pretraining might help it understand unfamiliar code and specifications. Whether that advantage justifies its computational cost compared with simpler machine learning models is an open question.

### 3. Accept the prediction or defer

The model's confidence is compared with independently established reliability measurements and the application's risk tolerance.

When the evidence is insufficient, the conventional process runs.

When the evidence is sufficient, the prediction can inform a decision without requiring the original computation.

This approach has a foundation in existing research. [SelectiveNet](https://proceedings.mlr.press/v97/geifman19a.html), published in 2019 by Yonatan Geifman and Ran El-Yaniv, explored neural networks trained to make predictions and reject unsuitable inputs.

A model doesn't need to achieve exceptional accuracy across every possible input to be useful. It could achieve exceptional accuracy across a useful subset and decline to predict the rest.

The relationship between accuracy and the proportion of inputs accepted would be central to evaluating such a system.

## What could we build on today?

OpenAI's [Decisions API](https://developers.openai.com/api/docs/guides/decisions) offers an interesting starting point for exploring the interface to a predictive model.

It accepts text, images and structured data, and returns probability estimates, classifications or scores using GPT-6 Luna.

For example, we could supply a code change and a relevant test, then ask:

- Is sufficient information available to predict this test's outcome?
- How likely is this test to fail?

The API provides a mechanism for expressing those questions and receiving structured answers.

It does not establish that those answers are sufficiently accurate for software assurance. Nor does it establish that a separate predictability assessment would reliably identify cases where the model should abstain.

Those are questions for experimentation.

A useful experiment would replay historical code changes against their corresponding test results. The model would receive only the information available before execution.

Its predictions could be compared with conventional test selection, simpler machine learning approaches and existing test execution costs.

The evaluation would measure missed failures, false alarms, prediction cost, time saved and performance on unfamiliar codebases.

For specification conformance, a separate evaluation would be needed against independently established behavioural evidence.

I haven't run these experiments. The proposed architecture and its potential benefits remain hypotheses.

## Beyond software

The opportunity extends beyond software testing.

Weather forecasting provides an existing example of learned prediction replacing substantial amounts of conventional computation.

In 2023, researchers published [GraphCast](https://doi.org/10.1126/science.adi2336) in Science. Their model produced ten-day global weather forecasts in under a minute and performed better than the conventional forecasting system used for comparison on around 90% of the evaluated measures.

GraphCast is a graph neural network, rather than a language model. Its relevance is that a model trained on historical atmospheric data can learn to approximate complex physical dynamics without executing the same numerical calculations as a traditional forecasting system.

The approach still has a forecast horizon. It doesn't tell me whether to pack an umbrella for Wamberal on 19 June 2028.

Other everyday examples illustrate different boundaries.

A model might predict how long a journey will take without performing a complete route calculation, provided it has enough information about the journey and relevant conditions. If all I need is an arrival estimate, that may be sufficient.

A model trained on cooking outcomes might predict how long a particular dish will take to cook, given the ingredients, quantities, equipment and temperature.

Neither prediction eliminates the underlying activity. I still need to make the journey or cook the meal. What it could eliminate is some of the work required to estimate the outcome.

Business applications offer further possibilities. Credit risk, insurance claims, customer demand and delivery times are already the subjects of predictive modelling.

Purpose-built language models might offer advantages where the relevant evidence spans structured records, written documents and relationships that are difficult to express through conventional features.

But predicting an uncertain future event, such as a customer defaulting on a loan, is different from predicting the result of a deterministic computation. More capable models cannot eliminate uncertainty arising from information that doesn't yet exist.

Each application needs its own evidence, evaluation criteria and acceptable error rates.

## The cost of knowing

For decades, we've invested in making computation faster. Faster processors, better algorithms, parallel execution and more efficient infrastructure.

Learned prediction offers another possibility.

For some problems, we might be able to establish an answer with sufficient reliability without performing the original computation.

The economics would need to account for training, inference, ongoing validation and the consequences of incorrect predictions. Where a conventional calculation is already cheap, deterministic execution may remain the better choice.

Where computation is expensive, repeated frequently and sufficiently predictable, the opportunity could be substantial.

I don't know how far this approach could take us. In software engineering, predicting failures before execution may be the practical limit. Or we may eventually find that predicting conformance to specifications can provide enough evidence to change the role of automated tests altogether.

The experiments would tell us.

In the meantime, consider the expensive computations your systems perform repeatedly.

Which of them exist primarily to establish an answer?

And how accurately would you need to predict that answer before you were comfortable not performing the computation at all?
