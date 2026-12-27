# VisiCore - Dynatrace Metrics

## About this Pack

Collects metrics from the Dynatrace Metrics API v2 and turns every data point into one metric, one event, or both.

The Collectors are **templates**. Clone one for each set of metrics you want, and change only the clone. Each Collector
remembers where its last run ended, so no point is collected twice.

## Deployment

The oldest Cribl version that works is `minLogStreamVersion` in `package.json`. Use 4.21.2 if you can: it handles metrics with thousands of series several times
faster, and it fixes a bug that made a Destination's persistent queue send some events twice.

1. In Cribl, open **Processing > Packs** and add the Pack.
2. In the Pack, open **Knowledge > Variables** and set the three connection variables below.
3. Commit and deploy.

| Variable | Classic or personal token | Platform token |
| --- | --- | --- |
| `vct_dynatrace_url` | `https://{env}.live.dynatrace.com/api/v2` | `https://{env}.apps.dynatrace.com/platform/classic/environment-api/v2` |
| `vct_dynatrace_auth_scheme` | `Api-Token` | `Bearer` |
| `vct_dynatrace_token` | A token with the `metrics.read` scope | A token with the `environment-api:metrics:read` scope |

Keep the token in the variable. Cribl encrypts it there.

### Send the data to your Destination

1. In your Worker Group, open **Routing > Data Routes** and select **Add Route**.
2. Set these fields, then drag the Route above the `default` Route:

   | Field | Value |
   | --- | --- |
   | Filter | `__srcPack=='vct-visicore-stream-dynatrace-metrics-v2-io'` |
   | Pipeline | `passthru` |
   | Destination | Yours |

3. In the Destination, turn on a [persistent queue][queue] and set its **Mode** to **Always On**. It keeps the data
   while the Destination is down.

### Pick a Collector to clone

| Collector | Gives you | Use it for |
| --- | --- | --- |
| `vct_in_dynatrace_metrics_series` | Every one-minute point | Most cases |
| `vct_in_dynatrace_metrics_single` | One value per 5 minutes, worked out by Dynatrace | Less data, or metrics you only trend |
| `vct_in_dynatrace_metrics_split` | Every one-minute point, with one request per metric | See [Split by metric](#split-by-metric) |

### Clone it

1. In the Pack, open **Sources > Collectors > REST**, open the Collector and select **Clone Collector**.
2. Give the clone its own name. A clone starts with no memory of earlier runs.
3. Choose its metrics. For one set, change `vct_dynatrace_selector`. For several sets, edit the **Discover result** of
   the clone. Each item is one request, with its own memory:

   ```json
   {
     "items": [
       { "id": "hosts", "selector": "builtin:host.cpu.usage:avg,builtin:host.mem.usage:avg" },
       { "id": "services", "selector": "builtin:service.response.time:splitBy(\"dt.entity.service\"):avg" }
     ]
   }
   ```

4. Do a **Preview** run, turn on the schedule, then commit and deploy.

Dynatrace accepts up to 10 metrics in one selector. When you change what an item collects, give it a new `id`. The old
`id` still remembers its last run, so the new metrics would start from there.

## Usage

### Pick metrics or events

Set `vct_dynatrace_output` to `metrics` (the default), `events` or `both`.

| Output | One point looks like |
| --- | --- |
| `metrics` | A gauge named `builtin.host.cpu.usage.avg`, with Dynatrace's own dimensions |
| `events` | An event with `metric`, `value`, and one field per dimension |

- The name keeps the aggregation, so `:avg` and `:max` of one metric stay separate.
- `null` values are dropped. Dynatrace sends them for minutes with no data.
- A dimension called `host`, `index`, `source`, `sourcetype`, `metric` or `value` gets the prefix `dt_`.
- A `null` dimension, the rest of a split, becomes `other`.
- Each value already covers its own minute or interval. Chart it as it is, without `rate()` or `increase()`.

### If you use Splunk

Splunk stores data in an `index` and labels it with a `sourcetype`. The Pack leaves both out by default. To add them,
set `vct_enable_splunk_fields` to `true`. The `sourcetype` is then the same as the `datatype`.

| Variable | Default | Kind of index |
| --- | --- | --- |
| `vct_index_dynatrace_metrics` | `metrics` | A metrics index |
| `vct_index_dynatrace_metrics_events` | `main` | An events index |

### Use your own datatype

The Pack's Route follows `datatype`. To use your own name, change `vct_datatype_dynatrace_metrics`.

## How it avoids duplicates and gaps

- Every run reads one window of whole minutes. The next window starts exactly where the last one ended.
- The window ends 5 minutes behind the clock, so that late points have time to arrive.
- A Dynatrace timestamp marks the **end** of its minute. The point stamped 10:05:00 covers 10:04:00 up to, but not
  including, 10:05:00. The run that ends at 10:05 takes it, and the next run starts at 10:05:00.
- If a run fails, its window stays open and the next run collects it too. Other items and metrics carry on.
- After a long outage, one run goes back at most 24 hours. Change this with `vct_dynatrace_max_catchup_seconds`.

A point is missed in only two cases: Dynatrace received it more than 5 minutes late, or an outage lasted longer than the
limit above.

**Keep these settings on every clone:**

| Setting | Value | Why |
| --- | --- | --- |
| Max concurrent runs | `1` | Two runs at once would read the same starting point |
| Skippable | On | A run that is still going is not started again |
| Resume missed runs | Off | The next run covers the gap. Replayed runs can start before the last window is saved |
| Disable time filter | On | The Pipeline applies the exact window |

To collect less often, change the cron schedule and *Earliest* together. *Earliest* is the interval plus 5 minutes: for
every 15 minutes, use `*/15 * * * *` and `-20m@m`. A run must finish before the next one starts.

## Split by metric

`vct_in_dynatrace_metrics_split` first asks Dynatrace which metrics match `vct_dynatrace_discover_selector`, then sends
one request for each. It uses each metric's default aggregation.

You pay for that in requests. For 200 metrics with 50 series and 5 points each:

| | Series, 10 metrics per request | Split |
| --- | --- | --- |
| API requests per run | 20 | 200, plus the metric list |
| Events before the Pipeline | 200 | 10,000 |
| Points delivered | 50,000 | 50,000 |
| Points in the largest event | 250 | 5 |
| Metrics affected by one failed request | Up to 10 | 1 |

Use it when you do not know the metric names in advance, when one metric has a very large number of series, or when one
bad metric must not hold back the others. Otherwise use `series`. Start with a narrow selector: `builtin:*` can match
thousands of metrics and use up your Dynatrace request limit.

## Sample events

The sample holds 80 events from the public Dynatrace Playground: 30 from the `series` Collector, 20 from `single` and
30 from `split`. Open it in the Pipeline's Preview to see what the Pack does.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.2.4 - 2026-12-27

- Initial release
- Collects metrics from the Dynatrace Metrics API v2 every 5 minutes, and picks up where the last run ended
- Three Collectors: `series` for every point, `single` for one value per interval, `split` for one request per metric
- Sends each point as a metric, an event or both
- Adds the Splunk `sourcetype` and `index` if you turn that on

## Authors

- Jacob Evans - VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in the [Pack's repository][repository].

## License

This Pack uses the following license: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

[queue]: https://docs.cribl.io/stream/persistent-queues-destinations/
[repository]: https://github.com/vct-cribl/vct-visicore-stream-dynatrace-metrics-v2-io
[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
