# VLA-JEPA on the G1 SONIC apple-to-plate tables: simulation results against GR00T N1.7

December 2026. Simulation only: every result here comes from simulation. VLA-JEPA has not been run on the real robot for this task. GR00T A has; those tries aren't part of this report.

## Summary

- VLA-JEPA placed the apple in 76% of episodes in MuJoCo and 66% in Isaac Sim. On the same episodes GR00T N1.7 policy A placed 69% and 64%, and policy E30 64% and 59%.
- Paired on the same 300 episodes per simulator (exact McNemar test), VLA-JEPA against A: MuJoCo +6 points, p = 0.078; Isaac Sim +2 points, p = 0.62. Against E30: +12 points, p = 0.0013; +7 points, p = 0.069.
- VLA-JEPA's lead comes from the four photo layouts. At the 100 held-out layouts it has none: it placed 56% in MuJoCo and 51% in Isaac Sim, against 62% and 51% for A and 71% and 54% for E30.
- Within 3.27 cm of the plate centre (the strict rule): VLA-JEPA 24% / 16%, GR00T A 22% / 22%, E30 21% / 18% (MuJoCo / Isaac Sim).
- Inference latency on one A100: VLA-JEPA p50 293.5 ms (p99 308.3 ms), GR00T N1.7 p50 203.5 ms (p99 209.1 ms). Each policy was scored with its own measured latency.
- They did not train the same way. GR00T A trained 20,000 steps on the earlier office-desk data, then 10,000 on subset A (546 episodes), with colour jitter and a 95% crop. E30 had the same first stage, then 30,000 steps on all 3,104 episodes. VLA-JEPA trained once, 20,000 steps on subset A only, with no augmentation. All used batch 16 and the same normalisation statistics. There is one training run of each policy. So this compares the models as trained here, not the architectures alone.
- On the photo-2 layouts VLA-JEPA placed more often than A on the round table and less often on the rectangular one, in both simulators. Most of its rectangular misses rest on the plate, just outside the distance we count. See [Per layout](#per-layout).
- VLA-JEPA's pretrained weights come from training on Something-Something v2, whose licence limits models trained on it to non-commercial research. The VLA-JEPA checkpoint in this report is not released. See [Licence](#licence).

## Policies

| | GR00T A | VLA-JEPA |
|---|---|---|
| Model | GR00T N1.7 (3B), embodiment `UNITREE_G1_SONIC` | VLA-JEPA (Qwen3-VL-2B, V-JEPA 2 ViT-L, world-model predictor, flow-matching action head) |
| Starting weights | `nvidia/GR00T-N1.7-3B` | `lerobot/VLA-JEPA-Pretrain` (LeRobot's copy of the authors' pretrained checkpoint) |
| Training | 20,000 steps on the earlier office-desk data, then 10,000 steps on subset A of `kiteml/g1-sonic-tables-apple` | 20,000 steps on subset A only, every weight trained (Qwen at learning rate 1e-5, the rest at 1e-4) |
| Batch, precision | 16, bf16 | 16, fp32 |
| Augmentation | 95% crop, colour jitter | none |
| Action | 40 steps (0.8 s at 50 Hz): 64 SONIC motion tokens + 7 + 7 hand joints | the same |
| Input | head camera 640x480 scaled to a 256-pixel short side, 95% crop; 46 joint and gravity values; instruction | the whole head-camera frame, resized by Qwen's image processor; the same state and instruction; in training the world model also sees every 3rd frame (8 frames, 0.42 s) |
| Checkpoint | [kiteml/g1-sonic-tables-policy-a](https://huggingface.co/kiteml/g1-sonic-tables-policy-a) | not released |

The GR00T results are the published ones from [kite-ml/g1-sonic-tables-report](https://github.com/kite-ml/g1-sonic-tables-report) (final scenes, default timing). Nothing about those runs changed. E30 is the same GR00T model as A apart from its second training stage ([kiteml/g1-sonic-tables-policy-e30](https://huggingface.co/kiteml/g1-sonic-tables-policy-e30)); its episodes are in that report's `results/episodes.jsonl`.

## Evaluation

The same 300 episodes per simulator as the two-tables report: the photo-1 and photo-2 layouts on each table (50 episodes each) and 50 held-out random layouts per table, with the same seeds. An episode counts as placed if, at the last frame, the apple rests on the plate, out of the hand, with its centre within 9.77 cm of the plate's centre. The plate's radius is 14 cm, so an apple can rest on the plate and not count. The strict rule needs the centre within 3.27 cm.

A photo layout is one scene: its 50 episodes move the apple and the plate by at most 1.5 cm each way. The held-out layouts are 50 different scenes per table.

We repeated three photo-2 episodes per table for GR00T A and VLA-JEPA. In MuJoCo the round-table repeats ended at the same distance from the plate centre to 0.1 mm. The rectangular ones differed, by up to 3.4 cm. All 12 gave the same result. Isaac Sim is not exact from run to run either.

## Results

Placed, % of episodes (95% interval):

| Simulator | GR00T A | GR00T E30 | VLA-JEPA |
|---|---|---|---|
| MuJoCo | 69% [64–74] | 64% [58–69] | 76% [71–80] |
| Isaac Sim | 64% [58–69] | 59% [53–64] | 66% [60–71] |

Paired comparison (same episode, same seed):

| Simulator | Episodes | VLA-JEPA against | Only GR00T placed | Only VLA-JEPA placed | Difference | p (exact McNemar) |
|---|---|---|---|---|---|---|
| MuJoCo | all 300 | A | 43 | 62 | +6 points | 0.078 |
| MuJoCo | all 300 | E30 | 39 | 74 | +12 points | 0.0013 |
| MuJoCo | 100 held-out | A | 23 | 17 | -6 points | 0.43 |
| MuJoCo | 100 held-out | E30 | 26 | 11 | -15 points | 0.02 |
| Isaac Sim | all 300 | A | 47 | 53 | +2 points | 0.62 |
| Isaac Sim | all 300 | E30 | 50 | 71 | +7 points | 0.069 |
| Isaac Sim | 100 held-out | A | 21 | 21 | +0 points | 1 |
| Isaac Sim | 100 held-out | E30 | 23 | 20 | -3 points | 0.76 |

200 of the 300 episodes come from the four photo scenes, so the held-out rows are the better guide to new positions.

Apple pushed 5 cm or more without being lifted, or off the table: GR00T A 18% / 20%, VLA-JEPA 10% / 17% (MuJoCo / Isaac Sim). Only 9 of these 195 apples left the table.

### Per layout

Placed, % of the 50 episodes in each layout:

| Simulator | Layouts | GR00T A | VLA-JEPA | Difference, points | p (exact McNemar) |
|---|---|---|---|---|---|
| Isaac Sim | rectangular table, 50 held-out | 50% | 46% | -4 | 0.81 |
| Isaac Sim | rectangular table, photo 1 | 94% | 98% | +4 | 0.62 |
| Isaac Sim | rectangular table, photo 2 | 46% | 24% | -22 | 0.027 |
| Isaac Sim | round table, 50 held-out | 52% | 56% | +4 | 0.84 |
| Isaac Sim | round table, photo 1 | 86% | 84% | -2 | 1 |
| Isaac Sim | round table, photo 2 | 54% | 86% | +32 | 0.0015 |
| MuJoCo | rectangular table, 50 held-out | 64% | 60% | -4 | 0.82 |
| MuJoCo | rectangular table, photo 1 | 94% | 100% | +6 | 0.25 |
| MuJoCo | rectangular table, photo 2 | 74% | 42% | -32 | 0.0015 |
| MuJoCo | round table, 50 held-out | 60% | 52% | -8 | 0.5 |
| MuJoCo | round table, photo 1 | 78% | 100% | +22 | 0.00098 |
| MuJoCo | round table, photo 2 | 46% | 100% | +54 | 1.5e-08 |

On the rectangular table's photo-2 layout, the 9.77 cm limit decides most of the result. In MuJoCo 27 of VLA-JEPA's 29 misses rest on the plate, 9.8–11.0 cm from its centre, and in Isaac Sim 31 of 38. For GR00T A it is 2 of 13 and 4 of 27, judged from the end distance. VLA-JEPA sets the apple down short of the centre on both tables: in MuJoCo it let go a median 6.9 cm from the centre on the round table and 9.9 cm on the rectangular one, and the limit falls between the two.

The p-values for the photo layouts say whether these two checkpoints differ on that one scene, not whether one model is better. VLA-JEPA's 100% on the round table's photo-2 layout doesn't carry over: on that table's held-out layouts it placed 52%.

These are 12 tests, so a single p near 0.05 is weak evidence. More rates per layout: [results/summary.csv](results/summary.csv) and [results/mcnemar.csv](results/mcnemar.csv). Every episode: [results/episodes.jsonl](results/episodes.jsonl).

## Latency

| Policy | p50 | p99 | Measured on |
|---|---|---|---|
| GR00T N1.7 | 203.5 ms | 209.1 ms | one A100 40GB, 300 requests |
| VLA-JEPA | 293.5 ms | 308.3 ms | one A100 40GB, 300 requests |

Both policies request a new 40-step chunk every 15 control steps (0.3 s) and are scored with their own latency: a chunk only takes over once it has arrived. [results/latency.csv](results/latency.csv).

## Renders

VLA-JEPA, far-apple layout (photo 2), overview camera, both simulators:

![VLA-JEPA overview](docs/eval_overview.gif)

The same episodes from the head camera, the policy's only input image:

![VLA-JEPA head camera](docs/eval_head_camera.gif)

GR00T A and VLA-JEPA on the same three episodes per table:

![MuJoCo](docs/eval_policies_p2_mujoco.gif)

![Isaac Sim](docs/eval_policies_p2_isaac.gif)

## Licence

| Part | Licence |
|---|---|
| VLA-JEPA code (`ginwind/VLA-JEPA`) | Apache-2.0; parts from starVLA keep MIT |
| VLA-JEPA pretrained weights | the model card says Apache-2.0; pretrained on Something-Something v2 and DROID |
| Something-Something v2 | Qualcomm's research-use agreement: models trained on it are for non-commercial research only |
| Qwen3-VL-2B-Instruct; V-JEPA 2 ViT-L | Apache-2.0; MIT |
| GR00T N1.7 | NVIDIA's licence for `nvidia/GR00T-N1.7-3B` |

Because of the Something-Something v2 terms, the VLA-JEPA checkpoint trained here is used for this research comparison only and is not released.

## Files

| Path | Content |
|---|---|
| `results/episodes.jsonl` | one line per episode: policy, simulator, condition, world, seed, placed, strict, lifted, knocked off (the rule above), failure mode, end distance. In `mode`, "success" means the apple stayed within the limit for 0.5 s at any time, and "dropped_in_transit" means it was let go more than 10 cm from the plate's centre, which can still be on the plate |
| `results/summary.csv` | placed, strict, lifted and knocked-off rates per policy, simulator and condition |
| `results/mcnemar.csv` | paired counts and exact McNemar p per simulator and condition |
| `results/latency.csv` | the two latency profiles |
| `docs/*.gif` | the renders above |

The scenes, datasets and GR00T policies are described in [kite-ml/g1-sonic-tables-report](https://github.com/kite-ml/g1-sonic-tables-report). The SONIC controller and GR00T N1.7 are NVIDIA's (CC-BY-4.0 and NVIDIA's model licence).

Published by [Kite](https://kiteml.com).
