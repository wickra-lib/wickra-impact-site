# Python

The Python package is a native extension over the Rust core. Construct an `Impact` from a
JSON spec and drive it with `command(json) -> json`.

```bash
pip install wickra-impact
```

```python
import json
from wickra_impact import Impact

spec = json.dumps({
    "strategy": {
        "spec_version": 1, "symbol": "IMPACT", "timeframe": "1h", "indicators": {},
        "entry": {"ge": [{"price": "close"}, 0]}, "exit": {"in_position": True},
        "sizing": {"type": "fixed_qty", "qty": 10.0},
        "execution": {"order_type": "market", "fill_timing": "next_open"},
    },
    "book_model": {"kind": "orderbook_walk"}, "participation_cap": 1.0, "latency_ms": 0,
})

impact = Impact(spec)
data = {
    "candles": [
        {"time": 0, "open": 100, "high": 100, "low": 100, "close": 100, "volume": 1000},
        {"time": 3600, "open": 100, "high": 103, "low": 100, "close": 102, "volume": 1000},
    ],
    "books": [  # one per candle; the order meets the second
        {"bids": [{"price": 99.9, "size": 100}], "asks": [{"price": 100.1, "size": 100}]},
        {"bids": [{"price": 99.9, "size": 100}],
         "asks": [{"price": 100.1, "size": 3}, {"price": 100.3, "size": 3}, {"price": 100.8, "size": 4}]},
    ],
}
report = json.loads(impact.command(json.dumps({"cmd": "run", "data": data})))
print(report["impact_stats"]["avg_slippage_bps"])  # 44.0
```

## More

- [pypi.org/project/wickra-impact](https://pypi.org/project/wickra-impact/)
- [Source & examples](https://github.com/wickra-lib/wickra-impact/tree/main/examples/python)
