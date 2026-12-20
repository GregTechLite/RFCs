# High Tier Coolant

- **Author(s)**: Magic_Sweepy
- **Created**: 2026-12-20

## Summary

Liquid Helium / Gelid Cryotheum (High Tier ver.).

## Motivation

We have known that EBF has high tier gas, but Vacuum Freezer don't exist high tier coolant.
Also GCY has Helium Superfluid, maybe can reference it.

## Details

When material has too higher temperature, then should use Helium Superfluid to cool it.
- 0-4999K (RTM Alloy~HSSG Wire Coil): Non
- 5000-9001K (Trinium Wire Coil): Liquid Helium
- 9002+K (Trinium Wire Coil~Tritanium Wire Coil): Helium Superfluid

### Processing

1. D + C -> He-4
> 500mB **D** + 500mB **C** --[**Fusion Reactor**, 8192 EU/t, 5s, MK1(40M EU)]--> 1B **He-4**
2. He-4 -> He-4 plasma
> 100mB **He-4** --[**Fluid Heater**, 8192 EU/t]--> 100mB **He-4** plasma
3. He + He-3 + He-4 plasma + Gelid Cryotheum -> He superfluid
> 1B **He** + 1B **He-3** + 1B **He-4** plasma + 1B **Gelid Cryotheum** --[**Large Mixer**, 30720 EU/t]--> 4B **He** superfluid