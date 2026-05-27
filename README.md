# resume-scoring
Building AI course project

## Summary
An AI tool returning a probability score to get an interview based on a resume and a Job description

## Background
The job market has been quite difficult in the past years and it might be hard for candidates to stand out.
The first step in the hiring process is to get your resume selected by the recruiter to get a chance to land an interview.
By having a probability score, user will be able to 
* decide whether a Job Description is a good match and if it is worth applying
* tweak their resume to increase their change of getting an interview

## How is it used?
The solution will consist of a web interface where the user can either upload or copy/paste their resume and a JD, and then launch the scoring to get the matching score. 

## Data sources and AI methods
Combination of self-collected data from linkedIn and other common job searching platform for the JD side
For the CV side I will explore the following public data sets:
* Djinni recruitment dataset: which has JD and anonymised cadidates CV split by language
* netsol/resume-score-details: which contains resume-JD samples with matched / mismatched info and scoring details

## Challenges
* __Prediction vs Reality__: This solution can't predict what a real recruiter will decide. It is missing some context such as budget vs expected salary, timing, number of other applicants, internal referrals, etc... that might also impact the recruiter's decision. It does not replace human judgement for shortlist decision
* __Actionalbe insights__: If we give only a score with no insights into what to change or feedback on the resume itself, the user might not know how to improve his resume.
* __Bias and fairness__: AI training can reproduce bias present in past hiring data, such as gender, race, age, school prestige, and therefore give a low ranking to candidates even when they are qualified. So this is something to take into consideration when building the model
* __Privacy and compliance__: Resume can contain sensitive personal data, so the solution  should have clear retention rules, access contral and respect data privacy requirements from the contries where it is deployed.

## What next?
This project could grow into a AI Career coach platform, providing features such as
* actionable feedback to improve resume,
* 1-2-1 coaching session with a virtual career coach to support people transitioning jobs and increasing their changes to land a new role.
* mock interviews with a virtual recruiter based on JD

## Acknowledgments
Thansk to [elements of AI](https://www.elementsofai.com/) for great course content and the inspiration
