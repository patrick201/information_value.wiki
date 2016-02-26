Welcome to the information_value wiki!
This is a python tool to calculate WOE (Weight Of Evidence) and Information Value of binary classification dataset. 
WOE is an approach to encode a categorical feature to a continuous value stands for the events frequency odds.

WOE = ln(percent of events / percent of non-events)
e.g. events means y=1 rows and non-events means y=0 rows

Information Value (IV) is a measure of the predictive capability of a categorical feature to accurately predict the events.

IV(i) = (percent of events - percent of events) * WOE  (for each category label)
The total IV of a variable is the sum of IV's of its categories. 

Following is what the values of IV mean according to Siddiqi (2006): 
Information Value   Predictive Power 
 < 0.02             useless for prediction 
0.02 to 0.1         Weak predictor 
0.1 to 0.3          Medium predictor 
0.3 to 0.5          Strong predictor 
 > 0.5              Suspicious or too good to be true 

