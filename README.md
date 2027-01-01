# blood-http-cache

Pure-Blood web & HTTP infrastructure monorepo targeting Blood `0.0.30`.

Provides RFC 9111 HTTP caching (in-memory and persistent `bsqlite` + BLAKE3 blob disk cache), WHATWG `URLPattern` routing/matching, and WHATWG Encoding Standard charset sniffing & decoding.

## Packages

| Package | Path | Caps | Runtime Deps | Description |
|---|---|---|---|---|
| `http_cache` | `pkg/http_cache` | `[]` | None | Pure-Blood RFC 9111 HTTP cache: `CacheControl`, `Vary`, weak/strong `ETag`, `ConditionalHeaders`, `304 Not Modified` merge, RFC 5861 `stale-while-revalidate`, RFC 8246 `immutable`, and IMF-fixdate / RFC 850 / asctime HTTP date parsing. |
| `http_cache_disk` | `pkg/http_cache_disk` | `[.Clock, .Fs, .Random, .Stdio]` | `http_cache`, `bsqlite`, `cache` | Persistent RFC 9111 `DiskHttpCache` with linear handle management, SQLite metadata index, inline small bodies + content-addressed BLAKE3 disk blobs, weighted RAM hot cache, LRU byte-budget eviction, SWR, and `304` revalidation. |
| `url_pattern` | `pkg/url_pattern` | `[]` | None | Pure-Blood WHATWG `URLPattern` compiler and matcher built over `std.url.Url`, supporting named groups, custom regex groups, optional/repeating modifiers (`?`, `+`, `*`), wildcards, escapes, `UrlPatternInit`, and base URL resolution. |
| `web_charset` | `pkg/web_charset` | `[]` | None | Pure-Blood WHATWG Encoding Standard charset label resolution, UTF-8/UTF-16 BOM detection, HTML `<meta charset>` / `http-equiv` prescanning, and SIMD-accelerated Windows-1252, ISO-8859-15, and UTF-16LE/BE decoders. |
| `web_encoding` | `pkg/web_encoding` | `[]` | None | Pure-Blood WHATWG Encoding Standard label tables, streaming decoders (`utf-8`, `utf-16le`/`be`, single-byte encodings, `big5`, `shift_jis`, `iso-2022-jp`, `gb18030`/`gbk`), and legacy URL query percent-encoders. |

## Usage

Add the desired package from this repository in your `package.blood`:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    deps: [
        Dep { name: "http_cache", source: .Git { url: "https://github.com/adonm/blood-http-cache", path: "pkg/http_cache" } }
    ]
}
```

### In-memory RFC 9111 HTTP cache (`http_cache`)

```blood
let cache = http_cache.HttpCache.new()
let stored = cache.store(
    "GET",
    "https://api.example.com/items",
    200u16,
    [],
    [("Cache-Control", "max-age=60, stale-while-revalidate=30"), ("ETag", "\"v1\"")],
    std.bytes.of_str("[1, 2, 3]"),
    1_700_000_000u64,
)
match cache.lookup("GET", "https://api.example.com/items", [], 1_700_000_010u64) {
    .Fresh(entry) => { /* serve entry.body */ }
    .Stale { entry, conditional } => { /* check entry.can_serve_stale_while_revalidate(...) or revalidate with conditional */ }
    .Miss => { /* fetch from origin */ }
}
```

### Persistent disk HTTP cache (`http_cache_disk`)

```blood
let cache = http_cache_disk.DiskHttpCache.open_dir("/path/to/cache", http_cache_disk.DEFAULT_DISK_CACHE_MAX_BYTES)?
defer http_cache_disk.DiskHttpCache.close(move cache)
let _ = cache.store_with_expires("GET", url, 200u16, req_hdrs, resp_hdrs, body, now_ms, .None)?
```

### WHATWG URLPattern (`url_pattern`)

```blood
let pat = url_pattern.UrlPattern.parse("https://:sub.example.com/users/:id(\\d+)", .None)?
if pat.exec("https://api.example.com/users/42") is .Some(m) {
    let sub = m.hostname.groups.get_cloned_str("sub") // .Some("api")
    let id = m.pathname.groups.get_cloned_str("id")   // .Some("42")
}
```

### WHATWG charset sniffing & decoding (`web_charset`)

```blood
let html = web_charset.decode_text_with_charset(raw_bytes, "text/html; charset=ISO-8859-1")
```

## Verification

```sh
blood --frozen check --all-errors
BLOOD_TEST_VM=1 blood --frozen test pkg/http_cache pkg/url_pattern pkg/web_charset pkg/web_encoding
blood --frozen test pkg/http_cache_disk
blood --frozen lint http_cache http_cache_disk url_pattern web_charset web_encoding
bandage
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
