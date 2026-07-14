# Bill of Materials

Extracted directly from the KiCad schematic (`bluetooth_spekare.kicad_sch`).

## Key ICs & modules

| Ref | Part | Role |
|---|---|---|
| U4 | STM32WB15CCUx | BLE 5.x wireless SoC — Bluetooth audio reception, main control |
| CR1 | TDA7297 | Dual bridge audio power amplifier |
| U3 | LM2596S-3.3 | Step-down (buck) switching regulator, 3.3 V rail |
| FL1 | LFCN-2400 | 2.4 GHz low-pass filter, BLE RF front end |
| AE1 | Antenna | 2.4 GHz antenna |
| J1 | Conn_ARM_SWD_TagConnect_TC2030 | SWD programming/debug connector (Tag-Connect) |

## Power

| Ref | Part |
|---|---|
| BT1, BT2 | 3.7 V battery cells (2×) |
| SW1 | SPST power switch |
| L1 | 33 µH inductor (buck converter) |
| D2 | 1N5824 Schottky diode |
| D1 | LED (power/status indicator) |

## RF matching network

| Ref | Part |
|---|---|
| L2, L3 | 8.2 nH inductors |
| Y2 | 32 MHz crystal (MCU clock) |
| Y3 | 32.768 kHz crystal (RTC/low-power clock) |

## Audio output

| Ref | Part |
|---|---|
| LS1, LS2 | Speakers (stereo) |

## Passives (by value)

| Value | Qty | Refs |
|---|---|---|
| 10 kΩ | 11 | R9–R17, R23, R24 |
| 20 kΩ | 8 | R1–R8 |
| 47 kΩ | 4 | R19–R22 |
| 330 Ω | 1 | R18 |
| 100 nF | 9 | C9–C12, C14, C16, C17, C20, C26 |
| 10 pF | 6 | C19, C21–C24, C27 |
| 100 pF | 2 | C15, C18 |
| 0.22 µF | 2 | C5, C6 |
| 0.1 µF | 1 | C3 |
| 4.7 µF | 2 | C8, C25 |
| 10 µF | 1 | C7 |
| 220 µF | 1 | C2 |
| 680 µF | 1 | C1 |
| 1000 µF | 1 | C4 |

## Sourcing links

Original supplier links used while sourcing parts (RS Components, Mouser, Eltron, DigiKey):

```
https://pl.rs-online.com/web/p/kondensatory-elektrolityczne-aluminiowe/5261250
https://pl.rs-online.com/web/p/kondensatory-elektrolityczne-aluminiowe/1723032
https://pl.rs-online.com/web/p/diody-schottky-ego-i-prostownicze/4864460P
https://pl.rs-online.com/web/p/rezystory-do-montazu-powierzchniowego/8206830
https://pl.rs-online.com/web/p/diody-led/8721774P
https://pl.rs-online.com/web/p/rezystory-do-montazu-powierzchniowego/2637426
https://pl.rs-online.com/web/p/rezystory-do-montazu-powierzchniowego/8121789
https://pl.rs-online.com/web/p/rezystory-do-montazu-powierzchniowego/2426590
https://pl.rs-online.com/web/p/kondensatory-elektrolityczne-aluminiowe/6997565
https://pl.rs-online.com/web/p/kondensatory-elektrolityczne-aluminiowe/8397387
https://pl.rs-online.com/web/p/kondensatory-elektrolityczne-aluminiowe/7110996
https://pl.rs-online.com/web/p/kondensatory-elektrolityczne-aluminiowe/8404955P
https://pl.rs-online.com/web/p/wielowarstwowe-kondensatory-ceramiczne/8467234
https://pl.rs-online.com/web/p/wielowarstwowe-kondensatory-ceramiczne/1806500
https://pl.rs-online.com/web/p/wielowarstwowe-kondensatory-ceramiczne/9156379
https://pl.rs-online.com/web/p/wielowarstwowe-kondensatory-ceramiczne/9040004
https://pl.rs-online.com/web/p/krysztaly/2053426P
https://pl.rs-online.com/web/p/krysztaly/1712692
https://pl.rs-online.com/web/p/cewki-do-montazu-powierzchniowego/1808932
https://pl.rs-online.com/web/p/cewki-do-montazu-powierzchniowego/0107435
https://www.mouser.pl/ProductDetail/STMicroelectronics/STM32WB15CCU6
https://eltron.pl/regulatory_przelaczania_step_up_step_down-texas_instruments-lm2596s_3_3-1_nqg6r
https://www.mouser.pl/ProductDetail/STMicroelectronics/TDA7297
https://www.mouser.pl/ProductDetail/Mini-Circuits/LFCN-2400%2B
https://www.digikey.pl/pl/products/detail/tag-connect-llc/TC2030-MCP-NL/2666489
```
