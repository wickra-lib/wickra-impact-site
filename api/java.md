# Java

The Java binding calls the C ABI through the Foreign Function & Memory API, so it
needs JDK 22 or later. Construct an `Impact` from a
JSON spec and drive it with `command(json) -> json`.

```xml
<!-- Maven Central -->
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-impact</artifactId>
  <version>0.2.3</version>
</dependency>
```

```java
import org.wickra.impact.Impact;

String spec = """
    {"strategy":{"spec_version":1,"symbol":"IMPACT","timeframe":"1h","indicators":{},
       "entry":{"ge":[{"price":"close"},0]},"exit":{"in_position":true},
       "sizing":{"type":"fixed_qty","qty":10.0},
       "execution":{"order_type":"market","fill_timing":"next_open"}},
     "book_model":{"kind":"orderbook_walk"}}""";

// Two candles and a book for each; the order meets the second one.
String run = """
    {"cmd":"run","data":{
      "candles":[{"time":0,"open":100,"high":100,"low":100,"close":100,"volume":1000},
                 {"time":3600,"open":100,"high":103,"low":100,"close":102,"volume":1000}],
      "books":[{"bids":[{"price":99.9,"size":100}],"asks":[{"price":100.1,"size":100}]},
               {"bids":[{"price":99.9,"size":100}],
                "asks":[{"price":100.1,"size":3},{"price":100.3,"size":3},{"price":100.8,"size":4}]}]}}""";

try (Impact impact = new Impact(spec)) {
    String report = impact.command(run);
    System.out.println(report);   // ... "avg_slippage_bps":44.0 ...
}
```

## More

- [central.sonatype.com/artifact/org.wickra/wickra-impact](https://central.sonatype.com/artifact/org.wickra/wickra-impact)
- [Source & examples](https://github.com/wickra-lib/wickra-impact/tree/main/examples/java)
