# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `#`1

Describe the purpose of your survey:

The purpose of the survey is to gather insights about voters' top issues, expectations, and preferences as the election approaches. With this information, the party can customize its campaign strategy and platform accordingly.

Describe your target population, sampling frame, sampling units, and observational units:

Target population: Eligible voters (Canadian citizens, 18 and older)
Sampling frame: Election Canada's list of eligible voters
Sampling units: An individual eligible voter within the sampling frame
Observational units: An individual eligible voter within the target population

Your 5-10 question survey:
```
1. How likely are you to vote for the Awesome Party in the upcoming election? (sliding scale - multiple choice single-select)
    a. Very likely
    b. Somehwat likely
    c. Undecided
    d. Somewhat unlikely
    e. Very unlikely
    f. Prefer not to answer

2. What are the 3 most important issues facing Canada today? Please select 3 issues. (multiple choice multi-select)
    a. The rising cost of living
    b. The economy
    c. U.S. tensions
    d. Healthcare
    e. Housing affordability
    f. Immigration
    g. Crime & public safety
    h. Climate change
    i. Job security & unemployment
    j. Indigenous reconciliation
    k. Other _______ (please specify)
    k. Prefer not to answer

3. What are the 3 most important factors that help you decide how to vote? Please select 3 issues. (multiple choice multi-select)
    a. Party platform
    b. Local MP
    c. Debates
    d. Strategic voting
    e. Discussions with friends & family
    f. Media coverage
    g. Past performance of the leader or party
    h. Other ________ (please specify)
    i. Prefer not to answer

4. What are the 3 most important qualities in a political leader? Please select 3 issues. (multiple choice multi-select)
    a. Integrity
    b. Political experience
    c. Strong leadership
    d. Economic competence
    e. Communication skills
    f. Empathy
    g. Leadership
    h. Other ______ (please specify)
    i. Prefer not to answer

5. How well do you think Awesome Party's leader understands the issues facing Canada? (sliding scale - multiple choice single-select)
    a. Very well
    b. Somewhat well
    c. Neutral
    d. Somewhat poorly
    e. Very poorly
    f. Prefer not to answer

## Part B - Survey Evaluation:

Identify and describe survey features:

```
1. Sample type: rejective sampling, multi-stage stratified sampling (stratified by province and population groups)
2. Sample size: 16,760 (41.9% response rate and 40,000 questionnaires sent out)
3. Target population: all persons 15 years of age and older in Canada, excluding residents of the Yukon, Northwest Territories, and Nunavut, full-time residents of institutions, and residents of First Nations reserves
4. Sampling frame: residents of Canada 15 and over, who have a landline or cellular number registered with Statistics Canada dwelling frame
5. Survey mode(s): electronic questionnaire or through CATI (computer assisted telephone interviewing)
6. Timeline: 2018-09-04 to 2018-12-28 for data collection
7. Response rate: 41.9%
8. Weights: 
    a. WGHT_PER: This is the basic weighting factor for analysis at the person level, i.e. to calculate estimates of the number of persons (non-institutionalized and aged 15 or over) having one or several given characteristics.
    b. Person weight for respondents who were non-volunteers & not 'rejected' was mulitiplied by a factor to adjust for rejective sampling.
9. Data processing: Processing used the SSPE set of generalized processing steps and utilities to allow subject matter and survey support staff to specify and run the processing of the survey in a timely fashion with high quality outputs.
10. Cleaning, imputation, etc: Except in a few cases, all imputations were made using donor records selected through a score function. 
11. Sources of error: imperfect coverage & non-response
12. Limitations, known biases, etc: non-response bias
13. Link to documentation and any additional sources used: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 19/10/2025`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
