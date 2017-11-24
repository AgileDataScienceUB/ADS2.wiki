Each CSV dataset containing neighbourhood information has to contain at least three columns:

- district (FIRST COLUMN a two digit number between 01 and 10) 
- id (SECOND COLUMN two digit number that identify the neighbourhood (unique for each one) 01-73 ) 
- value (column with the values to be represented on the web application)

If one uses Pandas to save the files it's important to be careful and not save the pandas index for the rows (index=False), the first column SHOULD be district.

If the dataset contains temporal series, the column value will be a copy of the most recent values.

Datasets: 

