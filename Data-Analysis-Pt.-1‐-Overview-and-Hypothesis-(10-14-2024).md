# Project 6. Types of discontinued databases

## Research Aim: 
Propose a classification of discontinued databases to better understand what happens to discontinued resources.

## Research questions:

1. How many discontinued databases had a long life span (more than 10 years), medium life span (5 to 10 years), or short life span (less than 5 years)

**Hypothesis**: Most databases have short life spans, especially with advancing technology that accelerates the pace at which researchers/scientists can obtain new findings.

**Methods**: Publication date of resource and last date of availability. 

**Potential visualizations** : Line plot; will show frequency of values/lifespans

2. What are the most common error messages for databases discontinued more than 10 years ago, more than 5 years ago, or in the past 5 years?

**Hypothesis**: The most common error message for discontinued databases has remained the same over time, as the '404 Not Found' or '400 Bad Request ' error messages.

**Methods**: Discontinued database error messages.

**Potential visualizations**: Table or line plot to display the frequency of common error messages to prove hypothesis

3. How many discontinued databases were very popular and had a high number of citations (more than 100 citations), a medium range number of citations (10 to 100 citations), a low citation number (less than 10 citations), and no citations?

**Hypothesis**: Most discontinued datasets were not very popular, and had little to no citations.

**Methods**: Distribution of databases number of citations.

**Potential visualizations**: Box plots/Histogram to show the distribution of the number of citations. Can measure two variables this way (popularity and number of citations)

## Dataset Description:

- 914 entries (1 entry per database in the DB_JL dataset)
- Databases never available online were excluded from the dataset.

## Variables included:
- db_id: Unique identifier for the database in the JL_DB dataset
- resource_name: Name of the database
- first_publication: Date of the first article publication of the database
- last_accessible_year: Last time the database was accessible to the public
- unavailable_message: Error message that comes up when attempting to access an unavailable database
- total_citations: Total number of citations of the article(s) describing the database
- Lifespan: The amount of time a database was available online
