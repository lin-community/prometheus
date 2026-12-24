# prometheus

纯 Lin（`[pure]`）、零依赖、零 `unsafe` 的 Prometheus 指标库（Counter / Gauge / Histogram / Summary / Registry / 文本暴露端点）。

## 特性

- **零外部依赖、零 `unsafe`、零 FFI、全文件 `<= 550L`**（按语义拆分为 `prometheus` / `error` / `labels` / `const_labels` / `counter` / `gauge` / `histogram` / `summary` / `registry`）。
- **结构化错误（`0.2.0`）**：所有可失败公开 API 返回 `! PromError`（`kind: PromErrorKind`，`message: String`），涵盖 `InvalidInput` / `InvalidConfig` / `LimitExceeded` / `Conflict` / `Internal`，均实现 `Eq` 与 `ToString`。

## 安装与验证

```bash
lin add lin-community/prometheus
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
