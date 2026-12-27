# WASM

A `wasm-bindgen` build for the browser and other WebAssembly runtimes. The same
`Shazam` handle and JSON command protocol as the native bindings — the sequential
path that produces byte-identical output to the parallel build.

```bash
npm install wickra-shazam-wasm    # a build for bundlers, ready on import
# without a bundler, from the repository: wasm-pack build bindings/wasm --target web
```

```javascript
import { Shazam } from 'wickra-shazam-wasm'

const spec = JSON.stringify({
  features: [{ kind: 'price', field: 'close' }],
  window: 10,
  metric: 'euclid',
})

const shazam = new Shazam(spec)
shazam.command(JSON.stringify({ cmd: 'index', history }))
const report = JSON.parse(shazam.command(JSON.stringify({ cmd: 'match', current, k: 5 })))
for (const m of report.matches) console.log(m.ts, m.similarity)
```

## More

- [npm (wickra-shazam-wasm)](https://www.npmjs.com/package/wickra-shazam-wasm)
- [Source & bindings](https://github.com/wickra-lib/wickra-shazam/tree/main/bindings/wasm)
