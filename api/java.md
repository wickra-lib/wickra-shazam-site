# Java

An FFM (Panama) wrapper over the C ABI. Construct a `Shazam` from a JSON spec, then
drive it with `command(json) -> json` — `index` first, then `match`.

```xml
<!-- Maven Central -->
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-shazam</artifactId>
  <version>0.2.3</version>
</dependency>
```

```java
import org.wickra.shazam.Shazam;

public final class Match {
    public static void main(String[] args) {
        String spec = """
            {"features":[{"kind":"price","field":"close"}],
             "window":1,"metric":"euclid"}""";

        try (Shazam shazam = new Shazam(spec)) {
            shazam.command("""
                {"cmd":"index","history":[
                  {"time":1,"open":100,"high":100,"low":100,"close":100,"volume":1},
                  {"time":2,"open":70,"high":70,"low":70,"close":70,"volume":1},
                  {"time":3,"open":90,"high":90,"low":90,"close":90,"volume":1}]}""");
            String response = shazam.command("""
                {"cmd":"match","k":1,"current":[
                  {"time":4,"open":71,"high":71,"low":71,"close":71,"volume":1}]}""");
            System.out.println("wickra-shazam " + Shazam.version());
            System.out.println(response);   // ts 2, similarity 0.5
        }
    }
}
```

The binding uses the Java Foreign Function & Memory API, so it needs JDK 22+ and
`--enable-native-access`.

## More

- [Maven Central](https://central.sonatype.com/artifact/org.wickra/wickra-shazam)
- [Source & examples](https://github.com/wickra-lib/wickra-shazam/tree/main/examples/java)
