# Mirror18 DSH plugins

Plugin market index for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).

Add this to **DSH → Settings → Plugin market → Indexes**:

```
https://mirror18.github.io/dsh-plugins/index.json
```

## Plugins

| Package | About |
|---|---|
| [`dsh-bws`](https://github.com/Mirror18/dsh-bws) | Local encrypted credential vault — AES-256-GCM envelope encryption, git multi-remote sync, `bws_list` / `bws_run` / `bws_grant` agent tools. |

## Files

- `index.json` — the market index (format 1). Validated with
  `parseMarketIndex` from `@deepseek-ai/dsh-plugin-market-index`.
- `index.html` — a small landing page that reads `index.json`.

## Updating

`index.json` is generated from each plugin's `package.json`, `icon.svg`, and
`locale/*.json`, then edited by hand for the market-only fields
(`category`, `labels`, `homepage`). After publishing a new plugin version:

1. Add a `versions[]` entry with the exact version, `source: { "type": "npm" }`,
   the package's `engines.dsh`, and its real `publishTimestamp` (Unix seconds —
   DSH sorts by this, a placeholder of `0` sinks the entry to the bottom).
2. Validate it before committing:

   ```bash
   node --input-type=module -e "
     const { parseMarketIndex } = await import('@deepseek-ai/dsh-plugin-market-index')
     const fs = await import('node:fs')
     parseMarketIndex(JSON.parse(fs.readFileSync('index.json','utf8')),
       'https://mirror18.github.io/dsh-plugins/index.json')
     console.log('valid')"
   ```

Notes on the format worth remembering:

- Language keys must be **lowercase** (`zh-cn`, not `zh-CN`).
- Every localized text object must contain `en`.
- `metadata.category` and `metadata.labels` must reference ids declared in the
  document's `metadata.categories` / `metadata.labels`; an undeclared id matches
  no plugin.
- Icons may be a relative URL on the index origin, or an inline `data:` SVG no
  larger than 32 KiB decoded. This index inlines `dsh-bws`'s icon so the entry
  renders without a second request.
