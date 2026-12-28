# Rust

The native crate. Run an impact-aware backtest with `run`, or drive an `Impact`
handle with the JSON command protocol every other binding uses.

```bash
cargo add wickra-impact-core serde_json
```

```rust
use wickra_impact_core::{run, ImpactSpec, RunData};

let spec = ImpactSpec::from_json(SPEC).expect("valid spec");
// DATA: {"candles": [...], "books": [...]} with one book for each candle
let data: RunData = serde_json::from_str(DATA).expect("valid data");

let report = run(&data, &spec).expect("run");
println!("{:?}", report.impact_stats);
```

## More

- [crates.io/crates/wickra-impact](https://crates.io/crates/wickra-impact) - [docs.rs](https://docs.rs/wickra-impact)
- [Source & examples](https://github.com/wickra-lib/wickra-impact/tree/main/examples/rust)
- [ImpactSpec & book model](https://github.com/wickra-lib/wickra-impact/blob/main/docs/IMPACT_MODELS.md)
