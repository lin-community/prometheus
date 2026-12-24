# prometheus

Zero-dependency Prometheus Text Exposition Format (`0.0.4`) metrics (`Counter`, `Gauge`, `Histogram`, `Summary`) and `std.http` exporter for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **All Four Core Prometheus Metric Types**:
  - **`Counter`**: Monotonically increasing counters (`Inc`, `Add`, `Get`, `IncWith`, `AddWith`, `GetWith`, `WithLabels`) rejecting negative deltas and `NaN`.
  - **`Gauge`**: Arbitrary up-and-down gauges (`Set`, `Inc`, `Dec`, `Add`, `Sub`, `Get`, `*With`, `WithLabels`) supporting finite values as well as `+Inf`, `-Inf`, and `NaN`.
  - **`Histogram`**: Cumulative histograms (`DefaultBuckets`, `LinearBuckets`, `ExponentialBuckets`, `Observe`, `ObserveWith`, `WithLabels`) with sorted deduplicated finite bounds, automatic `le="+Inf"` bucket, `_sum`, and `_count`.
  - **`Summary`**: Configurable quantile objectives (`DefaultQuantiles`, `Observe`, `ObserveWith`, `Quantile`, `WithLabels`) emitting `{...,quantile="..."}`, `_sum`, and `_count`. Retains at most `DEFAULT_SUMMARY_MAX_SAMPLES` (10,000) numeric samples per series via O(1) reservoir sampling driven by a SplitMix64 PRNG and an unbiased index bound (`NewWithMaxSamples` configures the cap); sorted views are cached lazily and rebuilt only after new observations, so overwrite cost is O(1) and scrape-time rendering/quantile queries stay bounded.
