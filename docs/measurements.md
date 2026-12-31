# Measurements that would improve the barrel model

The model is calibrated to published load data only. In order of value:

1. **Chronograph.** Velocities from your own barrel fix heat loss and friction at the barrel length you care about. Fire at least 10 shots per load, and two loads or two barrel lengths if you can.
2. **Pressure trace.** A chamber pressure curve separates burn rate from friction, which velocity alone can't do.
3. **Sound meter.** This checks the can simulation, not the barrel model. Put the microphone 1 m left of the muzzle and 1.6 m above the ground (MIL-STD-1474E). The meter must be fast enough for gunfire peaks.

## Known misses

**This shows how well the fit follows its own data, not how well it predicts.** Burn rate, heat loss and friction are fitted to these same loads, and no load was held back.

`uv run ssim ballistics check` compares every load with its published numbers. The goal is 5 % on velocity and 10 % on peak pressure. Three fitted loads miss it, each by less than 1 %:

| Load | Velocity | Pressure |
|---|---|---|
| 9mm `147-xtp-auto-max` | +0.8 % | **+10.4 %** |
| .300 BLK `125-super-socom-start` | **-5.6 %** | not published |
| .300 BLK `208-sub-socom-max` | **+5.6 %** | +9.5 % |

.223 `62-m855-tactical-start` is 10.6 % fast. It is left out of the fit because its published speed doesn't agree with the other loads.

Three fits are weaker than their misses suggest:

- **.22 LR** has 3 published Mini-Mag speeds, no pressures and an assumed charge, so many settings fit equally well. CCI Standard Velocity is listed with a charge fitted to its published 1070 fps; that load is left out of the fit so it does not retune the Mini-Mag model. CCI does not state the test barrel, so the SAAMI 24 in rimfire barrel is assumed.
- **.32 ACP** has 2 published loads of one bullet and one pressure. Before any fitting, with the powder as fitted to 9mm, it came out 7 to 8 % fast and 15 % high on pressure. Its bore friction is fitted to a longer barrel losing speed, and single barrel lengths in that data scatter by about 5 %, so trust it least in barrels over 8 in. The loads follow the CIP pressure limit, which is 13 % above SAAMI's. From a 4 in barrel only 58 % of the powder has burnt when the 3D run starts, and the 3D run leaves out the rest.
- **.300 BLK** needs 4 to 5 times the bore friction of most other cartridges, and .32 ACP 2 to 4 times. That has no physical explanation yet, so it probably hides an error elsewhere.

## CSV formats

Chronograph, one row per shot. `load_id` must exist in the cartridge file, so add your load there first.

```csv
load_id,barrel_length_in,velocity_fps
147-xtp-ultimate-max,16,1068
147-xtp-ultimate-max,16,1074
```

Pressure trace, one file per shot. Pressure is absolute, and time can start anywhere because the fitter lines up the peaks.

```csv
t_s,pressure_Pa
0.000000,101325
0.000005,2400000
```

## Fitting

```sh
uv run ssim ballistics fit 9mm-luger --chronograph shots.csv --trace 147-xtp-ultimate-max,16,trace.csv
```

Add `--write` to save the result into `data/`. Cartridges that share a powder are fitted together when you name them together. A one-cartridge fit with `--write` changes that powder for the others too, so run `uv run ssim ballistics check` afterwards.
