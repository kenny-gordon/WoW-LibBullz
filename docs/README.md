# Bullz documentation

Each library has its own folder of guides. Start with the library's index page.
Before release, use the [real-client validation checklist](real-client-validation.md);
the offline test harnesses do not verify behavior in WoW.

| Library | Start here | Use it for |
| --- | --- | --- |
| BullzThrottle-1.0 | [Index](BullzThrottle-1.0/README.md) | Sending addon messages without hitting the client's rate limits or losing them to lockdown |
| BullzComm-1.0 | [Index](BullzComm-1.0/README.md) | Messages larger than one packet, peer authorization, delivery reports, version checks |
| BullzCodec-1.0 | [Index](BullzCodec-1.0/README.md) | Turning Lua values into compact strings and back, safely |
| BullzEvents-1.0 | [Index](BullzEvents-1.0/README.md) | Broadcasting small, frequent state to your group |
| BullzClient-1.0 | [Index](BullzClient-1.0/README.md) | Code that runs on every client: detection, secret values, auras, lockdown checks |

## Which libraries do I need?

- **Sharing data with other players:** BullzComm (which needs BullzThrottle). Add BullzCodec to send Lua tables instead of strings.
- **Broadcasting frequent small updates,** such as cooldowns or ready states: BullzEvents. It needs BullzThrottle, BullzComm and BullzCodec.
- **Sending your own raw addon messages,** with lockdown and rate limits handled: BullzThrottle alone.
- **Saving or exporting data** as a compact string, such as an import/export code: BullzCodec alone.
- **Supporting several clients,** or handling Midnight's secret values: BullzClient. It works alone and with any of the others.

## How the libraries fit together

```text
BullzEvents ──> BullzComm ──> BullzThrottle ──> client addon message API
     │
     └──────> BullzCodec

BullzClient    (independent)
```

Each library is a separate LibStub library with its own version, so an addon can embed only what it uses. See the [main README](../README.md) for embedding and load order.

## How errors are reported

The libraries follow two rules, chosen to fit what each one does:

- **BullzThrottle, BullzComm, BullzCodec and BullzEvents** never raise an error for a bad call. A call that can't go ahead returns `nil` plus a failure table with an error `code` (such as `E_ARGUMENT`), and failures that happen later, such as a timed-out send, reach your `onResult` or `onError` callback (in BullzCodec, the callback you pass to `PackAsync` or `UnpackAsync`, as `callback(nil, failure)`). Sending can fail at runtime for reasons outside your control, so your code should check every result. Each library's `errors.md` lists its codes.
- **BullzClient** returns a safe fallback (`nil`, `false` or `0`) when the client lacks an API or the input can't be used, such as a secret value. It raises an error only for a programming mistake that a fallback would hide: `Aura.ForEach` without a callback.

In the four messaging libraries, errors raised inside your callbacks are caught and reported through WoW's error handler, so one addon's bug doesn't stop the library working for other addons. BullzClient's `Aura.ForEach` runs your callback directly, inside your own call, so its errors reach you unchanged.
