# Ideal qualifying lap

How much time separates the fastest valid lap from the best combination of sectors?

Use one car and one session. Set valid to 1 for a usable lap. All three sectors are in milliseconds. Ties go to the earliest lap. The theoretical combination assumes compatible sector exits and entries.

## Try it

Use Python 3.10 or later. All calculations run locally with the standard library.

```sh
python ideal_lap.py
python ideal_lap.py example.csv
python -m unittest -v
```

Copy [example.csv](example.csv) to try another scenario. Pass its path as the first argument.
The parser accepts UTF-8 CSV, ignores extra named columns and rejects duplicate headers,
missing measurements and non-finite numbers. Input errors go to stderr with exit code 2.

## Input

| Column | Accepted values |
| --- | --- |
| `lap` | integer starting at 1 |
| `s1_ms` | positive number |
| `s2_ms` | positive number |
| `s3_ms` | positive number |
| `valid` | 0 or 1 |

## Example result

```json
{
  "fastest_lap": 2,
  "actual_ms": 85000.0,
  "ideal_ms": 84800.0,
  "potential_ms": 200.0,
  "sector_laps": [
    2,
    4,
    2
  ]
}
```

The example uses synthetic data. This independent F1 engineering exercise makes no claim about an actual team or race.
