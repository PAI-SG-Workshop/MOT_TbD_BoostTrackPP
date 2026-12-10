<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-workshop.github.io/#repo-mot_tbd_boosttrackpp)
- [Statera Workshop Portal](https://statera-workshop.github.io/)
<!-- PAI-SG-LINKS:END -->

# MOT_TbD_BoostTrackPP

**BoostTrack++** - online multi-object tracking by detection on
KITTI-MOTS (box level, car / pedestrian).

- Paper: Stanojevic and Todorovic, arXiv 2408.13003; official code: `vukasin-stanojevic/BoostTrack`
- Principle: BoostTrack + rich similarity, soft BIoU and varying threshold (the repository default)
- Implementation: common/mot/trackers_v12.py (`boosttrackpp`)
- Verification: **Full verification** (MOT v1.2 protocol).

### Results (BoostTrack++, KITTI-MOTS val, full verification)

| run | HOTA | DetA | AssA | MOTA | IDF1 | IDSW | car HOTA | pedestrian HOTA | tracker ms | causal |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cascade_rcnn_reid | **0.596** | 0.538 | 0.665 | 0.633 | 0.758 | 55 | 0.664 | 0.529 | 3.16 | OK |
| libra_rcnn_reid | **0.587** | 0.537 | 0.647 | 0.628 | 0.752 | 75 | 0.668 | 0.506 | 3.41 | OK |
| faster_rcnn_reid | **0.553** | 0.504 | 0.613 | 0.610 | 0.722 | 79 | 0.650 | 0.457 | 3.36 | OK |
| dynamic_rcnn_reid | **0.551** | 0.512 | 0.596 | 0.615 | 0.717 | 75 | 0.635 | 0.467 | 3.31 | OK |
| atss_reid | **0.537** | 0.482 | 0.604 | 0.574 | 0.703 | 63 | 0.634 | 0.441 | 3.44 | OK |
| gfl_reid | **0.507** | 0.439 | 0.587 | 0.516 | 0.652 | 57 | 0.611 | 0.402 | 3.16 | OK |
| v6_reid | **0.494** | 0.426 | 0.577 | 0.520 | 0.648 | 52 | 0.618 | 0.369 | 3.04 | OK |
| retinanet_reid | **0.491** | 0.438 | 0.554 | 0.524 | 0.656 | 63 | 0.593 | 0.390 | 3.22 | OK |
| tood_reid | **0.482** | 0.434 | 0.538 | 0.509 | 0.623 | 65 | 0.620 | 0.344 | 3.04 | OK |
| fcos_reid | **0.480** | 0.413 | 0.564 | 0.489 | 0.621 | 44 | 0.598 | 0.362 | 3.44 | OK |
| ppyoloe_reid | **0.467** | 0.411 | 0.539 | 0.489 | 0.601 | 59 | 0.639 | 0.296 | 3.30 | OK |
| rtmdet_reid | **0.456** | 0.396 | 0.529 | 0.479 | 0.602 | 42 | 0.614 | 0.298 | 3.04 | OK |
| x_reid | **0.447** | 0.381 | 0.530 | 0.460 | 0.593 | 49 | 0.597 | 0.298 | 2.91 | OK |
| x2_reid | **0.444** | 0.385 | 0.516 | 0.463 | 0.594 | 49 | 0.609 | 0.278 | 3.12 | OK |
| v9_reid | **0.433** | 0.363 | 0.519 | 0.426 | 0.553 | 44 | 0.593 | 0.272 | 2.91 | OK |
| v10_reid | **0.432** | 0.364 | 0.519 | 0.440 | 0.563 | 41 | 0.584 | 0.279 | 2.77 | OK |
| deformable_detr_reid | **0.431** | 0.371 | 0.504 | 0.442 | 0.584 | 53 | 0.536 | 0.326 | 3.14 | OK |
| v12_reid | **0.422** | 0.336 | 0.535 | 0.394 | 0.534 | 52 | 0.561 | 0.282 | 2.90 | OK |
| v8_reid | **0.419** | 0.350 | 0.508 | 0.418 | 0.541 | 42 | 0.592 | 0.245 | 2.83 | OK |
| v11_reid | **0.405** | 0.331 | 0.506 | 0.392 | 0.513 | 44 | 0.595 | 0.215 | 2.83 | OK |
| centernet_reid | **0.381** | 0.308 | 0.476 | 0.378 | 0.514 | 40 | 0.504 | 0.259 | 2.99 | OK |
| v26_reid | **0.370** | 0.312 | 0.446 | 0.378 | 0.486 | 50 | 0.581 | 0.159 | 2.90 | OK |
| v13_reid | **0.350** | 0.291 | 0.439 | 0.346 | 0.436 | 49 | 0.579 | 0.121 | 2.83 | OK |
| fairmot | **0.349** | 0.297 | 0.412 | 0.363 | 0.464 | 83 | 0.487 | 0.211 | 3.13 | OK |
| v1_reid | **0.305** | 0.269 | 0.351 | 0.329 | 0.414 | 96 | 0.429 | 0.182 | 2.93 | OK |
| ssd_reid | **0.257** | 0.216 | 0.321 | 0.254 | 0.332 | 24 | 0.508 | 0.007 | 2.71 | OK |

Latency in this table: RTX 4090 server (CPU tracker time for tracking-by-detection); the v1.0 tables use an RTX 4070
Laptop GPU, so compare ms values only within one machine.

## Verification history

| date | code | step |
| --- | --- | --- |
| 2026-12-09 | v12_03 | ported after the official code; `tools/mot/check_port.py` (official tracker class vs port, random detection streams): ids and boxes identical frame by frame |
| 2026-12-09 | v12_05 | zero ReID features no longer give NaN |
| 2026-12-10 | v12_13 | max_age 30 (GeneralSettings) |
| 2026-12-10 | v12_18 | full results in `results/` (26 run(s)), causality check OK on every run |

Deviations from the official code: as BoostTrack.

## Precise verification (to do when the budget allows)

This repository was published after a minimal check. The full protocol of the MOT series:

```bash
MODE=full bash jobs/run_min.sh boosttrackpp          # all 26 detector runs (v1.0 protocol), CPU only
python tools/mot/run_tracker.py --source kittimots --dets dets/<det>.npz --trackers boosttrackpp --score-thr 0.5
python tools/mot/check_port.py boosttrackpp --official <official clone> --seqs 100 --frames 300
```

Cost: CPU job (tracker only): about 6-12 h on 1 core for 26 detectors; a GPU (H100 or other) is not needed. Latency for the v1.0 tables: re-time on the RTX 4070 Laptop GPU reference machine.
After the full run, rebuild this repository with `tools/mot/build_repo_v12.py` (the README switches to
"full verification" automatically when the full results are present).

## Protocol (all MOT_* repositories)

- Online / causal only: the output of frame t must not change when later frames are removed (checked on every run).
- Detectors (tracking-by-detection): 1216 x 384 input, trained from scratch on KITTI-MOTS train (12 sequences),
  30 epochs, Adam 1e-4, effective batch 8, seed 777 (*Physical AI Object Detection* series).
- Metrics: HOTA / DetA / AssA (TrackEval pinned at 12c8791, car / pedestrian mean), MOTA, IDF1, IDSW.
- Official default parameters; frame-based values given for 30 fps are scaled to 10 fps (`[Unified]`).

## Data: KITTI-MOTS (box level, val = 9 sequences, 2,981 frames)

KITTI tracking images (21 training sequences) with instance / track annotations; boxes = tight boxes of the masks,
classes car and pedestrian, ignore regions (id 10000) neither rewarded nor penalised. The annotations are taken from
the **KITTI-STEP** panoptic maps (same sequences and split, car / person instances merged from KITTI-MOTS; frames,
track counts and pedestrian masks match the KITTI-MOTS paper, car masks differ by 39 of 26,899).

```bash
bash tools/mot/get_kitti_mots.sh            # KITTI tracking images + annotations (KITTI-STEP fallback)
python tools/mot/kittimots_to_voc.py        # VOC-layout copy with tracks + count report
UNIFIED_IMAGE_DATASET=kittimots python tools/mot/count_loader.py     # counts as the loaders read them
```

**Licence of the data and of every trained weight here: KITTI / KITTI-MOTS / KITTI-STEP are CC BY-NC-SA 3.0
(non-commercial).**

## Usage

```bash
pip install -r requirements.txt
pip install "git+https://github.com/JonathonLuiten/TrackEval.git@12c8791b303e0a0b50f753af204249e622d0281a"
python tools/mot/run_tracker.py --source kittimots --dets dets/cascade_rcnn_reid.npz --trackers boosttrackpp --causal
# detections (+ ReID features): Release of Statera-Workshop/MOT_Detectors_KITTIMOTS -> dets/
bash jobs/run_min.sh boosttrackpp           # the minimal verification of this repository
```

`jobs/*.sh` are the server scripts of the runs (comments in Korean; paths below `$MOT_ROOT`).

## Files

```
common/mot/               trackers (trackers.py v1.0, trackers_v12.py v1.2), core, evaluation, ReID
tools/mot/run_tracker.py  run / time / evaluate trackers on saved detections (+ causality check)
tools/mot/check_port.py
jobs/run_min.sh
results/                  evaluation JSON of this repository
THIRD_PARTY.md            sources and licences
```

## Global Collaboration

Hills Robotics is currently participating in multiple projects in Korea and internationally.

We are actively interested in building relationships with organizations that can complement our technology with global sales networks, distribution channels, system integration capabilities, manufacturing ecosystems, AI infrastructure, robotics technologies, research capabilities, or strategic investment.

Several technology and business collaborations are already underway. Some partners, projects, system architectures, and commercial programs cannot be publicly disclosed because they are subject to confidentiality and business agreements.

We believe that the emerging Physical AI ecosystem cannot be built by a single company.
It requires a global network connecting robotics companies, AI researchers, semiconductor and computing companies, sensor manufacturers, software developers, universities, system integrators, industrial customers, investors, and global distribution partners.

We have now begun our serious exploration of the Physical AI frontier, and we welcome connections with people and organizations who want to build this ecosystem together.

## Research, Contribution, and Donation

The repositories of the Statera Working Group are intended to contribute to the broader technical discussion around Physical AI.

Researchers, engineers, developers, companies, universities, and independent contributors interested in these subjects are welcome to connect with us.

If you would like to collaborate on Physical AI or autonomous robotics, participate in research or technology development, discuss international business cooperation, propose technology or platform integration, contribute technical knowledge, or support this GitHub knowledge initiative through sponsorship or donation, please contact us.

## Contact

**Richard Minsoo Go**
Head of AI, Hills Robotics
Statera Working Group

Personal / Research Contact:
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

Hills Robotics / Business Contact:
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

Hills Robotics:
https://hillslogis.com/

For inquiries regarding next-generation outdoor autonomous robotic platforms, Physical AI Spider Grid, Intelligence Cabinet, Edge AI, or On-Premise AI architectures that are not yet publicly presented on the company website, please contact us directly.
