## 2. LegalFaith: A Faithfulness Benchmark for Legal QA

**Dataset:** [LegalFaith — Zenodo](https://doi.org/10.5281/zenodo.19202908)

### 2.1 Purpose

LegalFaith is a benchmark designed to investigate faithfulness in citation-grounded legal question answering.

Its main focus is checking whether AI-generated legal answers are genuinely supported by the legal evidence they cite.

### 2.2 Dataset Composition

According to its dataset catalogue description, LegalFaith contains:

- 10,002 original legal question-answer pairs.
- 8,337 question-answer pairs linked to source judgments.
- 1,003 unique judgment documents.
- 23,577 text chunks for retrieval.
- A human-annotated subset listed as `faithfulness_annotation_labeled_batch30.csv`.

### 2.3 Dataset Construction

LegalFaith combines two public resources:

1. IndicLegalQA, containing Indian Supreme Court judgment question-answer pairs.
2. A separate Indian Supreme Court judgments collection containing approximately 47,000 cases.

The two sources are connected through case-name normalisation, date matching, fuzzy matching and resolution of judgment PDF links.

This process links legal question-answer pairs to their original judgment documents.

### 2.4 Research Focus

LegalFaith supports research into:

- Citation-grounded legal question answering.
- Faithfulness of generated legal answers.
- Retrieval and generation pipelines.
- The relationship between citations and actual evidence support.

An important finding reported in its description is that an answer can have apparently correct citations but still be unfaithful to the cited legal source.

### 2.5 Limitations Relative to Ratiqora

The available dataset description does not establish that LegalFaith evaluates:

- A student's ability to identify legal issues.
- Correctness of a student's application of legal rules.
- Argument and counterargument construction.
- Specific reasoning errors in student answers.
- Rubric-based assessment of student legal reasoning.
- Improvement in student performance after receiving feedback.
- Transfer of learning to unfamiliar Constitutional Law cases.

These areas require further investigation before being treated as confirmed research gaps.

### 2.6 Effects for Ratiqora

LegalFaith already investigates citation-grounded legal QA and faithfulness evaluation.

Therefore, Ratiqora cannot claim that checking whether legal AI answers are supported by cited judgment evidence is independently a  contribution.

A narrower direction worth investigating is the evaluation of source-grounded feedback on students' legal reasoning, including reasoning-error diagnosis and improvement on unfamiliar cases.

### 2.7 Preliminary Conclusion

LegalFaith is highly relevant to Ratiqora because it addresses the reliability of legal AI answers and their supporting evidence.

It provides an existing foundation for legal faithfulness and citation-grounding research.

Ratiqora must therefore investigate whether its proposed student-focused reasoning assessment and learning-improvement evaluation offer a distinct research contribution.

**Investigation limitation:** This analysis is based on the available dataset lists description. The actual dataset files, comments labels, comments methodology and experimental results must be inspected before making detailed claims about its evaluation process.
