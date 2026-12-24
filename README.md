# CaLiCaNet-T interactive demo

Source of https://calicanet-t.github.io, the demo accompanying the paper "Towards Generalizable and Explainable
End-to-End Sensor Self-Calibration for Safer Vehicle Perception" by Arya Rachman, Jürgen Seiler, and André Kaup.

- Code: https://github.com/aryasenna/CaLiCaNet-T
- Weights: https://huggingface.co/aryasenna/CaLiCaNet-T

## Data and licenses

No single license covers this repository. For non-commercial use only, not for use in vehicles. The dataset providers do
not endorse this work.

**Scenes.** The `demo_*.json` files contain camera images and LiDAR scans from:

- KITTI (`demo_K*.json`), https://www.cvlibs.net/datasets/kitti/. License: CC BY-NC-SA 3.0,
  https://creativecommons.org/licenses/by-nc-sa/3.0/. A. Geiger, P. Lenz, C. Stiller, R. Urtasun, "Vision meets
  Robotics: The KITTI Dataset", IJRR 2013.
- nuScenes (`demo_N*.json`), https://www.nuscenes.org. License: CC BY-NC-SA 4.0,
  https://creativecommons.org/licenses/by-nc-sa/4.0/, and the terms at https://www.nuscenes.org/terms-of-use.
  H. Caesar et al., "nuScenes: A Multimodal Dataset for Autonomous Driving", CVPR 2020.
- Waymo Open Dataset (`demo_W*.json`), Waymo LLC, https://www.waymo.com/open, 2019-2025. License: Waymo
  Dataset License Agreement for Non-Commercial Use, https://waymo.com/open/terms.

Changes to the original data: images re-encoded as JPEG, LiDAR scans reduced to at most 80,000 points and transformed to
the camera frame, simulated miscalibrations and the outputs of our network added.

**Network.** The results come from a network trained on KITTI, nuScenes and the Waymo Open Dataset. This demo was made
using the Waymo Open Dataset, provided by Waymo LLC under the Waymo Dataset License Agreement for Non-Commercial Use,
available at https://waymo.com/open/terms, and your access and use of such work are governed by the terms and conditions
therein.

**Files in `vendor/`.** three.js (MIT, `vendor/three-LICENSE.txt`) and the Latin Modern fonts (GUST Font License,
`vendor/fonts/GUST-FONT-LICENSE.txt`). The logos belong to FAU and its Chair of Multimedia Communications and Signal
Processing and are not licensed here.
