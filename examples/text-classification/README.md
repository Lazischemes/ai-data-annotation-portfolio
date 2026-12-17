# Text Classification Practice Sample

## About This Dataset

This dataset is **synthetic** and was created for **practice purposes only**. It is not derived from any real customer data, paid client work, or production system. All examples are original, everyday English utterances written for the purpose of demonstrating basic text classification annotation skills.

## Label Definitions

| Label | Definition |
|-------|------------|
| **request** | The speaker is asking for a specific action, service, or assistance to be provided. This includes polite requests, commands, or direct asks for something to be done. |
| **complaint** | The speaker is expressing dissatisfaction, frustration, or disappointment about a product, service, or experience. The tone is negative and signals a problem. |
| **praise** | The speaker is giving positive feedback, expressing approval, or complimenting a product, service, or experience. The tone is positive and appreciative. |
| **inquiry** | The speaker is asking a question to gather information, clarification, or details about a topic. Unlike a request, an inquiry seeks knowledge rather than action. |

## Quality-Check Checklist

Use this checklist to review and validate your annotations:

- [ ] **Label matches intent**: Does the assigned label correctly reflect the purpose or goal of the utterance?
- [ ] **Reason supports label**: Does the reason field provide a clear, brief explanation that justifies the chosen label?
- [ ] **No personal data**: Does the text and reason contain only generic, safe content with no names, emails, phone numbers, addresses, or other personal information?
- [ ] **Consistent labels**: Are similar types of utterances labelled the same way across the dataset? Check for contradictions or ambiguous cases.

## How to Use

1. Review each row in `sample_annotations.csv`.
2. Apply the quality-check checklist above to each annotation.
3. Correct any mismatches between the text, label, and reason.
4. Use the validated dataset as a reference or starting point for your own annotation practice.
