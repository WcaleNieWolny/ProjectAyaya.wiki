### Plugin modes

* using a good, modern CPU is **STRONGLY** recommended
* first of all it is quite safe **BUT YOU USE IT AT YOUR OWN RISK!**
* not every mode is equally safe. There are one that are safer and one that could crash.

Current plugins mode looks something like this:
| Plugin Mode     | Stability     | expected capabilities | Enabled by default |
|:---------------:|:-----------:|:------------:|------|
| Single threaded | Very stable ✅        | HD (1280 x 720) @ 30 FPS | true |
| Multi threaded  | likely stable ✅      | ❔ (see below) | true |
| Map Server      | potential unstable ⚠ | 4K (3840 x 2160) @ 60 FPS | false |

The multi threaded could handle 4K @ 60 FPS as the implementation for `Map Server` is the same.
However please see [limitations](#limitations)

Single threaded is by far the most production ready. It has great error handling but is quite slow compered to other modes.
Multi threaded **SHOULD** be production ready, however due to the increased complexity of the implementation it has a greater chance of crashing.
Map Server is similar to multi threaded, however due to the required mode I would not use it in a production environment.
One important thing to know about the `Multi threaded` and `Map Server` map is that a [rust panic](https://doc.rust-lang.org/std/macro.panic.html) could happen in async environment. That could have unknown effects for spigot execution.

### Limitations

* This plugin requires a good CPU. I achieved the results on a [AMD Ryzen 9 7950X](https://www.amd.com/en/products/cpu/amd-ryzen-9-7950x) but on my old [i7-9700K](https://www.intel.com/content/www/us/en/products/sku/186604/intel-core-i79700k-processor-12m-cache-up-to-4-90-ghz/specifications.html) I was not able to achieve 4k @ 30 FPS.
* There is a network limitation. If you are planning on having a lot of players on your server watching a video you need a lot of network bandwidth
* If you try to use to high resolution on `Multi threaded` `Single threaded` you might have to deal with Netty. It is **NOT POSSIBLE** to fix the client lag and disconnects in such case. You shall consider using `Map Server` mode. It was created to fix this issue.
