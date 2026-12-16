# Awesome 2D Grid Map Fusion

A curated collection of **public datasets and papers for multi-robot 2D occupancy grid map fusion / merging** — the problem of combining the local grid maps built independently by several robots (or several sessions) into one globally consistent map, without known initial poses.

> 中文简介：多机器人二维栅格地图融合的公开数据集与代表性论文清单。数据集按「可直接用于融合实验的严格程度」分两档，每条都标注传感器、格式、真值与官方下载地址；论文按融合管线的机制分类，覆盖 2022–2026 年进展。

## Contents

- [Datasets](#datasets)
  - [Tier A — ready to use](#tier-a--ready-to-use)
  - [Tier B — usable with caveats](#tier-b--usable-with-caveats)
  - [Top 5 picks](#top-5-picks)
  - [Investigated and excluded](#investigated-and-excluded)
- [Papers](#papers)
  - [Surveys](#surveys)
  - [Feature-based map merging](#feature-based-map-merging)
  - [Probabilistic fusion & dynamic environments](#probabilistic-fusion--dynamic-environments)
  - [Collaborative SLAM systems](#collaborative-slam-systems)
  - [Descriptors, learning & generative methods](#descriptors-learning--generative-methods)
  - [Foundations](#foundations)
- [Contributing](#contributing)
- [License](#license)

## Datasets

**Tier A** = verified from a primary source (official dataset page or paper) to contain **2D laser scans + wheel/chassis odometry or pose/TF**, in **ROS `.bag`** or **CARMEN `.clf`/`.log`** format, recorded in a **medium-to-large indoor structured building** whose trajectory can be split into partially overlapping submaps. **Tier B** = usable, but with a stated caveat (custom format needing conversion, odometry derived rather than raw, smaller scale, or a key detail not stated on the official page). Where an official page does not state a value, this list says so instead of estimating.

### Tier A — ready to use

| Dataset | Institution | Scene | Laser / odometry | Format | Ground truth |
|---|---|---|---|---|---|
| [MIT Stata Center](https://projects.csail.mit.edu/stata/downloads.html) | MIT CSAIL | 10-story office building, repeated floor plans | Hokuyo UTM-30LX 40 Hz + raw wheel odometry 44 Hz | ROS bag | Poses (≈2 cm) for 17 bags |
| [CMU CoBots](http://www.cs.cmu.edu/~coral/cobot/data.html) | CMU CORAL Lab | Gates Hillman Center + Newell-Simon Hall, real robot fleet | LaserScan + Odometry (laser model not stated) | ROS bag | Localization messages + maps |
| [OpenLORIS-Scene](https://lifelong-robotic-vision.github.io/dataset/scene) | Tsinghua / Intel | Office + corridor, repeated traversals | 2D LiDAR 40 FPS, 270° FOV + base odometry 20 FPS | ROS bag | OptiTrack (office) / offline SLAM |
| [LILocBench](https://www.ipb.uni-bonn.de/html/projects/localization_benchmark/) | Univ. of Bonn | Office rooms + kitchen + hallway, long-term change | 2× SICK TIM781S 15 Hz + wheel odometry 15 Hz | ROS bag | AprilTag global-frame poses (TUM format) + occupancy map |
| [Bremen Cartesium](https://hdl.handle.net/1721.1/62263) | Univ. of Bremen | Same building, 3 runs at different times | LMS laser + odometry | CARMEN log (raw + RBPF-corrected) | Corrected logs as reference |
| [DIIGA Ancona](https://hdl.handle.net/1721.1/62259) | Univ. Politecnica delle Marche | Department floor, ≈47×47 m | Sick LMS + odometry | CARMEN log + corrected clf + map | Vasco-corrected clf |
| [ISR-FCTUC Coimbra](https://hdl.handle.net/1721.1/62280) | Univ. of Coimbra | ≈80×30 m, overlapping sequences by design | 2× SICK LMS 200 + corrected odometry | CARMEN log | Corrected odometry included |
| [GP-SLAM 2D (ZJU Indoor)](https://github.com/RuanJY/GP-SLAM-2D_dataset) | Zhejiang University | Student activity center 41×34 m + science building floor, loop corridors | Hokuyo UTM-30LX-EW 40 Hz, 270° + wheel odometry + IMU | ROS bag | Closed-loop reference (start = end) |
| [Semantic2D](https://zenodo.org/records/18350696) | Temple University / HKU | 6 indoor environments, 70 min, 82,632 scans | 2D LiDAR 20 Hz with intensity + wheel odometry / TF | ROS bag | AMCL poses, global grid map, 9-class per-point semantic labels |
| [Freiburg Building 052 / Albert-B](https://dspace.mit.edu/handle/1721.1/62291) | Univ. of Freiburg | Lab + multi-office corridors | SICK LMS 180° + wheel odometry | CARMEN log | — |

Notes:

- **MIT Stata Center** — 2.3 TB, 38 h, 42 km of driving. Repeated floors stress place recognition during fusion. Paper: Fallon et al., *IJRR* 2013, DOI 10.1177/0278364913509035.
- **CMU CoBots** — the only natively multi-robot corpus here: >130 km, 1082 deployments, >10 million laser scans over 1.5 years. "Robots" in a fusion experiment are real distinct platforms, not trajectory splits. Paper: Biswas & Veloso, *IJRR* 2013, DOI 10.1177/0278364913503892.
- **OpenLORIS-Scene** — office: 7 sequences / 225 s; corridor: 5 sequences / 679 s. Old Google Drive links are invalid; use the [Hugging Face mirror](https://huggingface.co/datasets/shixuesong/openloris-scene). The market scene has no laser data — excluded. Paper: Shi et al., ICRA 2020, arXiv:1911.05603.
- **LILocBench** — 21 sequences / 8824.9 s / 3034.8 m overall, including long-term-change and dynamics splits. Repeated similar offices create strong perceptual aliasing. Paper: Trekel et al., IROS 2025.
- **Bremen Cartesium** — three runs through the same building with partially changed objects: a ready-made multi-session merge benchmark.
- **ISR-FCTUC Coimbra** — recorded specifically as overlapping sequences to stress registration and loop closing — exactly the grid-fusion problem.
- **GP-SLAM 2D (ZJU)** — clean, lightweight closed-loop sequences from Zhejiang University; good for module validation and ablations, few sequences.
- **Semantic2D** — the only entry with per-point semantic labels (9 classes: walls, doors, furniture, pedestrians…), enabling semantic-augmented fusion experiments. Download the raw continuous rosbags, not the shuffled train/test tuples. arXiv:2409.09899.
- **Freiburg Building 052 / Albert-B** — classic CARMEN log with laser + odometry + images from the Stachniss collection (DSpace handle 1721.1/62291).

### Tier B — usable with caveats

| Dataset | Caveat |
|---|---|
| [Cartographer 2D Backpack — Deutsches Museum](https://google-cartographer-ros.readthedocs.io/en/latest/data.html) | Backpack: **no wheel odometry**, poses must be derived. Very large multi-floor halls; ~57 bags. |
| [Rawseeds — Bicocca](http://www.rawseeds.org/rs/datasets/view/6) | Custom CSV distribution (torrent); conversion required. Two connected buildings + glass bridges. |
| [COLD database](https://www.pronobis.pro/publications/ullah2007cold/) | Custom text format (`odom.tdf` / `scans.tdf`); conversion required. Freiburg + Saarbrücken parts only — Ljubljana had no laser. |
| [USC SAL200](https://hdl.handle.net/1721.1/62281) | Two tours of the same floor (clean two-submap pair); log format not stated in the record. |
| [Stanford Gates](https://hdl.handle.net/1721.1/62252) | 30-min tour, SICK LMS 200; odometry presence and log format not explicitly stated. |
| [STRANDS Care Home, Vienna](http://strands.acin.tuwien.ac.at/data.html) | >100 km over >120 days; file format / direct download not stated, access by email. |
| [MHT Building, Lincoln](https://lcas.lincoln.ac.uk/nextcloud/shared/datasets/mht_rgbd.html) | Rosbags with 2D laser + odometry, but a small office — below benchmark scale. |
| AIRLAB Polimi Indoor | SICK LMS200 rosbags from a Politecnico di Milano thesis dataset; **no public download** — email the authors. |
| [L-CAS Multisensor People](https://lcas.lincoln.ac.uk/wp/research/data-sets-software/l-cas-multisensor-people-dataset/) | HOKUYO UTM-30LX rosbags, but only ≈12 min of moving trajectory. |

### Top 5 picks

1. **CMU CoBots** — natively multi-robot, ROS bags, largest deployment count. No synthetic splitting needed.
2. **MIT Stata Center** — documented LaserScan + raw wheel-odometry topics, 42 km, ground-truth poses to quantify fusion error.
3. **Bremen Cartesium** — three CARMEN runs of the same building, raw + corrected logs: cleanest multi-session merge test in the classic corpus.
4. **ISR-FCTUC Coimbra** — overlapping sequences recorded specifically to stress registration and loop closing.
5. **OpenLORIS-Scene (corridor + office)** — modern ROS bags, repeated traversals, OptiTrack/SLAM ground truth. Runner-up: **LILocBench** if global-frame ground truth and long-term-change sequences matter more than scene size.

### Investigated and excluded

- **UTIAS MR.CLAM** — famous "multi-robot" dataset, but robots sense barcodes with cameras; **no laser scanner**.
- **ETH ASL Laser Registration** — tilting laser producing 3D point clouds; no continuous LaserScan stream or wheel odometry.
- **Freiburg Campus (fr_campus)** — outdoor.
- **OpenLORIS-Scene market scene** — laser data not available in the market bags.
- **COLD Ljubljana** — wheel encoders only, no laser.

## Papers

The fusion pipeline decomposes into five stages: **submap construction → overlap detection → relative transformation estimation → transformation verification → probabilistic fusion**. Papers below are grouped by core mechanism; most are from 2022–2026.

### Surveys

- Lajoie et al. *Towards collaborative simultaneous localization and mapping: A survey of the current research landscape.* Field Robotics, 2022.
- Yu et al. *A review on map-merging methods for typical map types in multiple-ground-robot SLAM solutions.* Sensors, 2020, 20(23): 6988.

### Feature-based map merging

- Sunil et al. *Feature-based occupancy map-merging for collaborative SLAM.* Sensors, 2023, 23(6): 3114.
- Chen & Chan. *Image preprocessing with enhanced feature matching for map merging in the presence of sensing error.* Sensors, 2023, 23(16): 7303.
- Zhang et al. *AKAZE feature-based map merging for multi-robot SLAM with unknown initial pose.* CCDC, 2022.
- Lai, Chen & Chan. *Map merging for multi-robot exploration in highly repetitive feature environments with unknown initial poses.* SSRN preprint, 2023.
- Malakouti-Khah et al. *SLAM in a multi-robot system in a dynamic environment with unknown initial correspondence.* Frontiers in Robotics and AI, 2024, 10: 1291672.

### Probabilistic fusion & dynamic environments

- Kim, Lee & Lee. *Improved TSDF-based map merging with Kalman filter and covariance intersection.* Intelligent Service Robotics, 2025, 18: 293–306.
- Kim & Lee. *Reliability-aware occupancy map merging in dynamic environments using temporal and probabilistic maps.* Automation, 2026, 7: 119.
- Wei et al. *Grid map fusion method for multiple mobile robots in large-scale packaging and printing workshops.* Sensors, 2026, 26: 5993.
- Dong et al. *MR-GMMapping: Communication efficient multi-robot mapping system via Gaussian mixture model.* IEEE RA-L, 2022, 7(2): 3294–3301.
- Bernreiter et al. *A framework for collaborative multi-robot mapping using spectral graph wavelets.* IJRR, 2024, 43(13).

### Collaborative SLAM systems

- Huang et al. *DiSCo-SLAM: Distributed Scan Context-enabled multi-robot LiDAR SLAM.* IEEE RA-L, 2022, 7(2): 1150–1157.
- Lajoie & Beltrame. *Swarm-SLAM: Sparse decentralized collaborative SLAM framework for multi-robot systems.* IEEE RA-L, 2024, 9(1): 475–482.
- Zhong et al. *DCL-SLAM: A distributed collaborative LiDAR SLAM framework for a robotic swarm.* IEEE Sensors Journal, 2024, 24(4): 4786–4797.
- Yin et al. *AutoMerge: A framework for map assembling and smoothing in city-scale environments.* IEEE T-RO, 2023, 39(5): 3686–3704.
- Stathoulopoulos et al. *FRAME: A modular framework for autonomous map merging.* IEEE Transactions on Field Robotics, 2024, 1: 1–26.
- Liu et al. *SlideSLAM: Sparse, lightweight, decentralized metric-semantic SLAM for multi-robot navigation.* IEEE T-RO, 2025, 41: 6529–6548.
- Chen, Sun & Zheng. *Fast loop closure selection method with spatiotemporal consistency for multi-robot map fusion.* Applied Sciences, 2022, 12(11): 5291.

### Descriptors, learning & generative methods

- Ma et al. *Geometric multi-session map merging with learned local descriptors.* arXiv:2512.24384, 2025.
- Zhang, Deng et al. *Deep compressed communication and application in multi-robot 2D-Lidar SLAM: An intelligent Huffman algorithm.* Sensors, 2024, 24(10): 3154.
- Achey et al. *Robust robotic exploration and mapping using generative occupancy map synthesis.* Autonomous Robots, 2026, 50: 8.
- Adekoya, Sgorbissa & Recchiuto. *HORUS: A mixed reality interface for managing teams of mobile robots.* arXiv:2506.02622, 2025.

### Foundations

- Grisetti, Stachniss & Burgard. *Improved techniques for grid mapping with Rao-Blackwellized particle filters* (GMapping). IEEE T-RO, 2007, 23(1): 34–46.
- Hess et al. *Real-time loop closure in 2D LIDAR SLAM* (Cartographer). ICRA, 2016.
- Fallon et al. *The MIT Stata Center dataset.* IJRR, 2013, 32(14).
- Shi et al. *Are we ready for service robots? The OpenLORIS-Scene datasets for lifelong SLAM.* ICRA, 2020.

## Contributing

Additions are welcome via pull request. For datasets, please include: official download URL, laser model and odometry source **as stated on the official page** (write "not stated" rather than guessing), format (ROS bag / CARMEN / custom), scene scale, and ground-truth availability. For papers: full citation with venue and year, placed under the mechanism it belongs to.

## License

[MIT](LICENSE) for this list itself. Datasets and papers remain under their own licenses — check each official page before use.
