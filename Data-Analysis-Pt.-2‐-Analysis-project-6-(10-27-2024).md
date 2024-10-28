## Research Aim : 
Propose a classification of discontinued databases to better understand what happens to discontinued resources.

## Research questions: 

>1. How many discontinued databases had a long life span (more than 10 years), medium life span (10 to 5 years) or short life span (less than 5 years)?

**Calculated**: Using the 'lifespan' column in sheet 1 of the 2.Project6_Dataset, I used the Google Sheets 'countifs' function to find the number of databases with a life span of <5 years (short), 5-10 years (medium), and >10 years (long). 

Functions used: 

(<5 years): =COUNTIFS(dirty_databasetable!G2:G914;"<=5")

(5-10 years) =COUNTIFS(dirty_databasetable!G2:G914;">=5";dirty_databasetable!G2:G914;"<=10")

(>10 years): =COUNTIFS(dirty_databasetable!G2:G914;">=10")

**Results**: 291/913 databases had a short lifespan, 364/913 databases had a medium lifespan, and 310/913 databases had a long lifespan.

**Conclusions**: Most discontinued databases in the 2.Project6 dataset had a medium lifespan. This does not support the initial hypothesis that most discontinued databases have short lifespans.

>2. What are the most common error messages for databases discontinued more than 10 years ago, more than 5 years ago, or in the past 5 years?

**Calculated**: Given 40 common error messages, and using the Google Sheets 'countifs' function calculated the total number of databases, and period of time at which the databases were discontinued (>10 years, >5 years, <5 years). 

Functions used:

Number of databases with a specific error message: =countifs(dirty_databasetable!E$2:E$914;A2) <-- 'A2' adjusted as I went down the row..'A3', 'A4', etc.

Discontinued >10 years ago: =countifs(dirty_databasetable!E$2:E$914;'RQ2'!A2;dirty_databasetable!D$2:D$914;"<2014")

Discontinued >5 years ago: =countifs(dirty_databasetable!E$2:E$914;'RQ2'!A3;dirty_databasetable!D$2:D$914;">=2014";dirty_databasetable!D$2:D$914;"<=2019") 

Discontinued <5 years ago: =countifs(dirty_databasetable!E$2:E$914;'RQ2'!A2;dirty_databasetable!D$2:D$914;">2019")

**Results**: No matter the error message, most of the databases were discontinued >10 years ago (335/913), and the most common error message is 'Can't be reached' (466/913).

**Conclusions**: The most common error message among the discontinued databases in the dataset is 'Can't be reached', and a majority of discontinued databases were discontinued >10 years ago (>2014). This also does not support the initial hypothesis that the most common error message for the discontinued databases is '404 Not Found' or '404 Bad Request'.

>3. How many discontinued databases were very popular and had a high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), a low citation number (less than 10 citations), and no citations?

**Calculated**: Given the number of citations for each database. Calculated number of databases with no (0), low (<10), medium (>10, <100), and high (>100) number of citations. Used the Google Sheets 'countifs' function to find the data.

Functions used:

No citations: =countifs(dirty_databasetable!F2:F914;"0")

Low number of citations: =countifs(dirty_databasetable!F2:F914;">0";dirty_databasetable!F2:F914;"<=10")

Medium number of citations: =countifs(dirty_databasetable!F2:F914;">10";dirty_databasetable!F2:F914;"<=100")

High number of citations: =countifs(dirty_databasetable!F2:F914;">100")

**Results**: 56/913 databases had no citations, 88/913 had a low number of citations, 526/913 had a medium number of citations, and 243/913 had a high number of citations.

**Conclusions**: Results show that most discontinued databases were used and cited by the community a 'medium number' of times. These results also do not support my original hypothesis that most discontinued databases had little to no citations. 
