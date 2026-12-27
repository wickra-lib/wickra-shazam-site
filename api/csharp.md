# C#

Idiomatic .NET over the C ABI. Construct a `Shazam` from a JSON spec, then drive it
with `Command(json) -> json` — `index` first, then `match`.

```bash
dotnet add package Wickra.Shazam
```

```csharp
using Wickra.Shazam;

var spec = """
{"features":[{"kind":"price","field":"close"}],
 "window":1,"metric":"euclid"}
""";

using var shazam = new Shazam(spec);
shazam.Command("""
{"cmd":"index","history":[
  {"time":1,"open":100,"high":100,"low":100,"close":100,"volume":1},
  {"time":2,"open":70,"high":70,"low":70,"close":70,"volume":1},
  {"time":3,"open":90,"high":90,"low":90,"close":90,"volume":1}]}
""");
var response = shazam.Command("""
{"cmd":"match","k":1,"current":[{"time":4,"open":71,"high":71,"low":71,"close":71,"volume":1}]}
""");
Console.WriteLine(response); // ts 2, similarity 0.5
```

Targets .NET 8.

## More

- [NuGet](https://www.nuget.org/packages/Wickra.Shazam)
- [Source & examples](https://github.com/wickra-lib/wickra-shazam/tree/main/examples/csharp)
