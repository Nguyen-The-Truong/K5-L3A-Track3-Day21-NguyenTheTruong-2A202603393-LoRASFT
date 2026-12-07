# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.12 | 0.10 | 1.00 | 947 | 14419 | live |
| base-tool-few | tool | few | 0.29 | 0.27 | 1.00 | 1918 | 13744 | live |
| base-sql-few | sql | few | 0.22 | 0.10 | 0.64 | 471 | 2265 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.97 | 1.00 | 1053 | 3408 | live |
| adapted-sql-few | sql | few | 0.43 | 0.40 | 0.97 | 471 | 1188 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13744,
  "adapted": 3408
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.4,
  "delta": 0.3
 }
}
```
