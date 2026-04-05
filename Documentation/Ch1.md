# Introduction


### The Supervised Learning Problem
<ul>
    <li>Outcome measurement Y (the dependent variable, response, or target)</li>
    <li>Vector of p predictor measurements X (called inputs, regressors, covariates, features, independent variables)</li>
    <li>In the regression problem, Y is quantatitative (for example price)</li>
    <li>In the classification problemm Y takes value in a finite unordered set (boolean values, digit from 0-9, cancer class of tissue sample)</li>
    <li>There will be training data (x1, y1), ..., (xN, yN). These are observations (examples or instances) of these measurements</li>
</ul> 

The objective for training data is that we would like to: (1) Accurately predict unseen test cases, (2) understand which inputs affect the outcome, and how, (3) Assess the quality of our predictions and inferences

### Unsupervised Learning

<ul>
    <li>No outcome variable, just a set of predictors (features) measured onna set of samples.</li>
    <li>Objective is not well known. We have to find groups of samples that behave similarly, find features that behave similarly, find linear combinations of features with the most variation</li>
    <li>Difficult to know how well youre doing</li>
    <li>Dufferent from supervised learning but can be useful as a pre processing step for supervised learning</li>
</ul>

### Statistical Learning vs Machine Learning
Machine learning came from a subfield of Artificial Intelligence. Statistical learnng came from a subfield of Statistics. Theres alot of overlap between the 2. 

ML has a greater emphasis on large scale applications and prediction accuracy.

Statistical learning emphasizes models and thier interpretability, and precision and uncertainty. 

