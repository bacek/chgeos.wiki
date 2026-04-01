# Apache Sedona benchmark results

https://github.com/apache/sedona-spatialbench

# Testing machine

AMD Ryzen 3900x, 128GB of memory, my main desktop machine with crap load of stuff running. Not a scientific test by any means. 

# Results

Results are quite terrible. As expected.



| Query  |      min |      avg |      max |
|--------|----------|----------|----------|
| Q1     |    297ms |    329ms |    401ms |
| Q3     |    472ms |    508ms |    613ms |
| Q4     |  43789ms |  44705ms |  45475ms |
| Q5     |  85244ms |  85591ms |  85927ms |
| Q6     |  TIMEOUT |  TIMEOUT |  TIMEOUT |
| Q7     |   3945ms |   3969ms |   4003ms |
| Q8     |  TIMEOUT |  TIMEOUT |  TIMEOUT |
| Q9     |  46074ms |  46547ms |  47142ms |
| Q10    |     51ms |     53ms |     59ms |
| Q11    |  TIMEOUT |  TIMEOUT |  TIMEOUT |
| Q12    |  TIMEOUT |  TIMEOUT |  TIMEOUT |


Q2 is disabled, because it crashes Clickhouse.
q10 is failed actually.

