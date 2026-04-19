## SF1 results



| Query | chgeos avg | DuckDB v1.5.2 | Sedona  |  vs DuckDB  |  vs Sedona  |
|-------|------------|---------------|---------|-------------|-------------|
| Q1    | 124ms      | 150ms         | 360ms   | 1.2× faster | 2.9× faster |
| Q2    | 85ms       | 200ms         | 420ms   | 2.4× faster | 4.9× faster |
| Q3    | 122ms      | 130ms         | 430ms   | comparable  | 3.5× faster |
| Q4    | 598ms      | 410ms         | 590ms   | 1.5× slower | comparable  |
| Q5    | 1617ms     | 730ms         | 1630ms  | 2.2× slower | comparable  |
| Q6    | 290ms      | 410ms         | 540ms   | 1.4× faster | 1.9× faster |
| Q7    | 4788ms     | 3740ms        | 1590ms  | 1.3× slower | 3.0× slower |
| Q8    | 176ms      | 430ms         | 400ms   | 2.4× faster | 2.3× faster |
| Q9    | 654ms      | 30ms          | 290ms   | 22× slower  | 2.3× slower |
| Q10   | 8363ms     | TIMEOUT       | 4630ms  | wins        | 1.8× slower |
| Q11   | 15810ms    | TIMEOUT       | 7620ms  | wins        | 2.1× slower |
| Q12   | 25904ms    | TIMEOUT       | 15700ms | wins        | 1.6× slower |


Notable change from the earlier DuckDB run: Q4 is now 410ms (was 570ms), making chgeos 1.5× slower there instead of tied.