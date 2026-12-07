# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.08 | 1.00 | 946 | 15707 | live |
| base-tool-few | tool | few | 0.28 | 0.25 | 1.00 | 1916 | 13883 | live |
| base-sql-few | sql | few | 0.25 | 0.17 | 0.69 | 471 | 2018 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.97 | 1.00 | 1055 | 3420 | live |
| adapted-sql-few | sql | few | 0.31 | 0.20 | 0.90 | 471 | 1679 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.25,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13883,
  "adapted": 3420
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.2,
  "delta": 0.0333
 }
}
```
