# SendFyn releases

Desktop downloads for [SendFyn](https://minifyn.com/sendfyn): release binaries and `SHA256SUMS` only, no source code. Get the app at https://minifyn.com/sendfyn/download. Report problems at https://github.com/Minifyn/minifyn-issues.

## Verify a download

`SHA256SUMS` is signed with [minisign](https://jedisct1.github.io/minisign/). Public key:

```
RWR8yrY/CRjenvz1uhU8MKpCb0m8ibnsYTtmMxxw8b3fvPmCJ7kkmjJy
```

```sh
minisign -Vm SHA256SUMS -P RWR8yrY/CRjenvz1uhU8MKpCb0m8ibnsYTtmMxxw8b3fvPmCJ7kkmjJy
sha256sum -c --ignore-missing SHA256SUMS   # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
```
