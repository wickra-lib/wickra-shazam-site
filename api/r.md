# R

A `.Call` binding over the C ABI. Construct a shazam from a JSON spec, then drive it
with `wkshzm_command(shazam, json) -> json` — `index` first, then `match`.

```r
install.packages("wickrashazam", repos = "https://wickra-lib.r-universe.dev")
```

```r
library(wickrashazam)

spec <- '{"features":[{"kind":"price","field":"close"}],
  "window":1,"metric":"euclid"}'

shazam <- wkshzm_new(spec)
invisible(wkshzm_command(shazam, '{"cmd":"index","history":[
  {"time":1,"open":100,"high":100,"low":100,"close":100,"volume":1},
  {"time":2,"open":70,"high":70,"low":70,"close":70,"volume":1},
  {"time":3,"open":90,"high":90,"low":90,"close":90,"volume":1}]}'))
response <- wkshzm_command(shazam, '{"cmd":"match","k":1,"current":[
  {"time":4,"open":71,"high":71,"low":71,"close":71,"volume":1}]}')
cat("wickra-shazam", wkshzm_version(), "\n")
cat(response, "\n")   # ts 2, similarity 0.5
```

## More

- [r-universe](https://wickra-lib.r-universe.dev)
- [Source & examples](https://github.com/wickra-lib/wickra-shazam/tree/main/examples/r)
