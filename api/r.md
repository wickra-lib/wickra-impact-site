# R

The R package links the C ABI. Build an impact backtest with `wkimpact_new`, then
drive it with `wkimpact_command`.

```r
install.packages("wickraimpact", repos = "https://wickra-lib.r-universe.dev")
```

```r
library(wickraimpact)

spec <- '{"strategy":{"spec_version":1,"symbol":"IMPACT","timeframe":"1h","indicators":{},
            "entry":{"ge":[{"price":"close"},0]},"exit":{"in_position":true},
            "sizing":{"type":"fixed_qty","qty":10.0},
            "execution":{"order_type":"market","fill_timing":"next_open"}},
          "book_model":{"kind":"orderbook_walk"}}'
impact <- wkimpact_new(spec)

# Two candles and a book for each; the order meets the second one.
data <- '{"candles":[{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":1000},
                     {"time":3600,"open":100,"high":103,"low":100,"close":102,"volume":1000}],
          "books":[{"bids":[{"price":99.9,"size":100}],"asks":[{"price":100.1,"size":100}]},
                   {"bids":[{"price":99.9,"size":100}],
                    "asks":[{"price":100.1,"size":3},{"price":100.3,"size":3},{"price":100.8,"size":4}]}]}'
report <- wkimpact_command(impact, paste0('{"cmd":"run","data":', data, '}'))
cat(report)
```

## More

- [wickra-lib.r-universe.dev](https://wickra-lib.r-universe.dev)
- [Source & examples](https://github.com/wickra-lib/wickra-impact/tree/main/examples/r)
