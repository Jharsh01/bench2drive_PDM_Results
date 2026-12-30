# PDM-Lite on Bench2Drive: Expert Driving Results

Results of **PDM-Lite**, run as the **expert driver** on the 220 closed-loop routes of **Bench2Drive** in CARLA. Every route has its scores, logs, trajectory and video.

## Background

**PDM-Lite** is a rule-based planner for CARLA Leaderboard 2.0, released with DriveLM. It is a *privileged* expert: it reads ground-truth simulator state instead of sensor data. It uses the Intelligent Driver Model and a kinematic bicycle model to choose its speed and avoid collisions, and it is commonly used to generate training data for end-to-end driving models.

**SimLingo** is a vision-only driving model that also handles language tasks, trained on data collected with PDM-Lite. Its repository includes the PDM-Lite expert and a copy of Bench2Drive. This run uses both; the SimLingo model itself is not evaluated here.

## The run

PDM-Lite was run unmodified on 27 October 2026, once per route.

| Metric | Value |
|---|---:|
| Driving score | **97.04** |
| Success rate | **92.4 %** (195/211) |
| Mean route completion | 99.4 % |
| Routes with a result | 211 of 220 |

The scores cover the 211 routes with a result. The other nine (19, 23, 32, 41, 52, 91, 112, 184, 193) crashed for technical reasons and are left out, so these scores are not directly comparable with published 220-route results.

See the [summary](pdm_lite/summary.md) for scores by scenario and the unsuccessful routes, [routes.csv](pdm_lite/routes.csv) for one row per route, and the [PDF report](pdm_lite/pdm_lite_bench2drive_report.pdf) for more detail.

## What each route has

Each route has a folder, `pdm_lite/<route>_<Scenario>/`:

| File | Contents |
|---|---|
| `summary.md` | Score, infractions, speeds and what the planner reacted to |
| `video.mp4` | Chase-camera video |
| `map.png` | Planned route and driven path, coloured by speed |
| `steps.csv` | Position, speed, target speed, controls and hazard flags at 20 Hz |
| `route.json` | Town and planned route points |
| `result.json` | Raw leaderboard result |
| `leaderboard.log` | Evaluator output |

Folders of the nine crashed routes are incomplete.

## Credits

| Work | Role here | Authors |
|---|---|---|
| [PDM-Lite](https://github.com/OpenDriveLab/DriveLM/tree/DriveLM-CARLA/pdm_lite) | The expert that drove every route. Released with DriveLM; its authors ask that the DriveLM paper be cited. | Sima, Renz, Chitta, Chen, Zhang, Xie, Beißwenger, Luo, Geiger, Li |
| [Bench2Drive](https://github.com/Thinklab-SJTU/Bench2Drive) | Routes, scenarios, evaluation protocol and metrics | Jia, Yang, Li, Zhang, Yan |
| [PDM](https://github.com/autonomousvision/tuplan_garage) | The nuPlan planner family from which PDM-Lite takes its name | Dauner, Hallgarten, Geiger, Chitta |
| [CARLA Garage](https://github.com/autonomousvision/carla_garage) | Codebase acknowledged by PDM-Lite, and the related study of driving datasets | Zimmerlin, Beißwenger, Jaeger, Geiger, Chitta |
| [SimLingo](https://github.com/RenzKa/simlingo) | Source of the PDM-Lite code and the Bench2Drive evaluation code used for this run | Renz, Chen, Arani, Sinavski |
| [CARLA](https://github.com/carla-simulator/carla) | Simulator | Dosovitskiy, Ros, Codevilla, López, Koltun |

This repository is an independent evaluation and is not affiliated with or endorsed by these projects.

### Citation

Please cite at least DriveLM (for PDM-Lite) and Bench2Drive:

```bibtex
@inproceedings{sima2025drivelm,
  title={DriveLM: Driving with Graph Visual Question Answering},
  author={Sima, Chonghao and Renz, Katrin and Chitta, Kashyap and Chen, Li and Zhang, Hanxue and Xie, Chengen and Bei{\ss}wenger, Jens and Luo, Ping and Geiger, Andreas and Li, Hongyang},
  booktitle={European Conference on Computer Vision},
  pages={256--274},
  year={2025},
  organization={Springer}
}

@inproceedings{jia2024bench,
  title={Bench2Drive: Towards Multi-Ability Benchmarking of Closed-Loop End-To-End Autonomous Driving},
  author={Jia, Xiaosong and Yang, Zhenjie and Li, Qifeng and Zhang, Zhiyuan and Yan, Junchi},
  booktitle={NeurIPS 2024 Datasets and Benchmarks Track},
  year={2024}
}
```

<details>
<summary>BibTeX for PDM, CARLA Garage, SimLingo and CARLA</summary>

```bibtex
@inproceedings{Dauner2023CORL,
  title={Parting with Misconceptions about Learning-based Vehicle Motion Planning},
  author={Dauner, Daniel and Hallgarten, Marcel and Geiger, Andreas and Chitta, Kashyap},
  booktitle={Conference on Robot Learning (CoRL)},
  year={2023}
}

@article{Zimmerlin2024ArXiv,
  title={Hidden Biases of End-to-End Driving Datasets},
  author={Zimmerlin, Julian and Bei{\ss}wenger, Jens and Jaeger, Bernhard and Geiger, Andreas and Chitta, Kashyap},
  journal={arXiv.org},
  volume={2412.09602},
  year={2024}
}

@inproceedings{Renz2025cvpr,
  title={SimLingo: Vision-Only Closed-Loop Autonomous Driving with Language-Action Alignment},
  author={Renz, Katrin and Chen, Long and Arani, Elahe and Sinavski, Oleg},
  booktitle={Conference on Computer Vision and Pattern Recognition (CVPR)},
  year={2025}
}

@inproceedings{Dosovitskiy17,
  title={{CARLA}: {An} Open Urban Driving Simulator},
  author={Dosovitskiy, Alexey and Ros, German and Codevilla, Felipe and L{\'o}pez, Antonio and Koltun, Vladlen},
  booktitle={Proceedings of the 1st Annual Conference on Robot Learning},
  pages={1--16},
  year={2017}
}
```

</details>
