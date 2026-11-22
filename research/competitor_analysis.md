# Ratiqora — Competitor Analysis

**Project:** Ratiqora — AI Legal Trainer for Law Students
**Initial subject:** Indian Constitutional Law
**Primary focus:** Case analysis and legal reasoning
**Research status:** Initial public-source review
**Last reviewed:** 8 November 2026

## 1. Purpose

The purpose of this analysis is to identify existing AI-powered legal education products, understand their advertised features, identify overlapping capabilities, and investigate potential research opportunities for Ratiqora.

This analysis does not assume that a feature is unique merely because it has not been found in a competitor's public description.

## 2. Competitors

### 2.1 Tark

Website: [https://www.thinkwithtark.com/](https://www.thinkwithtark.com/)

Category: AI-powered legal reasoning education.

Publicly advertised capabilities:

- Socratic tutoring.
- Adaptive questioning.
- Reasoning-arc visualisation(showing a student's thinking process step by step in a visual format.).
- Reasoning-gap diagnosis.
- Faculty-authored rubrics.
- More than 70 reasoning checkpoints.
- Cohort-level(group of students level) analytics.
- Institutional outcome measurement pilots.

Overlap with Ratiqora:

- Legal reasoning practice.
- Identification of reasoning errors.
- Rubric-based feedback.
- Measurement of learning outcomes.

Initial assessment:

Tark is a very high-overlap competitor. Reasoning diagnosis and rubric-based assessment cannot independently be claimed as Ratiqora's unique contribution.

### 2.2 Vakalat.School

Website: [https://www.vakalat.school/](https://www.vakalat.school/)

Category: AI-powered legal education and assessment.

Publicly advertised capabilities:

- AI professor and tutoring.
- AI-authored courses.
- Written examinations and grading.
- AI moot-court simulations.
- Cross-examination.
- Advocacy scorecards.
- Constitutional Law learning.
- Legal provision and authority checks.

Overlap with Ratiqora:

- Constitutional Law education.
- Case-based practice.
- Legal reasoning assessment.
- Feedback on arguments and legal authorities.

Initial assessment:

Vakalat.School is a very high-overlap competitor. AI-based case simulations, assessment and legal-source checks are already advertised capabilities.

### 2.3 Shisho

Website: [https://www.shisho.cloud/](https://www.shisho.cloud/)

Category: AI legal mentor and legal research/drafting platform.

Publicly advertised capabilities:

- Legal drafting assistance.
- Clause-level feedback.
- Legal-authority-linked comments.
- Supreme Court and High Court legal library.
- Courses for law students and aspiring lawyers.

Overlap with Ratiqora:

- Legal learning.
- Source-linked feedback.
- Access to Indian legal materials.

Initial assessment:

Shisho is an adjacent competitor. Its publicly described primary workflow is more focused on drafting and legal practice than independent case-reasoning assessment.

## 3. Initial Feature Comparison

| Feature                                 | Tark                     | Vakalat.School              | Shisho            |
| --------------------------------------- | ------------------------ | --------------------------- | ----------------- |
| AI legal tutoring                       | Yes                      | Yes                         | Courses/mentor    |
| Socratic questioning                    | Yes                      | Moot questioning            | Not established   |
| Reasoning-gap diagnosis                 | Yes                      | Feedback/scorecards         | Not established   |
| AI grading                              | Yes                      | Yes                         | Not established   |
| Case simulations                        | Yes                      | Yes                         | Not established   |
| Source-linked feedback                  | Requires testing         | Authority checks advertised | Yes, for drafting |
| Unfamiliar-case transfer evaluation     | Outcome pilot advertised | Not established             | Not established   |
| Public reproducible reasoning benchmark | Not established          | Not established             | Not established   |

Note: "Not established" means not verified from the public sources reviewed. It does not mean the competitor does not have the feature.

## 4. Initial Findings

1. AI legal tutoring is already an established product direction.
2. Socratic reasoning and reasoning-gap diagnosis are already advertised by Tark.
3. AI case simulations and legal assessment are already advertised by Vakalat.School.
4. Source-linked legal feedback exists in adjacent products such as Shisho.
5. Ratiqora cannot claim uniqueness based only on combining LLM, RAG, feedback and scoring.

## 5. Potential Research Opportunities

The following are hypotheses requiring further investigation:

### Hypothesis A — Evidence-grounded reasoning evaluation

Can feedback be evaluated at the individual reasoning-step level against relevant judgment passages?

### Hypothesis B — Unfamiliar-case transfer

Can learners demonstrate improvement when analysing cases they have not previously practised?

### Hypothesis C — Retrieval and feedback reliability

Can we measure Finds the most relevant legal information,Provides correct references to legal sources,Makes claims that are not supported by legal sources,Knows when it does not have enough information to answer and avoids guessing?

## 6. Preliminary Conclusion

The initial competitor review indicates substantial market overlap.

Ratiqora should not position itself as a unique AI legal tutor, moot-court simulator, reasoning-error detector or legal-source checker.

The proposed research direction is to develop and evaluate a source-grounded Constitutional Law reasoning trainer using a transparent assessment rubric and unfamiliar-case evaluation.

This remains a hypothesis. Further competitor investigation, dataset analysis, expert review and experiments are required before claiming a validated research gap.

## 7. Sources

1. Tark — [https://www.thinkwithtark.com/](https://www.thinkwithtark.com/)
2. Vakalat.School — [https://www.vakalat.school/](https://www.vakalat.school/)
3. Vakalat.School AI Moot — [https://www.vakalat.school/ai-moot](https://www.vakalat.school/ai-moot)
4. Shisho — [https://www.shisho.cloud/](https://www.shisho.cloud/)

# 8. Deep-Dive Analysis: Tark

**Website:** [https://www.thinkwithtark.com/](https://www.thinkwithtark.com/)
**Review date:** 10 November 2026
**Competitor category:** AI-powered legal reasoning education
**Overlap with Ratiqora:** Very high

## 8.1 Product Workflow

Tark advertises a Socratic learning workflow.

Its process:

1. The student receives a legal question.
2. The student provides an initial response.
3. Tark analyses the response.
4. It asks a follow-up question based on the student's reasoning.
5. It gradually provides hints when necessary.
6. The student attempts to reach a reasoned conclusion independently.

Tark also describes answer-leak evaluations intended to prevent the tutor from revealing the answer too early.

## 8.2 Reasoning-Arc Visualisation

Tark converts student conversations into visual reasoning paths.

Its advertised elements include:

- Issue: the legal question identified by the student.
- Move: the argument or reasoning step made by the student.
- Gap: the weakness identified in the reasoning.
- Resolution: the way the reasoning develops after addressing the gap.

This feature overlaps with Ratiqora's earlier proposed reasoning visualisation.

## 8.3 TRIM — TARK Reasoning Intervention Method

Tark describes TRIM as its proprietary reasoning diagnostic method.

It evaluates student reasoning against faculty-authored rubrics and more than 70 checkpoints.

Its publicly described reasoning-gap categories include:

1. Missed Issue.
2. Rule Misapplication.
3. Conflation(combine 2 or more).
4. Circular Reasoning.
5. Overgeneralization.
6. Ignored Counterargument.
7. Unsupported Assertion.
8. Authority Misuse.

**Finding:** Reasoning-error identification and structured rubric-based feedback cannot independently be claimed as Ratiqora's unique contribution.

## 8.4 Faculty and Institutional Features

Tark advertises:

- Faculty-authored rubrics.
- Individual reasoning-arc reviews.
- Cohort-level competency reports.
- Identification of common reasoning difficulties.
- Faculty correction and validation of diagnoses.
- Educational competency reporting.
- Institutional pilots with control-group outcome measurement.

**Finding:** Institutional assessment and cohort analytics are also existing advertised capabilities.

## 8.5 Research and Development Evidence

A public AI Grand Challenge submission describes Tark.AI as a reasoning-first legal education platform using Socratic logic trees, structured reasoning, multilingual support and TRIM.

The submission is useful evidence of the team's stated design and development direction.

However, the submission and product website do not independently establish the accuracy of all diagnostic features or the size of any measured learning improvement.

## 8.6 Ratiqora Feature Overlap

| Proposed feature                                             | Tark overlap    |
| ------------------------------------------------------------ | --------------- |
| Socratic questioning                                         | High            |
| Step-by-step reasoning practice                              | High            |
| Reasoning-gap diagnosis                                      | High            |
| Rubric-based assessment                                      | High            |
| Visual reasoning paths                                       | High            |
| Faculty analytics                                            | High            |
| Learning-outcome measurement                                 | High            |
| Constitutional Law evaluation benchmark                      | Not established |
| Retrieval relevance evaluation                               | Not established |
| Citation correctness evaluation                              | Not established |
| Unfamiliar-case transfer evaluation with independent scoring | Not established |

"Not established" means that the capability has not been verified in the public sources reviewed. It does not mean that Tark lacks the capability.

## 8.7 Research Implications for Ratiqora

Ratiqora should not attempt to differentiate itself merely through Socratic tutoring, reasoning-gap diagnosis, rubrics, visualisation or student analytics.

Instead, investigate these research questions:

### Research Question A — Source-grounded feedback reliability

Can we systematically evaluate whether each important statement in AI-generated legal feedback is supported by relevant passages from the source judgments?

### Research Question B — Retrieval quality

Can we measure whether the RAG pipeline retrieves the correct passages for specific Constitutional Law issues?

### Research Question C — Unfamiliar-case transfer

Can learners improve their performance when applying legal principles to unfamiliar cases after practising with Ratiqora?

### Research Question D — Appropriate abstention(Ai knows when to not answer)

Can the system recognise when the retrieved evidence is insufficient and avoid guessing or generating unsupported legal conclusions?

## 8.8 Preliminary Conclusion

Tark is a very high-overlap competitor and substantially narrows the scope for claiming novelty in legal reasoning education.

The strongest direction for further investigation is a reproducible, source-grounded evaluation framework focused on Indian Constitutional Law, retrieval quality, citation support and transfer to unfamiliar cases.

This is a proposed research direction, not a confirmed market gap. It requires further competitor investigation, dataset feasibility checks, expert review and experimental validation.

## 8.9 Sources

1. Official Tark legal education website: [https://www.thinkwithtark.com/](https://www.thinkwithtark.com/)
2. AI Grand Challenge submission: [https://aigrandchallenge.inria.fr/processes/AI/f/41/proposals/101?component_id=41&locale=en](https://aigrandchallenge.inria.fr/processes/AI/f/41/proposals/101?component_id=41\&locale=en)

## 9. Final Conclusion — Tark Investigation

**Investigation status:** Initial public-source investigation completed.  
**Competitor classification:** Direct competitor.  
**Overlap with Ratiqora:** Very high.

### Key Findings

Tark already advertises Socratic legal tutoring, adaptive questioning, reasoning-arc visualisation, reasoning-gap diagnosis, faculty-authored rubrics, TRIM-based assessment, cohort analytics and institutional learning-outcome pilots.

Consequently, Ratiqora cannot claim novelty merely through AI tutoring, reasoning diagnosis, structured feedback, visual reasoning or learning analytics.

### Potential Research Direction

The investigation suggests four areas worth examining further:

1. Source-grounded legal feedback reliability.
2. Retrieval relevance and citation correctness.
3. Independent assessment of performance on unfamiliar cases.
4. Appropriate abstention when retrieved evidence is insufficient.

These remain research hypotheses rather than confirmed gaps in Tark's product.

### Limitations of This Investigation

The review was based on public product descriptions and a public AI Grand Challenge submission. No hands-on product testing, independent technical audit or verification of institutional learning outcomes has been completed.

### Final Decision

Ratiqora will not attempt to replicate Tark's general-purpose Socratic legal tutoring approach.

Further development should investigate whether a reproducible, source-grounded evaluation framework for Indian Constitutional Law can provide measurable evidence about AI feedback reliability and transfer of legal reasoning skills to unfamiliar cases.

The investigation of Tark's publicly available information is complete for this initial research stage. A deeper product comparison may be conducted if hands-on access becomes available.

Parliament can change the Indian Constitution, but it cannot destroy its most important basic features.

# 9. Deep-Dive Analysis: Vakalat.School

**Website:** [https://www.vakalat.school/](https://www.vakalat.school/)
**Competitor category:** AI-powered legal education and advocacy training
**Overlap with Ratiqora:** Very high

## 9.1 Product Overview

Vakalat.School is an AI-powered legal education platform designed for law students, legal aspirants and practising advocates.

Its main objective is to make legal education accessible through AI-based teaching, examinations, practical advocacy simulations and legal competency assessment.

The platform advertises three major learning components:

1. AI Professor.
2. AI Moot Court.
3. AI Classes.

It also offers AI-generated courses, examinations, grading, multilingual learning and law-awareness scoring.

## 9.2 AI Professor — Tutoring and Examinations

Vakalat.School provides an AI professor that teaches legal subjects and helps students understand legal concepts.

Its advertised capabilities include:

- Generating complete courses and structured lessons.
- Explaining legal provisions and judgments.
- Answering student questions through one-to-one chat.
- Providing personalised explanations and revision.
- Generating written examination papers.
- Evaluating typed answers and uploaded handwritten answer sheets.
- Providing marks and feedback for individual questions.

For example, its Constitutional Law demonstration discusses the Basic Structure Doctrine(Parliament can change the Indian Constitution, but it cannot destroy its most important basic features.) and the Kesavananda Bharati judgment.

**Finding:** AI legal tutoring, Constitutional Law explanations, examination generation and AI-based grading cannot independently be claimed as unique Ratiqora features.

## 9.3 AI Moot Court — Practical Legal Reasoning

Vakalat.School provides an AI Moot Court that allows students and advocates to practise legal arguments before an AI judge.

Its advertised workflow:

1. **Receive a legal problem:** Select a legal area and receive a moot problem, or upload an actual case file.
2. **Present arguments:** Submit arguments through text or voice.
3. **Face AI cross-examination:** The AI judge asks questions, challenges arguments and examines cited authorities.
4. **Receive a judgment:** The AI produces a reasoned judgment and advocacy scorecard.

It also advertises counsel-versus-counsel competitions in which two participants argue opposite sides of the same case.

The platform evaluates several advocacy dimensions:

- Legal reasoning.
- Use of legal authorities.
- Structure and clarity.
- Response to judicial questions.
- Court craft and presentation.

**Finding:** Case simulations, legal argument construction, counterargument practice, AI questioning and structured advocacy feedback already exist as advertised capabilities.

## 9.4 Legal Source and Provision Verification

An important feature of Vakalat.School's AI Moot Court is its advertised legal provision verification.

The platform claims that its AI judge checks cited legal provisions against a library of Indian laws.

For example, if a student incorrectly uses Article 35 instead of Article 14 for an equality-related argument, the AI judge is expected to identify the mistake and explain the correct provision.

It also advertises mappings between older and newer laws, such as:

- IPC to BNS.
- CrPC to BNSS.
- Evidence Act to BSA.

However, two different technical tasks must be distinguished:

1. **Legal provision verification:** Checking whether the cited(sourced) Article or section exists and whether the reference is correct.
2. **Judgment-passage verification:** Checking whether a specific passage from a judgment genuinely supports the legal argument being made.

The public product information establishes that provision verification is advertised. It does not independently establish the accuracy or completeness of paragraph-level judgment verification.

**Finding:** Basic legal provision checking cannot be considered a unique Ratiqora feature. More detailed source-grounded reasoning evaluation remains worth investigating.

## 9.5 AI Classes and Multilingual Learning

Vakalat.School also advertises live AI-powered classrooms.

Its capabilities include:

- Scheduled group classes.
- AI faculty teaching through voice and a digital blackboard.
- Student questions during live classes.
- Course revisions and replay.
- Interactive learning with other students.

The platform advertises multilingual(multilanguage) teaching and learning.

Its official website mentions support for 22 Indian languages for the AI Faculty, while its AI Moot Court page specifies 12 Indian languages for courtroom hearings.

**Finding:** Multilingual legal learning and interactive AI teaching are already advertised capabilities.

## 9.6 Law-Awareness Score and Institutional Features

Vakalat.School also aims to measure and communicate a student's legal competence.

Its advertised features include:

- A law-awareness score based on examination performance.
- Subject-wise competency breakdowns.
- AI-generated and AI-graded examinations.
- Shareable student scores.
- Employer access to student competency information.
- College-oriented white-label platforms.
- Bulk student enrolment.
- Institutional examinations and gradebooks.

The platform aims to connect legal education with employment by allowing employers to evaluate candidates using their reported legal competency scores.

**Finding:** Student assessment, competency scoring, institutional learning management and educational analytics cannot independently be claimed as unique Ratiqora contributions.

## 9.7 Ratiqora Feature Overlap

| Proposed feature                      | Vakalat.School overlap        |
| ------------------------------------- | ----------------------------- |
| AI legal tutoring                     | High                          |
| Constitutional Law learning           | High                          |
| Socratic questioning                  | Advertised                    |
| Case simulations                      | High                          |
| Argument and counterargument practice | High                          |
| AI grading                            | High                          |
| Reasoning and advocacy feedback       | High                          |
| Legal provision checking              | Advertised                    |
| Multilingual learning                 | High                          |
| Judgment-passage verification         | Not independently established |
| Retrieval relevance evaluation        | Not established               |
| Unsupported-claim measurement         | Not established               |
| Appropriate abstention evaluation     | Not established               |
| Unfamiliar-case transfer evaluation   | Not established               |

"Not established" means the capability has not been verified through the public information reviewed. It does not mean Vakalat.School lacks the capability.

## 9.8 Research Implications for Ratiqora

The investigation shows that Ratiqora should not attempt to differentiate itself merely through:

- AI legal tutoring.
- Constitutional Law explanations.
- Socratic questioning.
- Case simulations.
- Argument and counterargument practice.
- AI-generated grading.
- Legal provision checking.
- Multilingual learning.

These capabilities already appear in Vakalat.School's advertised product offering.

Instead, further investigation should focus on more specific research questions.

### Research Question A — Judgment-Passage Verification

Can an AI system identify the exact passages in a judgment that support or contradict a student's legal argument?

### Research Question B — Retrieval Quality

Can we measure whether a RAG system retrieves the correct Constitutional Law passages for a particular legal issue?

### Research Question C — Feedback Reliability

Can we measure whether AI-generated feedback correctly identifies reasoning errors without introducing unsupported legal claims?

### Research Question D — Appropriate Abstention

Can the system recognise when available legal evidence is insufficient and avoid generating unsupported legal conclusions?

### Research Question E — Unfamiliar-Case Transfer

Can students improve their ability to analyse unfamiliar Constitutional Law cases after receiving source-grounded feedback?

These are potential research directions, not confirmed market gaps.

## 9.9 Preliminary Conclusion

Vakalat.School is a very high-overlap competitor for Ratiqora.

Its AI Professor, AI Moot Court, legal examinations, advocacy scorecards and legal provision verification cover many of the features originally proposed for Ratiqora.

Therefore, Ratiqora should not be developed as another generic AI legal tutor or AI moot court.

The stronger direction for further investigation is a source-grounded legal reasoning evaluation system focused on Indian Constitutional Law.

The proposed system should investigate whether AI feedback is supported by relevant judgment passages, whether retrieval is accurate, whether reasoning errors are correctly identified, and whether students improve when analysing unfamiliar cases.

This research direction is still a hypothesis and requires comparison with existing benchmarks, dataset feasibility analysis, expert validation and experimental evaluation.

## 9.10 Investigation Limitations

This investigation is based primarily on publicly available product pages, platform descriptions and the public application listing.

The following activities have not yet been completed:

- Full hands-on testing of the AI Professor.
- Full hands-on testing of AI Moot Court.
- Independent verification of legal grading accuracy.
- Technical inspection of the RAG architecture.
- Independent evaluation of judgment citation correctness.
- Independent measurement of student learning improvements.

Therefore, advertised capabilities should not be treated as independently demonstrated performance.

## 9.11 Sources

1. Official Vakalat.School website: [https://www.vakalat.school/](https://www.vakalat.school/)
2. AI Professor: [https://www.vakalat.school/ai](https://www.vakalat.school/ai)
3. AI Moot Court: [https://www.vakalat.school/ai-moot](https://www.vakalat.school/ai-moot)
4. Courses: [https://www.vakalat.school/courses](https://www.vakalat.school/courses)

# 10. Deep-Dive Analysis: Shisho AI

**Website:** [https://www.shisho.cloud/](https://www.shisho.cloud/)
**Competitor category:** AI-powered legal education and legal drafting platform
**Overlap with Ratiqora:** Moderate to high (adjacent competitor)

## 10.1 Product Overview

Shisho AI is a legal education and drafting platform designed for Indian law students, aspiring lawyers and practising advocates.

Its main objective is to help users understand Indian law, learn practical legal procedures and improve legal documents through an AI-assisted legal mentor.

Its main product components include:

1. AI Drafting Assistant(helps you write legal documents.).
2. Legal Library(find and study legal information).
3. Structured Legal Courses(learn law step by step).
4. Legal Process Map(visual step-by-step explanation of how a legal process works.).

The platform focuses on both legal learning and practical legal drafting.

**Finding:** Shisho is relevant to Ratiqora because it combines legal education, access to judgments and legal feedback. However, its main advertised workflow focuses more on drafting and practice than on evaluating a student's independent case reasoning.

## 10.2 AI Drafting Assistant

Shisho advertises two main drafting capabilities.

### A. Ask Shisho

Users describe their legal matter and request a first draft.

The platform advertises support for different legal documents, including:

- Plaint(A document filed by a person in court to start a civil case).
- Written statement.
- Legal notice.
- Bail application(request made to the court).
- Affidavit(written statement of facts that a person officially promises are true).
- Writ petition(A request made to a High Court or Supreme Court to protect someone's legal or fundamental rights.).
- Grounds of appeal(The reasons explaining why someone believes a lower court's decision was wrong and should be changed).
- Other legal applications.

### B. Review a Draft

Users paste an existing legal document and receive clause-level comments(specific suggestions).

The advertised review process includes:

- Identifying missing legal requirements.
- Highlighting problematic clauses.
- Providing comments alongside the relevant document sections.
- Referring to relevant Indian legal provisions and authorities.
- Suggesting improvements to the document.

For example, Its public demo shows comments about territorial jurisdiction under Article 226, interim relief(Temporary help or protection requested from the court while the main case is still going on.).

**Finding:** Clause-level feedback and authority-linked comments already exist as advertised capabilities. Ratiqora cannot claim these features alone as unique.

## 10.3 Legal Library

Shisho advertises a legal research and learning library containing:

- Supreme Court judgments.
- High Court judgments.
- Central and state Bare Acts(Laws passed by a particular **State Legislature** that apply within that state's jurisdiction).
- Legal commentary(explanations, opinions, and interpretations written by legal experts to help people understand laws and their meaning.).
- Landmark judgment collections(A collection of important court decisions that every law student or lawyer should know and study).
- Plain-language explanations of legal judgments.

The platform presents legal information in a format intended(**planned**) to make legal research and understanding easier for students and legal professionals.

**Finding:** Access to legal judgments, statutory provisions(specific rules or sections written in a law) and simplified explanations is already available through existing platforms. A legal document collection or judgment summarisation feature alone would not differentiate Ratiqora.

## 10.4 Structured Legal Courses

Shisho advertises two major learning tracks.

### A. Starter

Focuses on foundational legal knowledge and understanding how to prepare an initial legal document.

### B. Proficient

Focuses on more advanced practical topics, including:

- Interim relief(Temporary help).
- Commercial drafting.
- Litigation strategy(A plan made by a lawyer to handle a court case successfully).
- Practical legal procedures(The actual steps followed while handling a legal matter or court case).

The platform also advertises Legal English and Spoken English learning.

An important aspect of its course design is that modules are **designed  to end with a practical legal filing or document rather than only a multiple-choice quiz.**

**Finding:** Structured legal courses and practical legal exercises already exist in the market. Ratiqora should not differentiate itself simply by providing legal lessons and exercises.

## 10.5 Legal Process Map

Shisho presents a stage-by-stage map of the legal process.

Its publicly displayed stages include:

1. Advocate(lawyer who represents someone in court) and forum(The court or legal authority where the case is presented).
2. State and jurisdiction(legal power of a particular court to hear and decide a case.).
3. Drafting(Preparing legal documents by writing the facts, arguments, and requests in a proper legal format).
4. Interlocutory applications(Requests made to the court for temporary help while the main case is still going on).
5. Pleadings(Written documents in which both sides explain their claims and responses).
6. Trial(process in which both sides present their evidence, witnesses, and arguments before the court.).
7. Citations(References to previous court judgments).

This map helps users understand how different stages of legal practice connect with the relevant procedures and legal documents.

**Finding:** Guided legal workflows and procedural learning are existing product capabilities. However, this is different from evaluating whether a student can independently identify legal issues and construct a sound argument from an unfamiliar judgment.

## 10.6 Independent Hands-On Review Findings

An independent review by ScruTool(tool that reviews AI and SaaS tools using hands-on testing) describes hands-on testing of Shisho's free tier.

The review reports the following observations:

- The free-tier drafting assistant displayed demo mode, with no live AI model connected.
- When asked to draft an **in advance** bail application, it returned a generic civil plaint skeleton(template used to prepare a civil case document) instead of a document based on the supplied facts.
- The document-review feature returned predefined comments associated with particular legal phrases.
- A **Meaningless text** still **activated** a formal missing-verification comment.
- The reviewer concluded that the tested free-tier review feature was not genuinely analysing the complete document.

These observations raise questions about the difference between displaying legal comments and genuinely analysing the contents of a legal document.

**Important limitation:** These findings relate to the independent reviewer's testing of the free tier. They do not establish how the paid plans perform, and they do not prove that every Shisho feature is unreliable.

We have not personally tested Shisho.

**Finding:** Product functionality should be evaluated through actual inputs and outputs rather than inferred from marketing descriptions or interface demonstrations.

## 10.7 Ratiqora Feature Overlap

| Proposed feature                                | Shisho overlap                                                               |
| ----------------------------------------------- | ---------------------------------------------------------------------------- |
| AI legal tutoring                               | Partial                                                                      |
| Structured legal courses                        | High                                                                         |
| Constitutional Law learning                     | Legal library includes constitutional material; course depth not established |
| Judgment explanations                           | High                                                                         |
| Practical legal exercises                       | High                                                                         |
| Legal document feedback                         | High                                                                         |
| Clause-level comments                           | High                                                                         |
| Source-linked legal feedback                    | Advertised                                                                   |
| Student case-reasoning diagnosis                | Not established                                                              |
| Student argument and counterargument evaluation | Not established                                                              |
| Retrieval relevance evaluation                  | Not established                                                              |
| Judgment-passage support evaluation             | Not established                                                              |
| Appropriate abstention evaluation               | Not established                                                              |
| Unfamiliar-case transfer evaluation             | Not established                                                              |

"Not established" means the capability has not been verified through the public information reviewed. It does not mean Shisho lacks the capability.

## 10.8 Research Implications for Ratiqora

The investigation shows that Ratiqora should not attempt to differentiate itself merely through:

- Legal judgment libraries.
- Plain-language judgment explanations.
- Structured legal courses.
- Practical legal exercises.
- AI drafting assistance.
- Clause-level feedback.
- Legal authority references.

These capabilities already appear in Shisho's advertised product offering.

However, the investigation highlights an important distinction:

**Displaying a legal comment is not the same as correctly understanding the user's document and supporting that comment with relevant legal evidence.**

This leads to several research questions.

### Research Question A — Evidence-Supported Feedback

Can an AI system provide feedback on a student's legal reasoning where each important legal claim is supported by the correct judgment passage?

### Research Question B — Contextual(Understanding the full situation) Understanding

Can we evaluate whether an AI system understands the complete context of a student's answer instead of responding to isolated keywords or phrases?

### Research Question C — Reasoning-Error Diagnosis

Can the system correctly identify errors such as missed issues, incorrect application of legal rules, unsupported assertions and ignored counterarguments?

### Research Question D — Retrieval Relevance

Can a RAG pipeline consistently retrieve the most relevant Constitutional Law judgment passages for a particular legal issue?

### Research Question E — Unfamiliar-Case Transfer

Can students improve their independent case-analysis ability after receiving source-grounded feedback?

These are potential research directions, not confirmed market gaps.

## 10.9 Preliminary Conclusion

Shisho AI is an adjacent competitor with meaningful feature overlap.

Its legal library, structured courses, practical exercises and clause-level document feedback overlap with parts of Ratiqora's original proposal.

However, its primary advertised focus is legal drafting and practical legal workflow rather than the structured evaluation of a student's independent legal reasoning.

The independent free-tier review also highlights why actual system behaviour must be tested instead of assuming that a feature works as advertised.

Ratiqora should therefore continue investigating a narrower research direction:

A source-grounded Constitutional Law reasoning trainer that evaluates student answers, identifies specific reasoning errors, supports feedback with relevant judgment passages and measures improvement on unfamiliar cases.

This direction remains a hypothesis and requires comparison with existing legal AI benchmarks, dataset analysis, expert validation and experimental evaluation.

## 10.10 Investigation Limitations

This investigation is based on Shisho's publicly available website and an independent reviewer's reported hands-on testing.

The following activities have not been completed:

- Personal hands-on testing of Shisho.
- Testing of the paid drafting assistant.
- Independent evaluation of the paid document-review feature.
- Technical inspection of its retrieval or AI architecture.
- Independent verification of judgment-passage citations.
- Evaluation of its ability to diagnose student reasoning errors.
- Measurement of student learning outcomes.

Therefore, the advertised capabilities and independent free-tier observations should not be treated as a complete technical audit of Shisho.

## 10.11 Sources

1. Official Shisho AI website: [https://www.shisho.cloud/](https://www.shisho.cloud/)
2. Independent hands-on review by ScruTool: [https://www.scrutool.com/review/shisho-ai/](https://www.scrutool.com/review/shisho-ai/)

We have investigated:
1. Tark — AI legal tutoring and reasoning diagnosis.
2. Vakalat.School — AI legal education, moot court and assessment.
3. Shisho — legal education, drafting and document feedback.
