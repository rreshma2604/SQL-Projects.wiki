Welcome to the SQL-Projects wiki!

# Occupation SQL problem
In this code, I have created and categorized all the names under occupation and calculated the number to create a pivot table 
code:
********************************************************************
 `SELECT`
      `CASE WHEN OCCUPATION = 'Doctor' THEN NAME END AS DNAMES,`
      `CASE WHEN OCCUPATION = 'Professor' THEN NAME END AS PNAMES,`
      `CASE WHEN OCCUPATION = 'Singer' THEN NAME END AS SNAMES,`
      `CASE WHEN OCCUPATION = 'Actor' THEN NAME END AS ANAMES,`
      `CASE`
        `WHEN OCCUPATION = 'Doctor' THEN (@doctor := @doctor + 1)`
        `WHEN OCCUPATION = 'Professor' THEN (@professor := @professor + 1)`
        `WHEN OCCUPATION = 'Singer' THEN (@singer := @singer + 1)`
        `WHEN OCCUPATION = 'Actor' THEN (@Actor := @Actor + 1)`
      `END AS nrow`
    `FROM OCCUPATIONS`
    `ORDER BY NAME`
************************************************************************************************
output of this query will give 
======================
`Aamina NULL NULL NULL NULL`
`NULL Ashley NULL NULL NULL`
`NULL Belvet NULL NULL NULL`
`NULL Britney NULL NULL NULL`
`NULL NULL Christeen NULL NULL`
`NULL NULL NULL Eve NULL`
`NULL NULL Jane NULL NULL`
`NULL NULL NULL Jennifer NULL`
`NULL NULL Jenny NULL NULL`
`Julia NULL NULL NULL NULL`
`NULL NULL NULL Ketty NULL`
`NULL NULL Kristeen NULL NULL`
`NULL Maria NULL NULL NULL`
`NULL Meera NULL NULL NULL`
`NULL Naomi NULL NULL NULL`
`Priya NULL NULL NULL NULL`
`NULL Priyanka NULL NULL NULL`
`NULL NULL NULL Samantha NULL`

now using this output as a table the max value is determined 
eg max (NULL NULL NULL Samantha NULL) will return value Samantha