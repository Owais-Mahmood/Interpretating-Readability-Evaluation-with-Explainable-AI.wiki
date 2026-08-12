## 22nd June 2026
**Time**: 15:15 - 16:00

**Location**: Laidlaw Café Nero, University of Leeds

**Attendees**: Owais (intern), Nouran Khallaf (PI)

### Onboarding & Setup
First day on campus. Got set up with a desk and was added to the relevant Teams channels and GitHub repositories.

### Expectations
Nouran asked about my expectations for the internship. I said I wanted to gain hands-on experience in computer science, but was drawn to this opportunity specifically because of the research angle. I acknowledged that I'm not expected to come in knowing everything, but that I should be proactive. Nouran said she'd be available to help whenever needed.

### Project Background
Was introduced me to the iDEM project and its consortium of partners, giving me broader context for the research.

### Actions
* Set up a GitHub for the project to track progress, reading notes, and meeting minutes
* Request a HPC account
* Read the paper: Reading Between the Lines: A dataset and a study on why some texts... and make notes (will be logged on the GitHub Wiki under [[Reading Materials]])

## 30th June 2026
**Time**: 12:15 - 13:15

**Location**: Laidlaw Ground Floor Group Room 2, University of Leeds

**Attendees**: Owais (intern), Nouran Khallaf (PI)

### NLP Overview
Nouran gave an overview of core NLP concepts and how they relate to the project, providing context for the explainability and readability evaluation work. The aim was to make sure I understood the reasoning behind tasks before being asked to carry them out, rather than just following instructions without context.

### Repo Updates
Nouran added the following to the project repo:
* XAI methods we may use and compare
* Intern Task 1: Dataset Understanding, Edit Analysis and Strategy Readiness
* strategy_annotations_template.csv (dataset)

### Actions
* Review the XAI methods file
* Work through Task 1: dataset understanding, edit analysis, and strategy readiness, using strategy_annotations_template.csv

## 08th July 2026
**Time**: 16:30 - 17:30

**Location**: Parkinson Building 115, University of Leeds

**Attendees**: Owais (intern), Nouran Khallaf (PI), Serge Sharoff

### Progress on Task 1
We discussed my progress on Task 1. I had completed 15 out of 23 subtasks, which Nouran said was really good. It was decided that I don't need to finish the remaining subtasks and can move on to Task 2.

### Introduction to Task 2: Comparative Explainability Benchmark for Multi-Label Simplification Classifier
The aim of Task 2 is to compare different explainability methods applied to a multi-label simplification classifier. Specifically, the task involves explaining the predictions of existing classifiers and checking whether those explanations align with real simplification edits found in the corpus.

The following explainability methods were decided on for comparison:
* Raw Attention
* Attention Rollout
* GradientSHAP
* AttnLRP

### Actions
* Begin Task 2 using the four agreed explainability methods above
* Task 1 formally set aside

## 21st July 2026
**Time**: 162:00 - 16:00

**Location**: Laidlaw Ground Floor Group Room 3, University of Leeds

**Attendees**: Owais (intern), Nouran Khallaf (PI)

### Task 2 — Conceptual Grounding
Nouran dedicated this session to building understanding of the explainability methods we'll be using in Task 2, rather than jumping straight into implementation. We watched several YouTube videos covering XAI concepts including Integrated Gradients, GradientSHAP, and related techniques. Nouran emphasised the importance of understanding what we're doing and why, not just executing tasks.

### Pipeline Discussion
We discussed the Task 2 pipeline and the four agreed explainability methods:
* Raw Attention
* Attention Rollout
* GradientSHAP
* AttnLRP

Nouran shared resources including a folder containing various explainer versions, with the instruction to implement only the four agreed methods, as well as a notebook for Integrated Gradients applied to another classifier for reference.

### Actions
* Begin setting up the Task 2 explainability pipeline
* Work from the provided explainer folder, implementing only the four agreed methods
* Use the provided IG notebook as a reference point