# Radio addressing — channel and group from the device ID

> How a micro:bit's radio channel and group come from its 32-bit nRF device ID: channels 11–83, groups 15–255, both by modulo.

<!-- meta: {"order":35,"tags":["radio","addressing"],"updated":"2026-09-13"} -->

**Status:** proposed 2026-09-13, not yet implemented. Once adopted it replaces
the name-based scheme in pxt-nezha-diffdrive
[`docs/radio-addressing.md`](https://github.com/League-Robotics/pxt-nezha-diffdrive/blob/master/docs/radio-addressing.md)
(`channel = 25 + 2*(base5(name) % 25)`).

## Why change

The name-based scheme has only **25 channels** (odd, 25–73). Its (channel, group)
*pairs* never repeat, but that isn't what counts. `channel` is the actual radio
frequency (`uBit.radio.setFrequencyBand`, 2400 + ch MHz). `group` is only a filter
applied after a packet is received. Two robots with the same channel and different
groups can still tell their traffic apart, but they **share the air and split the
bandwidth**. With 25 channels that happens early: two boards in the current fleet
already share channel 37.

This scheme uses every legal channel from 11 up, so the same fleet spreads across
**73 channels** instead of 25.

## The map

```
id      = NRF_FICR->DEVICEID[1], as an UNSIGNED 32-bit integer (0 .. 2^32-1)

channel = 11 + (id % 73)        # 11 .. 83
group   = 15 + (id % 241)       # 15 .. 255
```

| | range | count | why this range |
|---|---|---|---|
| channel | 11–83 | 73 | 0–10 reserved (legacy hand-allocated 3/4/5, MakeCode default 7). 83 is the top of the 2.4 GHz ISM band (2483 MHz). |
| group | 15–255 | 241 | 0–14 reserved (MakeCode default 0, relay `!C` group 10). 255 is `setGroup`'s maximum. |

Use the device ID, not the five-letter name. The name is only `id % 3125`, which
throws away information the channel needs.

### Rules an implementation must follow

1. **Treat the ID as unsigned.** MakeCode's `control.deviceSerialNumber()` and
   CODAL's `microbit_serial_number()` return a **signed** int32. Four of the seven
   boards in the fleet have IDs ≥ 2³¹ and so read as negative. A plain `%` on a
   negative number gives a negative remainder: gopiv would get channel
   11 + (−48) = **−37**. See the int32-safe version below.
2. **The channel maximum is 83, not 100.** CODAL's `setFrequencyBand` accepts
   bands up to 100, but 2484–2500 MHz is outside the ISM band. Never emit
   channels above 83.
3. **The two moduli must be coprime.** 73 and 241 are both prime, so by the
   Chinese remainder theorem the pair is uniform over all 73 × 241 = 17,593
   combinations. If a range changes later, keep the counts coprime. With 72 and
   240, for example (gcd 24), only 720 distinct pairs would ever occur.

### int32-safe form (MakeCode static TypeScript, or C with `int`)

```typescript
// k = 2^32 mod m: 32 for m = 73, 15 for m = 241
function umod(x: number, m: number, k: number): number {
    let r = x % m
    if (r < 0) r += m
    if (x < 0) r = (r + k) % m      // x is really x + 2^32
    return r
}
const id = control.deviceSerialNumber()
const channel = 11 + umod(id, 73, 32)
const group   = 15 + umod(id, 241, 15)
```

No intermediate value exceeds int32. In C/C++, cast to `uint32_t` and use `%`
directly. In Python, IDs are already non-negative.

## Vectors

The current fleet (device IDs read from silicon, `config/robots/devices.json`):

| name | role | device_id | as int32 | channel | group | old ch/grp |
|---|---|---|---|---|---|---|
| zeguz | robot | 4227700425 | −67266871 | 44 | 115 | 25/19 |
| zetuv | robot | 1468666101 | 1468666101 | 63 | 66 | 27/21 |
| vevov | robot | 1198504156 | 1198504156 | 22 | 85 | 37/43 |
| tovez | robot | 2314287040 | −1980680256 | 25 | 205 | 55/108 |
| gopiv | bench rig | 2175407711 | −2119559585 | 57 | 18 | 47/60 |
| getez | relay | 1784514240 | 1784514240 | 51 | 112 | 55/71 |
| zavaz | relay | 4076631795 | −218335501 | 23 | 166 | 65/23 |

Edge cases:

| id | as int32 | channel | group |
|---|---|---|---|
| 0 | 0 | 11 | 15 |
| 72 | 72 | 83 | 87 |
| 73 | 73 | 11 | 88 |
| 240 | 240 | 32 | 255 |
| 241 | 241 | 33 | 15 |
| 17592 | 17592 | 83 | 255 |
| 2147483647 | 2147483647 | 26 | 142 |
| 2147483648 | −2147483648 | 27 | 143 |
| 4294967295 | −1 | 42 | 29 |

Use the IDs at or above 2³¹ to test rule 1. An implementation that uses a signed
`%` passes every row with a positive int32 and fails the others.

A relay has no address of its own. It tunes to the robot it's serving, so relay
rows are for reference only.

## Known limitations

**Channels still collide, just less often.** A modulo spreads IDs evenly but
doesn't prevent collisions. The chance that at least two of N robots share a
channel:

| robots | old (25 ch) | new (73 ch) |
|---|---|---|
| 6 | 48% | 19% |
| 8 | 71% | 33% |
| 10 | 88% | 48% |
| 15 | ~100% | 79% |
| 20 | ~100% | 94% |

A full (channel, group) collision is rare: about 1% at 20 robots. So a shared
channel costs bandwidth but not addressability. The robot's config
(`connection.radio_channel` / `radio_group`) stays authoritative in
`make_deploy`, so when two boards do collide, one can be moved by hand. The
deploy tool should warn when a derived channel is already in use in the registry.

**The name no longer gives you the address.** Under the old scheme, anyone who
knew a board's name could work out its address offline. That's no longer true,
because the name keeps only `id % 3125`. Anything that goes from name to address
now needs the full device ID. That ID appears in every board's announcement
(`DEVICE:NEZHA2:robot:gopiv:2175407711`) and in `devices.json`. Affected:

- microbit-radio-relay `!N <name>` and `!N?` (`RadioRelay.cpp`, `mbrelay.naming`):
  must take a device ID or look one up.
- pxt-nezha-diffdrive `make_deploy.derive_radio_from_name()`: must derive from
  `device_id`.
- Boards with no recorded device ID (togov, vevav) can't be addressed until
  they've been probed.

**Adjacent channels are 1 MHz apart.** The radio runs Nordic 1 Mbit mode
(`RADIO_MODE_MODE_Nrf_1Mbit`), which takes up about 1 MHz. The old scheme used
only odd channels (2 MHz spacing, as BLE does). With consecutive channels, two
robots one channel apart will leak some energy into each other's receivers. This
is much milder than sharing a channel, but it's more than zero. Using only odd
channels would fix it, but leaves just 37 channels (74% collision chance at 10
robots).

**Wi-Fi overlap.** Channels 11–83 fall on top of Wi-Fi channels 1, 6 and 11. The
old range (25–73) overlapped 6 and 11 too, so this is only slightly worse.
