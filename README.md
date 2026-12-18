# Moving Truck, Container & Furniture Dimensions Dataset

Verified interior geometry covering **27 moving trucks, portable pods & storage units**, **128 standard household furniture & moving-box profiles**, and **6 apartment/home inventory presets**.

> **Interactive 3D Packer:** Open **[LoadFit 3D](https://loadfit.cleartoolhub.com)** to pack your move in 3D with real wheel wells, Mom's Attic overhangs, door clearance checks, and zero broker spam.

## Files

| File | Records | Description |
| --- | ---: | --- |
| `data/containers.{json,csv}` | 27 | Interior dimensions, usable cu ft, door limits, payload caps, ramps & wheel-well counts |
| `data/furniture-items.{json,csv}` | 128 | Standard L x W x H dimensions, weights, stacking flags & attic eligibility |
| `data/home-presets.{json,csv}` | 6 | Benchmark studio-to-4BR inventory preset summaries |

## Sample Preview (Containers)

| Container | Brand | L x W x H (in) | Usable (cu ft) | Door (W x H in) |
| --- | --- | --- | --- | --- |
| U-Haul 9' Cargo Van | uhaul | 114 x 67 x 56 | 215 | 54 x 49 |
| U-Haul 8' Pickup Truck | uhaul | 96 x 61 x 22.5 | 68 | 60 x 22 |
| U-Haul 10' Mini Mover | uhaul | 119 x 75 x 73 | 360 | 71 x 67 |
| U-Haul 15' Moving Truck | uhaul | 180 x 92 x 86 | 695 | 87 x 77 |
| U-Haul 20' Moving Truck | uhaul | 233 x 92 x 85 | 920 | 87 x 77 |
| U-Haul 26' Super Mover | uhaul | 314 x 97 x 99 | 1520 | 93 x 82 |
| Penske High-Roof Cargo Van | penske | 143 x 54 x 81 | 362 | 52 x 72 |
| Penske 12' Moving Truck | penske | 144 x 78 x 73 | 405 | 72 x 68 |

## Validation

```bash
npm test
```

## Links & License

- **Live 3D Packer:** [https://loadfit.cleartoolhub.com](https://loadfit.cleartoolhub.com)
- **Studio Hub:** [https://cleartoolhub.com](https://cleartoolhub.com)
- **License:** `CC-BY-4.0` (data) / `MIT` (validation script)
