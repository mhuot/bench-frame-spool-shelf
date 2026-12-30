# Design review, December 2026

I rated the spool cradle bracket at 6 kg and never tested that number. In
late December I went through the bracket with Claude, using simulations in 3D
Builds and a second model written for this review. The 6 kg rating does not
hold up for a printed hook that stays loaded for years.

Nothing here has been load tested. The stresses come from simulation, the
10 year numbers are estimates, and the only thing checked on the real desk is
the fit of the new hook.

## What to do with the printed bracket

| Bracket | Constant load I would leave on it |
|---|---|
| Original hook, 5 mm neck | under 1 kg for a 3x margin over 10 years, and about 2.7 kg is where the margin runs out |
| New hook, 11 mm neck, printed | about 2 kg |
| New hook, steel blade | 6 kg |

Those are PETG numbers. I believe mine are ASA, which comes out worse for a load
that stays on. For the original hook in ASA the 10 year margin runs out at about
1.6 kg, and a 3x margin is about 0.5 kg.

![The shelf in December 2026, still on the original brackets](shelf_original_brackets.jpg)

If you already printed the original, take the spools off once in a while and
look at the top hook. Check the inside corner where the neck meets the lip for
white marks, cracks or a hook that is opening up.

## What was wrong

- The top hook carries all of the pull, not a share of it. There is 1.8 mm of
  play in the throat, so the bracket tips out until the top lip touches the
  steel, and the lower lips never get there. At 6 kg that is about 79 N.
- The neck is the weak spot. I had been worried about the lip, but the lip
  bears right up against the neck and barely bends. The neck of the original
  hook sees about 27 MPa at 6 kg, and about 45 MPa at the sharp inside corner.
- The lower hooks do not save it. The second lip touches after the top hook
  gives about 0.8 mm more. By then the inside corner has stretched 8 to 11%,
  and printed PETG breaks at about 8% in a quick pull. I would expect the neck
  to crack first.

## The new hook

![Original and new hook profiles in the slot](hook_profiles.png)

| Dimension | Original | New |
|---|---|---|
| Neck height | 5.0 mm | **11.0 mm** |
| Drop below the neck | 12.0 mm | **7.0 mm** |
| Top hook neck top | 88.0 mm | **89.0 mm** |
| Throat, lip, blade, chamfer | 3.8, 4.5, 2.4, 1.5 mm | no change |

In `scripts/build_rod_bracket.py` those are three constants.

```python
HOOK_NECK_HEIGHT = 11.0
HOOK_LIP_DROP = 7.0
TOP_HOOK_NECK_TOP = PLATE_HEIGHT - 1.0
```

The hook is 18 mm tall, so it still passes the script's own check against the
19.05 mm slot, but only just. The bracket sits 5 mm higher on the upright and
unhooks after a 7 mm lift instead of 12.

I printed a two hook test piece and it works in my uprights. The script has the
new sizes now, but I have not rebuilt the parts, so `cad/` and `exports/` still
hold the original hook. No bracket has been printed with the new one.

### Tried and dropped

- A 2.8 mm throat. The first gauge pinched at that size back in September, and
  the review suggested it again anyway.
- A 2.8 mm blade. It has to stay under about 2.6 mm to get into a painted slot.
- Smaller throats on the lower hooks so the lips touch together. The best case
  takes about 14% off the top hook. If the steel plus paint is closer to
  2.8 mm than 2.0, the third hook gets overloaded instead.
- Rounded reliefs in the corners. No clear gain.

## Results

The margin is strength divided by stress across the neck, or the most stressed
plastic for the steel option. Brief is against 45 MPa. Ten years is against
12 MPa, about 27% of that.

| Version | Load | Stress | Brief | 10 years |
|---|---|---|---|---|
| Original hook, PETG | 6 kg | 27 MPa | 1.6x | 0.4x |
| Original hook, PETG | 12 kg | 55 MPa | 0.8x | 0.2x |
| New hook, PETG | 2 kg | 4.4 MPa | 10x | 2.8x |
| New hook, PETG | 4 kg | 8.6 MPa | 5.2x | 1.4x |
| New hook, PETG | 6 kg | 12.9 MPa | 3.5x | 0.9x |
| Steel option, plastic halves | 6 kg | 3.3 MPa | 14x | 3.7x |
| Steel option, blade | 6 kg | 21 MPa | 12x | steel does not creep here |

3D Builds also counts sharp corners and infill, and it is harsher. It gives
the new printed hook 1.3x brief and 0.4x at 10 years at 6 kg, and the steel
option 5.1x at 10 years. The blade also sees about 165 MPa in a tiny spot
where its edge sits on the upright. That is 1.5x against yield, and I think
the worst it does is leave a small dent.

ASA came out worse than PETG for a load that never comes off, about 0.6x
against 0.9x at 6 kg. That is the opposite of what the main README said. It
rests on typical creep numbers built into the solver, so I would not treat it
as settled.

## The steel option

![The steel option, assembled](steel_option.png)
![One half removed, showing the blade in its pocket](steel_option_open.png)

One flat steel blade carries all four hooks. The bracket is the same shape as
before, split down the middle into two halves that bolt around the blade, so
it is still 24 mm wide and the rods do not move.

| Item | Per bracket |
|---|---|
| Steel blade, 14 gauge mild steel, 1.9 mm, 20.3 x 94.2 mm | 1 |
| Printed half, screw head side | 1 |
| Printed half, nut side | 1 |
| M4 x 20 socket head screw | 4 |
| M4 nut | 4 |

- Print the halves flat on their outer sides in PETG, 4 perimeters, 40%
  infill, no supports. I would guess 105 to 110 g for the pair.
- I ordered 12 blades from SendCutSend in December 2026. They were $15.84, and
  $34.83 with shipping and tax. The blade is too small for them to deburr.

![The blade in the SendCutSend cart, sheet cutting in .074 inch mild steel](sendcutsend_order.png)

- File the edges by hand. On the neck undersides and in the hook openings take
  off the burr and nothing more.
- Skip powder coat. It would fill the 2.0 mm pocket and close up the throat.
- Fit one bare blade in the upright, then hang one bracket at full load for a
  few weeks before making the rest.

The blades are on order and I have not built this one yet.

## Files

| File | What it is |
|---|---|
| `steel_blade_14ga_1.9mm.dxf` | Cutting file for the blade, in mm, no kerf allowance |
| `steel_blade.step` | The same blade in 3D |
| `head_half.step`, `nut_half.step` | The two printed halves |
| `hook_fit_test.3mf`, `hook_fit_test.step` | The two hook fit test, print it on its side with supports |

They came out of 3D Builds, not the build scripts, so a rebuild will not
update them.

## How it was checked

- The bracket hangs by its hooks from a rigid slotted upright with the real
  gaps, and the steel can push but not pull. No friction.
- The steel is assumed to be 2.0 mm thick. I have not measured it.
- PETG at 45 MPa, room temperature. Data sheets run from 39 to 51.
- Load split evenly across both rods, plus the bracket's own weight.
- Not covered are knocks, sideways loads, heat, repeated loading and screws
  working loose.

This holds weight over a bench. Get somebody qualified to look at it before
you trust it with more than you would want falling on you.
