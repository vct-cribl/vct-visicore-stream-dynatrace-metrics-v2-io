# VisiCore - Dynatrace Metrics

## About this Pack

Collects metrics from the Dynatrace Metrics API v2 and turns every data point into one metric or event.

Version 0.1.0 is the starting point: the Route, an empty Pipeline and sample events. It has no Collector yet.

## Installation

You need Cribl Stream 4.21.0 or later.

1. In Cribl, open **Processing > Packs** and add the Pack.
2. Commit and deploy.

## Usage

The Pack's Route follows `datatype`. To use your own name, change `vct_datatype_dynatrace_metrics` under
**Knowledge > Variables**.

### If you use Splunk

Splunk stores events in an `index` and labels them with a `sourcetype`. The Pack leaves both out by default. To add
them, set `vct_enable_splunk_fields` to `true`. The `sourcetype` is then the same as the `datatype`. The index is
`main` by default; change it with `vct_index_dynatrace_metrics`.

## Sample events

The samples are made up. They follow the response format in the [Dynatrace documentation][api], as events look after
the Event Breaker: one event for each metric in `result[]`.

| Sample | Shows |
| --- | --- |
| `vct_dynatrace_metrics` | 12 runs of 10 metrics, with a point for every minute |
| `vct_dynatrace_metrics_single` | 2 runs of 10 metrics, with one point for each run |
| `vct_dynatrace_metrics_edge_cases` | Empty and `null` data, awkward or missing dimensions, and points outside the window |

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.1.0 - 2026-12-23

- Initial release

## Authors

- VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in this repository.

## License

This Pack uses the following license: [Apache 2.0](LICENSE).

[api]: https://docs.dynatrace.com/docs/dynatrace-api/environment-api/metric-v2/get-data-points
[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
