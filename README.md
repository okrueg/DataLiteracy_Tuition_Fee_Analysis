# Analysis of the Impact of Baden-Würtemberg Tuition Fees on International Student Populations

## Motivation

Would you still choose the University of Tübingen if you had to pay 1500€ to enter it? The State Baden-Würtemberg probably estimated that most internationals would answer this question positively when they introduced tuition fees for most non-EU students in 2017.

In this analysis, we want to find if they actually went on choosing Tübingen or if the fees made them change their mind.

## Project Overview

The project aims at exploring the evolution of student enrolment in Baden-Würtemberg (BW) through the last twenty years and to investigate how it relates to variables such as the program, semester, university, gender and most importantly nationality and country of eductation.

This exploration will provide us material to work our main question : Do we observe a trend change in 2017 for non-EU students, and if yes, can it be explained by the introduction of tuition fees?

Answering this question will involve comparing to a university that doesn’t have tuition fees, and predicting what post-2017 enrolment would have looked like without tuition fees to compare with the reality.

## Research question

### Main question

How did the introduction of tuition fees for non-EU/EEA international students in Baden-Würtemburg in 2017/2018 admissions relate to changes in non-EU student enrolment, and did these changes differ across various universities, country of origin and degree levels?

### Sub-questions

- How did enrolment of non-EU students figukres changed around 2017 in BW
    - How does this effect change by the degree level?
    - How has the Non-EU makeup of the student population by country of origin changed in BW
- Are the changes observed caused by the introduction of tuition fees?

## Datasets

### University of Tübingen

The University of Tübingen issues every semester since summer 2003 a pdf file (we did not find a tabular file format) containing:

- Gender split by subject and overall
- Nationality (including the Land for German students) overall and internationals rate by subject
- Current semester count by subject

### University of Stuttgart

Similarly to Uni Tübingen, Uni Stuttgart provides for each semester since 2003 in pdf format:

- Nationality and country of education counts overall
- Current semester count by subject

In addition, they provide 3 pdfs with the same information, only counting women, foreign (nationality-wise), and international (Abitur not in Germany) respectively. This will allow us to deduce:

- Gender split by subject and overall
- international/foreign rate by subject

### University of Cologne

The university of Cologne provides one pdf per year since 2014 with information on the 5 previous years on :

- Gender split by subject and overall
- Top 10 nationalities overall and foreign rate by subject
- Current semester count by subject

### GENESIS

Standardised data for all 16 states of Germany. The tables of interest are Table 21311-0002 ("table 2") and Table 21311-0011 ("table 11").

It does not distinguish between EU and non-EU students.

- Table 2 : Students by university, gender, and by German or Foreigner
- Table 11 : Same with first-year students only

## Planned Analysis Workflow

This is what we plan to do before starting the project.

### Repository

All the analysis will be written in a single Git repository. Its structure will be similar to what was presented in the lecture and the code will be written in python using standard libraries as needed.

### Investigation of Tübingen’s data

#### Data Collection

We will download the dataset the website. Then, we will use an automated tool to extract the data into a csv format. We will randomly check some entries by hand until we are confident that the process didn’t alter the data.

#### Data Cleaning

We will plot the data and perform some basic checks to correct thee data in case of any abnormality. For example, if for one subject the shares of Germans and internationals add up to 150%, we might exclude it from the analysis.

We expect to have to correct for the COVID crisis, but we do not yet know how.

#### Pattern Research

We will explore the data, looking for correlations and differences between groups. We will answer the following question : *Does the non-EU group show a change of trend after 2017, using the EU group as baseline?*

#### Interpretation

We will try to interpret the trends we observe, think of possible causes, test for significance. This might lead us to go back to cleaning the data or look for other patterns.

### Replication with Stuttgart’s data

#### Protocol

Still based on Tübingen’s data, we write down hypotheses and test statistics with clear thresholds, as well as a protocol to analyse the data and draw conclusions from it.

#### Replication

We collect and clean Stuttgart’s dataset, and we format it so that we can analyse it the same way as Tübingen’s, then we apply the protocol. This should allow us to determine whether the results holds for the whole Baden-Würtemberg or if they were specific to Tübingen and potentially caused by too much liberty in data exploration.

### Causality test with Cologne’s data

#### Setup

We collect and clean Cologne’s dataset. Then, we use it as baseline to know the marginal change of trend of Tübingen/BW. We will attribute this marginal effect to the tuition fee.

#### Modelling

We take an other approach to answer the question: we use pre-2017 Tübingen/BW data, and the full Cologne data to model tuition-free enrolment.

#### Extrapolation

We will then extrapolate on post-2017 Tübingen/BW to predict enrolment. This will give us the probability under our model to observe the actual trend if the tuition fees had no effect, which we will use to answer our main question.
