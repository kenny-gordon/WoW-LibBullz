# Bullz

Bullz is an independent, redistributable set of World of Warcraft addon libraries for every currently playable official client: Retail (Midnight), WoW: Forever, Classic Era, Burning Crusade Anniversary, Mists Classic and Wrath: Titan Reforged. Embed only the libraries you need, or install the package as a standalone addon.

| Library | What it does | Needs |
| --- | --- | --- |
| [BullzThrottle-1.0](docs/BullzThrottle-1.0/README.md) | Queues and rate-limits addon messages; pauses during addon chat lockdown; shares bandwidth fairly with other addons | LibStub |
| [BullzComm-1.0](docs/BullzComm-1.0/README.md) | Sends messages of any size between players, with authorization, delivery reports and version checks | BullzThrottle |
| [BullzCodec-1.0](docs/BullzCodec-1.0/README.md) | Serializes and compresses Lua values, with strict limits for decoding data from other players | LibStub |
| [BullzEvents-1.0](docs/BullzEvents-1.0/README.md) | Small, frequent group events (cooldowns, states, pings) with rate limits and validation | BullzThrottle, BullzComm, BullzCodec |
| [BullzClient-1.0](docs/BullzClient-1.0/README.md) | Client detection, secret-value safety, aura iteration and addon chat lockdown checks | LibStub |

Full documentation is in [docs/](docs/README.md).

## Embedding

Copy the `Bullz` folder into your addon, for example to `Libs/Bullz/`. Then load LibStub and the libraries you use from your TOC, in this order:

```text
Libs\Bullz\LibStub\LibStub.lua
Libs\Bullz\BullzThrottle-1.0\BullzThrottle-1.0.xml
Libs\Bullz\BullzComm-1.0\BullzComm-1.0.xml
Libs\Bullz\BullzCodec-1.0\BullzCodec-1.0.xml
Libs\Bullz\BullzEvents-1.0\BullzEvents-1.0.xml
Libs\Bullz\BullzClient-1.0\BullzClient-1.0.xml
```

Leave out the lines you don't need, but always load a library after the ones it needs. If your addon already embeds LibStub, you can skip that line.

With the BigWigs packager, add Bullz as an external in your `.pkgmeta`:

```yaml
externals:
  Libs/Bullz:
    url: https://github.com/kenny-gordon/WoW-LibBullz.git
```

Bullz's own `.pkgmeta` excludes `tests/` and `docs/`, so packaged copies contain only code.

Players can also install Bullz as a standalone addon; `Bullz.toc` loads every library.

## Supported clients

| Client | Interface |
| --- | --- |
| Retail (Midnight) | 120107 |
| Retail PTR | 120200 |
| WoW: Forever | 16001 |
| Classic Era, Season of Discovery, Hardcore | 11509 |
| Burning Crusade Anniversary | 20506 |
| Mists Classic | 50504 |
| Wrath: Titan Reforged (China) | 38002 |

Titan Reforged's exact API set isn't confirmed, so every library relies on feature detection there. None of the clients has been tested in game yet; the test suites use mock clients. Cataclysm Classic (40402) and Wrath Classic (30405) are left out: their realms have moved on to later expansions.

## Tests

```sh
lua tests/run_all.lua
```

Runs every library's offline test suite against mock clients. Run it from the `Bullz` folder. Each suite can also run alone with `lua tests/<Library>/run.lua`.

## Versioning

Each library has its own LibStub version, so LibStub always uses the newest copy of each library that any addon loaded. Within a major version (`-1.0`), newer copies stay compatible with older ones; a breaking change gets a new name such as `BullzComm-2.0`.

## License

MIT. See [LICENSE.txt](LICENSE.txt).
