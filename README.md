
# CMSE202_Git_Started
CMSE 202 repository for the in-class assignment that involves collaborating with Git.

-- Documented by Amrita Renduchintala, Dec. 7, at 11AM

Below is an overview of how to use the code files, and what each member contributed to the group project:

------------------- CODE FILES -------------------

There are several main files that were used to analyze our dataset and process it into the refined set that it is now. All of the computational and 
data anlysis work done for this project was done on files stored in the "Project_Planning" folder in our repo. Originally, this folder started off as a place to keep track of the updates we made each time we met and assigned roles to group members, but due to pure accident, ended up becoming the folder where all of our code files sat as well.

You will see the following code files in this folder. Here are their descriptions and how to use them:

UpdateNov19.md -- Written by Amrita Renduchintala -- NOT CODE -- purpose: updates on group project progress/trajectory from when we met to further discuss the project

* us_numcat.csv - Amrita Renduchintala - our final processed datafile, including our success column and the variables that we were able to menaingfully extract from the original data


* NumCat_DataAnalysis_Prelim.ipynb - Amrita Renduchintala -- This file takes in our final processed dataframe (us_numcat.csv) and plots a correlation heatmap of all of the counted categories against one another to reveal any initial potential relationships.

* USonly_initial_processing.ipynb - Everyone -- This file contains all of the code that was used to produce our final dataset (us_numcat.csv). It filters the data to US-only movies using masking, drops all rows with NaN values, and checks the catgegorical variables and maps two of them to numerical equivalents to be included in the final dataset (genre, rating). It also examines our preliminary logistic regression analysis of only the numerical variables so we can use it as a comparison point. 

* LogReg_numcat.ipynb - Amrita Renduchintala -- This file contains all of the code used to perform and analyze logistic regression on our final dataset. Includes code for train-test split, training the model, making predictions, and analyzing those predictions with a confusion matrix.

* PCA_numcat.ipynb - Amrita Renduchintala -- This file contains all of the code used to perform Principal Component Analysis on our final dataset. Includes code for encoding categorical variables, making sub-dataframes for feature analysis, running and initializing PCA models for each of the three analyses, graphing the first two PCs for each analysis, and extracting the loadings from each variable in the principal components into dataframes/arrays.

* Multiple_Regression.ipynb - Nolan Donovan -- This file contains all of the code used to perform our multiple regression analysis on our final dataset. Includes code for setting up the model and the model summary statistics. This is a copy of our USonly initial processing file, so it also includes the code from that file.


INSTRUCTIONS FOR RUNNING: There are no special instructions for running the code in any of these files. Everything is hard-coded, and the data necessary for data cleaning cells to run is all located within the same directory (Project_Planning). Simply click on "Run All Cells" in the top left main menu for any of the files to execute the code written.


------------------- CONTRIBUTIONS BY MEMBER  -------------------

* Amrita: logistic regression, PCA, methods/PCA/regression/overall formatting of slides, methods/results of write-up, this file, Nov.19 update, some of the initial data processing/categorical mapping

* Nolan: initial data processing (correlation heatmap of numerical variables), initial data cleanup, selected sections in slides, write-up, multiple regression analysis 

* Avneet: initial data processing/cleanup, selected sections in slides, write-up

If any of these are incorrect, my sincerest apologies - please reach out to the respective member to inquire more about everyone's contribution. There were several parts of the project that we did relatively independently, so this list may not be comprehensive enough to summarize what each member did.

------------------- A FEW NOTES TO KEEP IN MIND -------------------

* Our code will have few to no docstrings, unless AI was used to assist with code generation. This is because our project does not require the usage of object-oriented programming whatsoever (no classes were used), and we did not personally write any functions. All computational work could be achieved through the use of built-in functions or external libraries.

* Variable naming may be confusing at times. Usually, variable names should be fairly clear as to what they are referring to, but if they are ever not, please check the surrounding comments for context - some of this code was unfortunately written last-minute without sufficient time to account for readability and eloquence.

* Comments should be comprehensive and clearly guide understanding of what the code is doing, though our commenting and blocking styles are very different.

----

That is all. Please reach out to any of us at any time if something we have written or implemented is unclear:

Amrita Renduchintala - renduch2@msu.edu
Nolan Donovan - donov124@msu.edu
Avneet Pandher - pandhera@msu.edu

12/07/26, 11:25 AM --
