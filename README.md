# AI API price history

List prices for 322 AI models, plus every price change we have seen since 2026-12-09. Updated daily from checks every six hours.

- **[data/price-history.csv](data/price-history.csv)**: one row when we first saw a model, then one row for each change in its input or output price.
- **[data/prices.csv](data/prices.csv)**: current input, output, cache and batch prices, with context windows.

Prices are in US dollars per million tokens and come from the [OpenRouter models API](https://openrouter.ai/docs/api-reference/list-available-models). Charts and a breakdown by lab: [How often do AI API prices change?](https://aiwarroom.online/price-changes/)

## What changed

283 of 343 tracked models have kept their first price. The latest change was on 2026-12-31. These models moved most often:

| Model | ID | Changes |
|---|---|---|
| DeepSeek V4 Pro 0423 | `deepseek/deepseek-v4-pro` | 50 |
| MiniMax M3.1 Flash | `minimax/minimax-m3.1-flash` | 43 |
| Gemma 4 26B A4B  | `google/gemma-4-26b-a4b-it` | 33 |
| Qwen3.5-9B | `qwen/qwen3.5-9b` | 31 |
| Qwen3.6 35B A3B | `qwen/qwen3.6-35b-a3b` | 30 |
| DeepSeek V4.1 Flash 1214 | `deepseek/deepseek-v4.1-flash-1214` | 28 |
| DeepSeek V4 Pro 0813 | `deepseek/deepseek-v4-pro-0813` | 22 |
| DeepSeek V4.1 Flash 1017 | `deepseek/deepseek-v4.1-flash-1017` | 18 |
| Gemma 4 31B | `google/gemma-4-31b-it` | 17 |
| DeepSeek V4.1 Flash | `deepseek/deepseek-v4.1-flash` | 13 |

Prices move for at least three reasons, and one row alone does not tell you which:

- **The lab changed its price.** This is rare for closed models.
- **OpenRouter lists a different host.** Several hosts can sell the same open-weight model.
- **The clock.** DeepSeek [charges double](https://api-docs.deepseek.com/quick_start/pricing) from 01:00 to 04:00 and from 06:00 to 10:00 UTC on weekdays, except Chinese public holidays. MiniMax M3.1 Flash has listed at half price from 15:00 to 01:00 UTC. Our six-hourly checks record each switch.

## Use it

```python
import pandas as pd
url = "https://raw.githubusercontent.com/meridianmindx/ai-api-price-history/main/data/price-history.csv"
history = pd.read_csv(url, parse_dates=["datetime_utc"])
print(history.groupby("id").size().sub(1).sort_values(ascending=False).head(10))
```

For live prices inside Claude, Cursor or another MCP client, use the [aiwarroom-mcp](https://github.com/meridianmindx/aiwarroom-mcp) server. To estimate what a coding session costs, use the [agent cost calculator](https://aiwarroom.online/calculators/agent-session-cost/).

## Columns in price-history.csv

| Column | Meaning |
|---|---|
| `datetime_utc` | When we first saw this price |
| `id` | OpenRouter model id, `provider/model` |
| `input_usd_per_1m` | Input price per million tokens |
| `output_usd_per_1m` | Output price per million tokens |

## Licence

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "AI War Room" with a link to https://aiwarroom.online. Providers change prices without notice, so check their own pricing page before you commit budget.
