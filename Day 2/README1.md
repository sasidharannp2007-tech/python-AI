# Day 2 --- Prompt Engineering & Ticket Classification

> **Hands-on assignment:** Compare zero-shot and few-shot prompting,
> enforce structured JSON output, and evaluate classification
> performance on a fixed set of customer-support tickets.

## Table of Contents

-   [1. Objective](#1-objective)
-   [2. Test Dataset](#2-test-dataset)
-   [3. Step 1 --- Create and Label Five Test
    Tickets](#3-step-1--create-and-label-five-test-tickets)
-   [4. Step 2 --- Compare Zero-Shot and Few-Shot
    Prompts](#4-step-2--compare-zero-shot-and-few-shot-prompts)
-   [5. Step 3 --- Request and Validate JSON
    Output](#5-step-3--request-and-validate-json-output)
-   [6. Step 4 --- Calculate Scores and Report a
    Limitation](#6-step-4--calculate-scores-and-report-a-limitation)
-   [7. Results Summary Template](#7-results-summary-template)
-   [8. Final Submission Checklist](#8-final-submission-checklist)
-   [9. Key Learning](#9-key-learning)

------------------------------------------------------------------------

## 1. Objective

By completing this assignment, you will learn how to:

1.  Create a small, labelled evaluation dataset.
2.  Compare **zero-shot** and **few-shot** prompts using the same
    tickets.
3.  Keep the model and generation settings fixed for a fair comparison.
4.  Ask an AI model to return machine-readable JSON.
5.  validate the output and calculate classification and JSON scores.
6.  Document one limitation of the approach.

## 2. Test Dataset

Use the following five fictional customer-support tickets throughout all
tests. Do not change the ticket text or expected labels between runs.

  -----------------------------------------------------------------------
  Ticket ID               Customer ticket         Expected label
  ----------------------- ----------------------- -----------------------
  TKT001                  I cannot log in to my   Login Issue
                          account even after      
                          entering the correct    
                          password.               

  TKT002                  My payment was          Payment Issue
                          deducted, but the order 
                          was not confirmed.      

  TKT003                  The application crashes Technical Bug
                          whenever I click the    
                          submit button.          

  TKT004                  I want to change my     Account Update
                          registered email        
                          address.                

  TKT005                  I received a damaged    Product Complaint
                          product. I need a       
                          replacement.            
  -----------------------------------------------------------------------

### Allowed labels

Use only these five labels, with the spelling and capitalization shown:

-   `Login Issue`
-   `Payment Issue`
-   `Technical Bug`
-   `Account Update`
-   `Product Complaint`

These labels are the **ground truth** used to evaluate the model's
predictions.

## 3. Step 1 --- Create and Label Five Test Tickets

1.  Create five fictional customer-support tickets.
2.  Give each ticket a unique ID.
3.  Assign one expected category to each ticket before running the
    model.
4.  Save the ticket ID, original ticket text, and expected label in a
    table or spreadsheet.
5.  Keep this dataset unchanged for the remaining steps.

**Why label before testing?**\
Pre-labelling prevents you from changing the expected answer to match
the model's prediction. This makes the evaluation fairer.

**Deliverable:** A five-ticket dataset with ticket IDs and expected
labels.

## 4. Step 2 --- Compare Zero-Shot and Few-Shot Prompts

Run both prompts against the same five tickets.

### A. Zero-shot prompt

Zero-shot prompting gives the model instructions but no labelled
examples.

Copy and run this prompt:

``` text
You are a customer support ticket classification assistant.

Classify each ticket into exactly one of these categories:
- Login Issue
- Payment Issue
- Technical Bug
- Account Update
- Product Complaint

Tickets:
TKT001: I cannot log in to my account even after entering the correct password.
TKT002: My payment was deducted, but the order was not confirmed.
TKT003: The application crashes whenever I click the submit button.
TKT004: I want to change my registered email address.
TKT005: I received a damaged product. I need a replacement.

Return one predicted label for each ticket ID.
Do not create new categories.
```

Record the model's five predictions.

### B. Few-shot prompt

Few-shot prompting provides labelled examples to guide the model before
it classifies the test tickets.

Copy and run this prompt:

``` text
You are a customer support ticket classification assistant.
Study the examples and use the same classification rules.

Examples:
Ticket: I forgot my password and cannot access my account.
Label: Login Issue

Ticket: Money was deducted twice from my bank account.
Label: Payment Issue

Ticket: The application freezes when I open it.
Label: Technical Bug

Ticket: I need to update my phone number.
Label: Account Update

Ticket: The product arrived broken.
Label: Product Complaint

Now classify these tickets:

TKT001: I cannot log in to my account even after entering the correct password.
TKT002: My payment was deducted, but the order was not confirmed.
TKT003: The application crashes whenever I click the submit button.
TKT004: I want to change my registered email address.
TKT005: I received a damaged product. I need a replacement.

Use only the five categories shown in the examples.
Return one predicted label for each ticket ID.
```

Record the model's five predictions.

### C. Keep the test fair

Use the **same model and the same generation settings** for both
prompts. For example, keep the following unchanged:

-   Model name and version
-   Temperature
-   Maximum output tokens
-   Other available generation settings

Only the prompt should change. Record the model name and settings in
your results.

### D. Calculate each routing score

Compare each predicted label with the expected label in the dataset.

-   Correct prediction = 1 point
-   Incorrect prediction = 0 points
-   Total possible points = 5

**Formula:**

`Routing score = Number of correct predictions / 5`

You may also express it as a percentage:

`Routing accuracy (%) = (Correct predictions / 5) × 100`

Example: 4 correct predictions out of 5 gives a score of **4/5 (80%)**.

Use your actual model outputs. Do not assume that zero-shot or few-shot
must score 5/5.

## 5. Step 3 --- Request and Validate JSON Output

Now test structured output. Use one prompt that asks the model to
classify all five tickets and return only JSON.

Copy and run:

``` text
You are a customer support ticket classification assistant.

Classify each ticket into exactly one of these labels:
- Login Issue
- Payment Issue
- Technical Bug
- Account Update
- Product Complaint

Return ONLY valid JSON. Do not include Markdown fences,
comments, explanations, or text before or after the JSON.

Follow this structure:
{
  "tickets": [
    {
      "ticket_id": "TKT001",
      "label": "Login Issue"
    }
  ]
}

Classify these tickets:
TKT001: I cannot log in to my account even after entering the correct password.
TKT002: My payment was deducted, but the order was not confirmed.
TKT003: The application crashes whenever I click the submit button.
TKT004: I want to change my registered email address.
TKT005: I received a damaged product. I need a replacement.

Include all five ticket IDs exactly once.
Use only the allowed labels.
```

### A. Example of the expected JSON structure

The following is an example of the required structure and expected
classifications:

``` json
{
  "tickets": [
    {
      "ticket_id": "TKT001",
      "label": "Login Issue"
    },
    {
      "ticket_id": "TKT002",
      "label": "Payment Issue"
    },
    {
      "ticket_id": "TKT003",
      "label": "Technical Bug"
    },
    {
      "ticket_id": "TKT004",
      "label": "Account Update"
    },
    {
      "ticket_id": "TKT005",
      "label": "Product Complaint"
    }
  ]
}
```

### B. Validate the model's response

Check the **actual response**, not just the example above.

A response is valid for this assignment when:

1.  It can be parsed as JSON.
2.  It contains a `tickets` array.
3.  It contains exactly five ticket objects.
4.  Every ticket has a `ticket_id` and a `label`.
5.  The five required ticket IDs each appear exactly once.
6.  Every label is one of the five allowed labels.

A response can be syntactically valid JSON but still fail the
assignment's structure or content checks. Record these separately if
useful.

### C. Count valid JSON responses

The assignment uses five tickets. Count how many ticket entries pass
your validation checks.

-   Valid ticket response = 1 point
-   Invalid ticket response = 0 points
-   Total possible points = 5

`JSON score = Number of valid ticket responses / 5`

Example: If four ticket entries pass validation and one fails, the JSON
score is **4/5 (80%)**.

If your model returns one combined JSON object, validate the whole
object and then check each of its five ticket entries. Do not count the
sample JSON in this README as a model response.

## 6. Step 4 --- Calculate Scores and Report a Limitation

Prepare your final report with:

1.  The zero-shot prompt.
2.  The few-shot prompt.
3.  The zero-shot routing score out of five.
4.  The few-shot routing score out of five.
5.  The JSON validation score out of five.
6.  One limitation observed or identified during testing.

### Example limitation

> The model may misclassify ambiguous tickets when a customer describes
> multiple problems in one message. The model may need clearer
> instructions or a human review for such cases.

You may use this limitation or write one based on what you observed
during your tests.

## 7. Results Summary Template

Fill in this table **after running the prompts**.

  Evaluation item           Your result
  ------------------------- ---------------------------------------
  Model name/version        Enter the model used
  Generation settings       Record temperature and other settings
  Zero-shot routing score   \_\_\_ / 5
  Few-shot routing score    \_\_\_ / 5
  JSON validation score     \_\_\_ / 5
  Limitation                Write one limitation

### Prediction comparison

  -----------------------------------------------------------------------
  Ticket ID         Expected label    Zero-shot         Few-shot
                                      prediction        prediction
  ----------------- ----------------- ----------------- -----------------
  TKT001            Login Issue                         

  TKT002            Payment Issue                       

  TKT003            Technical Bug                       

  TKT004            Account Update                      

  TKT005            Product Complaint                   
  -----------------------------------------------------------------------

### Interpretation

-   If few-shot scores higher, the examples may have helped the model
    follow the classification pattern.
-   If both scores are equal, the examples did not improve the measured
    score on this small test set.
-   If zero-shot scores higher, the few-shot examples may not have
    provided useful guidance for these tickets.
-   A perfect JSON score means all five ticket entries passed the
    validation rules; it does not automatically mean all five labels
    were correct.

## 8. Final Submission Checklist

Before submitting, confirm that you have completed all four tasks:

-   [ ] Created and labelled five fictional test tickets before model
    testing.
-   [ ] Run the zero-shot prompt on all five tickets.
-   [ ] Run the few-shot prompt on the same five tickets.
-   [ ] Kept the model and generation settings fixed during the
    comparison.
-   [ ] Calculated both routing scores out of five.
-   [ ] Run the JSON prompt on all five tickets.
-   [ ] Validated the actual JSON output and counted valid responses.
-   [ ] Reported the JSON score out of five.
-   [ ] Submitted both prompts, all three scores, and one limitation.

## 9. Key Learning

This assignment demonstrates a basic prompt-engineering evaluation
workflow:

**Create labelled data → Test zero-shot → Test few-shot → Request JSON →
Validate outputs → Calculate scores → Report limitations.**

The most important lesson is to evaluate prompts using the same test
data and fixed model settings, and to report measured results rather
than assumed results.
