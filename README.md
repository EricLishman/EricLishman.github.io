DSC 110: Introduction to Data Science and Programming

MCPHS, Fall 2026

This repo has my work from DSC 110. It was my intro to data science, and almost everything we did used healthcare data. We coded in SQL, Python, and R.

The whole course is built on three kinds of questions:

Description: what does the data look like?
Prediction: what is likely to happen?
Causal inference: did one thing actually cause another?

Most classes were live coding, where we typed along with the professor. At first that felt redundant to me. But listening and typing what he typed is what made it feel like I was actually learning, and not just watching.

Below is what I learned, then a tour of the folders.

What I learned

I grouped this by topic and not strictly by week, because that is how it fits together in my head.

Healthcare data (Weeks 1–3)

We started with where the data comes from before touching any code. One doctor visit creates two records:

Claims. The provider bills insurance using codes. ICD is for diagnoses (I10 = hypertension), CPT is for procedures and visits, and NDC is for drugs.
EHRs. The electronic health record has demographics, visit notes, labs, and meds. It has more detail than claims, but a lot of it is unstructured and different systems don't connect well.

Neither one has the full picture, so companies link them. They do it with tokenization, which turns a patient's identifiers into a one-way code so records can be matched without showing who the patient is.

Other data sources are clinical trials, surveys like NHANES, and wearables.

For storage, I learned why a laptop is a bad place for health data (no backup, and a lost laptop is a data breach) and why companies use servers, either on-prem or in the cloud (AWS, Google Cloud, Azure). Databases also beat Excel because they hold way more rows, lots of people can use them at once, and changes are tracked.

HIPAA has two main rules. The Privacy Rule says to share only the minimum necessary health information. The Security Rule covers administrative, physical, and technical protections.

SQL (Week 3)

SQL was the first language we used, in SQLite Online. I can now:

Create a table and insert rows
Pull a whole table, just some columns, or just some rows with WHERE
Summarize with COUNT, AVG, and GROUP BY
Join tables. An inner join keeps only rows that match in both tables. A left join keeps everything from the left table even with no match.

I also learned what a primary key is: a column that never repeats, like a patient ID.

Python basics (Week 4)

We used Google Colab and saved our notebooks to GitHub. We covered variables, lists, dictionaries, functions, and loops.