- **Strict Prometheus Data Model Validation & Escaping**:
  - `ValidateMetricName` (`[a-zA-Z_:][a-zA-Z0-9_:]*`) and `ValidateLabelName` (`[a-zA-Z_][a-zA-Z0-9_]*`, rejecting reserved `__` prefixes and `le` / `quantile` collisions on `Histogram` / `Summary`).
  - `EscapeLabelValue` (`\` -> `\\`, `"` -> `\"`, `\n` -> `\n`), `EscapeHelp` (`\` -> `\\`, `\n` -> `\n`), and spec-compliant `FormatFloat` (`+Inf`, `-Inf`, `NaN`).
- **Low-Allocation Hot Path**:
  - `Counter` / `Gauge` / `Histogram` / `Summary` expose reusable `Labeled*` handles via `WithLabels` so hot-path updates skip label validation, sorting, and series-key encoding.
  - `LabelSet.New(labels)` pre-validates label names and caches canonical pairs + the injective series key for reuse through `*WithSet` / `WithLabelSet` methods (`AddWithSet`, `IncWithSet`, `GetWithSet`, `SetWithSet`, `ObserveWithSet`, `QuantileWithSet`, ...).
- **Deterministic Canonical Exposition**:
  - `Registry` supports optional `namespace` prefixing and constant default labels (`WithNamespace`, `WithConstLabels`, `WithOptions`), rejects conflicting metric types or bucket/quantile definitions under the same name, and renders metric families, series, and label keys in deterministic lexicographical order with trailing `\n`.
- **Bounded Series Cardinality & Cleanup**:
  - Every `Counter`, `Gauge`, `Histogram`, and `Summary` caps distinct series at `DEFAULT_MAX_SERIES` (10,000) by default; configure with `WithMaxSeries(n)` or `NewWithMaxSeries(...)`. Once the cap is reached, Result-returning APIs return `PromError` with kind `.LimitExceeded` and Unit-returning APIs safely reject new series while existing series keep updating.
  - `DeleteLabelValues(labels)` / `DeleteLabelValuesSet(labelSet)` remove a series, reclaim its cardinality slot, and exclude it from subsequent renders; `SeriesCount()` and `MaxSeries()` expose current cardinality state.
- **Concurrency-Safe `std.http` Integration**:
  - `Registry`, `Counter`, `Gauge`, `Histogram`, and `Summary` are `Mutex`-backed value handles that can be safely captured and updated across concurrent `http.Server.Serve` tasks.
  - Built-in `CONTENT_TYPE` (`text/plain; version=0.0.4; charset=utf-8`), `Response()`, `HandleMetrics(req)` (`200 OK` for `GET`/`HEAD`, `405 Method Not Allowed` with `Allow: GET, HEAD` otherwise), and `Handler()`.

## Benchmarks

```bash
lin bench --samples 5 --time 200ms
```

Covers the labeled handle hot path (`WithLabels`), raw `*With`, `LabelSet` (`*WithSet`), capped `Summary` observe + render, and full `Registry.Render` with const labels and multiple metric families.

## Installation

```toml
[dependencies]
"lin-community/prometheus" = "0.2.0"
```

```bash
lin fetch
```

## Usage

```lin
import prometheus
import std.http
import std.net

fun SetupMetrics() -> struct(prometheus.Registry, prometheus.Counter, prometheus.Gauge, prometheus.Histogram, prometheus.Summary) ! prometheus.PromError {
	let reg = try prometheus.Registry.WithOptions("myapp", ["env": "prod"])
	let requests = try reg.Counter("http_requests_total", "Total HTTP requests handled.")
	let inFlight = try reg.Gauge("http_in_flight_requests", "Current in-flight HTTP requests.")
	let latency = try reg.DefaultHistogram("http_request_duration_seconds", "HTTP request latency in seconds.")
	let payload = try reg.Summary("http_response_size_bytes", "HTTP response payload size in bytes.", [0.5, 0.9, 0.99])
	.Ok(.(reg, requests, inFlight, latency, payload))
}

pub fun Main() -> I64 {
	let .(reg, requests, inFlight, latency, payload) = match SetupMetrics() {
		.Ok(bundle) => bundle
		.Err(err) => {
			Println("metrics setup error: " + err.ToString())
			return 1
		}
	}

	// Serve application routes alongside the /metrics scrape endpoint on 127.0.0.1:9090
	let addr = net.SocketAddr.New(net.IpAddr.LocalhostV4(), 9090u16)
	var srv = match http.Server.Bind(addr, http.ServerOptions{}) {
		.Ok(s) => s
		.Err(err) => {
			Println("bind error: " + err.ToString())
			return 1
		}
	}
	defer { srv.Close() }

	let res = srv.Serve((req: http.Request) => {
		if req.path == "/metrics" {
			return reg.HandleMetrics(req)
		}

		inFlight.Inc()
		defer { inFlight.Dec() }

		let body = "hello from lin\n"
		_ = requests.IncWith(["method": req.method, "path": req.path, "status": "200"])
		_ = latency.ObserveWith(["path": req.path], 0.012)
		payload.Observe(body.Len() as F64)
		http.Response.Ok(body)
	})

	match res {
		.Ok(_) => 0
		.Err(err) => {
			Println("server error: " + err.ToString())
			1
		}
	}
}
```

## Structured Errors (`0.2.0`)

All fallible APIs return `PromError` (`kind: PromErrorKind`, `message: String`) instead of bare `String`.
`PromErrorKind` implements `Eq` and `ToString` with variants:
`InvalidInput`, `InvalidConfig`, `LimitExceeded`, `Conflict`, and `Internal`.
`PromError` implements `Eq` and `ToString` (`"<kind>: <message>"`).

## Known Limitations

- **Label cardinality**: each metric family bounds distinct series to `DEFAULT_MAX_SERIES` (10,000) by default (shared by labeled and unlabeled series). Configure the cap with `WithMaxSeries` / `NewWithMaxSeries` and reclaim slots with `DeleteLabelValues` / `DeleteLabelValuesSet`; updates that would create a new series beyond the cap are rejected with `PromErrorKind.LimitExceeded` (Result APIs) or safely ignored (Unit APIs).

## License

Apache-2.0