The small rules caused most of my errors: ( and [ are not the same thing, counting starts at 0, and # makes a comment.

Description (Weeks 5–7)

We used NHANES data to answer one question: how common is diabetes, and does it change with BMI?

Cleaning (Pandas). Find missing values with isna, then drop them with dropna or fill them with fillna. Use cut to turn a number like BMI into categories, and map to change coded values into labels.

Summarizing. It depends on the type of variable. For numbers, use the mean and standard deviation if the data is normally distributed, or the median and IQR if it is not. For categories, use a frequency table or a cross tab.

Visualizing (Matplotlib). The chart depends on the variables:

One number: histogram
One category: bar chart
Two numbers: scatter plot
One number and one category: box plot

Dashboards (Tableau Public). A dashboard puts several charts in one place with no code. The benefit is that people can answer their own follow-up questions with a few clicks instead of asking the analyst again. I made an age histogram, diabetes prevalence, BMI by diabetes, diabetes by race, and a map with filters, then put them together in one dashboard and published it.

Prediction (Weeks 8–10)

Prediction is useful in healthcare because you can act early. The class example was a sepsis model that watches every patient all the time and can warn the staff before the patient crashes.

Regression predicts a number, like length of stay. Classification predicts a category, like diabetes or no diabetes. We built a diabetes model with scikit-learn in three steps.

1. Prepare the data

Remove rows we don't need (anyone under 18)
Drop columns that don't help (ID) or that would be cheating (HbA1c, because it is only ordered when diabetes is already suspected)
Fill in missing values with the mean
Make the target 1 for diabetes and 0 for no diabetes
One-hot encode categories into 0/1 columns
Scale the numbers so blood pressure doesn't count more than BMI just for being a bigger number
Split the data 80% for training and 20% for testing

2. Build the model

Linear regression fits a line with a coefficient for each variable.
Logistic regression keeps the output between 0 and 1, so it works as a probability.
Decision tree is a set of yes/no splits.
Random forest is many trees that each vote.
XGBoost builds trees one at a time, and each one fixes mistakes from the last.
Neural network has an input, hidden layers, and an output, and learns patterns from its own errors.

3. Evaluate and explain

For classification we start with the confusion matrix. Sensitivity (recall) is how well the model catches people who have diabetes. Specificity is how well it catches people who don't. Precision (PPV) is how often a positive prediction is right. AUC is one number to compare models, where 1 is perfect and 0.5 is a random guess. Lowering the threshold from 0.5 makes the model more sensitive.

For regression we used MAE, RMSE, and R squared. RMSE punishes big errors more because the errors get squared.

Some models are black boxes (random forest, XGBoost, neural networks), and providers may not trust a model they can't understand. We used feature importance, partial dependence plots, and SHAP to explain them.

Building the prediction models was one of my favorite parts of the course. It was the first time the code felt like it was doing something real with the data.

Causal inference (Weeks 11–12)

This is where we switched to R in Posit Cloud. It was the hardest part of the course for me. The statistics (p-values and confidence intervals) took me the longest to get, and I was learning a new language at the same time.

A randomized clinical trial assigns patients to treatment or control at random, so the two groups are basically the same. That means a difference in results can be credited to the drug. We followed a made-up brain tumor drug through a small trial. What I took from it:

The effect size is the real difference between the groups.
The 95% confidence interval is the range the true effect probably falls in. If it includes the "no effect" value, the result is not significant.
A p-value under 0.05 is called significant, but it only gives a yes or no. The effect size and confidence interval tell you more.
Power is planned before the trial. In our example the same drug went from not significant with 5 patients per group to significant with 15. Nothing changed except the sample size.

Trials are not always possible, so we also used observational data. The big problem there is confounding, and we adjusted for it in R with regression and propensity score matching.

Best practices and careers (Week 13)
Terminal: pwd, ls, cd, mkdir, touch, and rm. Typed commands can be repeated by anyone, which is why programmers prefer them. rm has no recycle bin.
Git: git clone, git status, git add ., git commit -m "message", and git push. I practiced in GitHub Codespaces.
AI coding: chat tools answer questions and you copy the answer. Agents make the changes for you. We used one to start a personal website, which was my other favorite part of the class.
Careers: data jobs in healthcare are in pharma, hospitals, and insurance. Job titles change a lot, so it helps to search with different keywords.
My main takeaways
Figure out which of the three questions you are asking first. That decides which tools to use.
Knowing where the data came from tells you what it can and can't answer.
Writing comments for a beginner is harder than it sounds. I got feedback on my comments and resubmitted, and fixing them made me check whether I really understood the code.
Typing the code myself beats watching someone else do it.
Repository tour
Folder	What is inside
SQL/	Week 3 SQL queries with my comments: tables, filters, summaries, joins
Python/	Week 4 intro notebook: variables, lists, dictionaries, functions, loops
Description/	Weeks 5–6 notebooks: cleaning, summarizing, and charting NHANES data
Prediction/	Weeks 8–10 notebooks: data prep, model building, evaluation and explanation
Causal_Inference/	Weeks 11–12 R scripts: clinical trial analysis and observational data

The Python notebooks open in Google Colab. The R scripts run in Posit Cloud.

AI disclosure

I used AI to help write this README.

Model: Claude Fable 5.2
Prompt: I had a conversation with Claude, told it everything about the class that i learned. I also attached my syllabus so I could have Claude ask me questions about the course and discuss other parts I wasn't able to actively recall.
