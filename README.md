<div align="center">

<a href="https://github.com/ayberkdoruk">
  <img src="assets/hero-banner.gif" alt="Ayberk Doruk — Autonomous Vehicle Perception, LiDAR, ROS 2 & YOLO26" width="100%">
</a>

<br><br>

[![BEUN OVAT](https://img.shields.io/badge/BEUN%20OVAT-Teknofest%20Robotaksi-ef4444?style=for-the-badge&labelColor=0f172a)](https://github.com/ayberkdoruk/robotaksi-autonomy)
[![YOLO26](https://img.shields.io/badge/YOLO26s-98.4%25%20mAP%4050-22c55e?style=for-the-badge&labelColor=0f172a)](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection)
[![ROS 2](https://img.shields.io/badge/ROS%202%20Jazzy-C%2B%2B17%20%2F%20Python-38bdf8?style=for-the-badge&labelColor=0f172a)](#tech-stack)
[![Email](https://img.shields.io/badge/Contact-ayberkdoruk.dev%40gmail.com-818cf8?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0f172a)](mailto:ayberkdoruk.dev@gmail.com)

<br>

**[Pipeline](#-how-it-all-connects) &nbsp;·&nbsp; [Featured Projects](#-featured-projects) &nbsp;·&nbsp; [Tech Stack](#-tech-stack) &nbsp;·&nbsp; [Now](#-currently-building) &nbsp;·&nbsp; [🇹🇷 Türkçe](#-türkçe)**

</div>

---

### ⚡ Who I Am

I turn **raw LiDAR point clouds and camera frames** into **real-time autonomous driving decisions**.

I'm a Computer Engineering student at **Zonguldak Bülent Ecevit University** and a software developer at **BEUN OVAT** (our **Teknofest Robotaksi** autonomous vehicle team). My work sits right where **C++ robotics**, **3D LiDAR perception**, and **deep learning computer vision** meet — focused on clean architecture, low latency, and real-world track testing.

<div align="center">

| 🎯 `98.4% mAP@50` | 📡 `Helios 32 LiDAR` | ⚙️ `ROS 2 Jazzy` | 🖥️ `4-Tab Control UI` |
| :---: | :---: | :---: | :---: |
| 25-class YOLO26s sign detector | Real-time 3D obstacle & NDT stack | C++17 & Python autonomy nodes | Live telemetry, SLAM & route planner |

</div>

---

### 🔄 How It All Connects

<div align="center">
  <img src="assets/perception-pipeline.gif" alt="Autonomous Vehicle Perception and Control Pipeline" width="100%">
</div>

---

### 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ayberkdoruk/yolo26-traffic-sign-detection">
  <img src="assets/yolo26-showcase.gif" alt="YOLO26 Traffic Sign Detection Live Showcase" width="100%">
</a>
<br><br>
<div align="center">
  <a href="https://github.com/ayberkdoruk/yolo26-traffic-sign-detection">
    <img src="https://img.shields.io/badge/Explore%20Repo-yolo26--traffic--sign--detection-0ea5e9?style=for-the-badge&logo=github" alt="Explore YOLO26 Repo">
  </a>
</div>
</td>
<td width="50%" valign="top">

#### 🚦 [YOLO26 Traffic Sign Detection](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection)

Real-time **25-class Turkish traffic sign & traffic light detector** trained with **YOLO26s** for autonomous vehicle perception.

- 🎯 **98.40% mAP@50** · **95.28% mAP@50-95** · **99.02% Precision**
- 🛑 **25 classes** — regulatory signs (`dur`, `tasitgiremez`, `sagnot`, `solnot`, `kavsak`, `yayagecidi`), traffic lights (`kirmizi_isik`, `yesil_isik`), and track markers (`zduba`, `ztunel`)
- 🧭 **Direction-safe training** — `640×640`, 100 epochs, AMP mixed precision, `fliplr=0.0` so left/right signs never lose meaning
- ⚡ **Plug & play** — includes `best.pt` (`20.3 MB`), `predict.py` CLI for image/video/webcam, and full evaluation curves

![YOLO26s](https://img.shields.io/badge/YOLO26s-0ea5e9?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ayberkdoruk/robotaksi-autonomy">
  <img src="https://raw.githubusercontent.com/ayberkdoruk/robotaksi-autonomy/main/docs/images/panel_otonom_surus.png" alt="Robotaksi Autonomy — Autonomous Drive Control Center" width="100%">
</a>
<br><br>
<a href="https://github.com/ayberkdoruk/robotaksi-autonomy">
  <img src="https://raw.githubusercontent.com/ayberkdoruk/robotaksi-autonomy/main/docs/images/panel_rota_planlayici.png" alt="Robotaksi Autonomy — Point Cloud Route Planner" width="100%">
</a>
<br><br>
<div align="center">
  <a href="https://github.com/ayberkdoruk/robotaksi-autonomy">
    <img src="https://img.shields.io/badge/Explore%20Repo-robotaksi--autonomy-22c55e?style=for-the-badge&logo=github" alt="Explore Robotaksi Repo">
  </a>
</div>
</td>
<td width="50%" valign="top">

#### 🚗 [Robotaksi Autonomy](https://github.com/ayberkdoruk/robotaksi-autonomy)

Full **ROS 2 Jazzy autonomy stack** (`C++17` nodes + `PyQt5` operator control center) built for a Teknofest Robotaksi competition vehicle.

- 🛑 **Real-time 3D obstacle decision** — `STOP / CAUTION / SAFE` corridor evaluation from Helios 32 point clouds, moving-object tracking & LiDAR odometry
- 🧭 **Dual driving modes** — corridor straight-drive mode & NDT map localization + Pure Pursuit route following
- 🗺️ **End-to-end mapping** — on-vehicle MCAP SLAM recording, GPU/CUDA map extraction with GLIM, and interactive route drawing
- 🔌 **Fail-safe hardware link** — Teensy USB throttle/brake/steering control with RC manual override and automatic stale-sensor braking
- 🖥️ **4-Tab Operator UI** — Autonomous Drive, SLAM Recording, Route Planner & Vehicle Settings with 3D vehicle visualization

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS%202%20Jazzy-22314E?style=flat-square&logo=ros&logoColor=white)
![PCL](https://img.shields.io/badge/PCL-F47C20?style=flat-square)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white)

</td>
</tr>
</table>

---

### 🛠️ Tech Stack

| Domain | Stack |
| :--- | :--- |
| **Languages** | ![C++](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Robotics & 3D** | ![ROS 2](https://img.shields.io/badge/ROS%202%20Jazzy-22314E?style=flat-square&logo=ros&logoColor=white) ![PCL](https://img.shields.io/badge/PCL-F47C20?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) ![GLIM](https://img.shields.io/badge/GLIM%20SLAM-1e3a5f?style=flat-square) |
| **Computer Vision & AI** | ![YOLO26](https://img.shields.io/badge/YOLO26%20%2F%20Ultralytics-0ea5e9?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) |
| **Sensors & Embedded** | ![LiDAR](https://img.shields.io/badge/RoboSense%20Helios%2032-334155?style=flat-square) ![ZED 2](https://img.shields.io/badge/ZED%202%20Stereo-334155?style=flat-square) ![Teensy](https://img.shields.io/badge/Teensy%20MCU-334155?style=flat-square) |
| **Tools & OS** | ![PyQt5](https://img.shields.io/badge/Qt%20%2F%20PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu%2024.04-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

### 🔥 Currently Building

- 🚙 **Field-testing** the full `robotaksi-autonomy` stack on the vehicle (after validating on real LiDAR recordings)
- 🚦 **Integrating YOLO26** traffic sign detection directly into the live ROS 2 perception pipeline
- 🛣️ **Curved obstacle corridor** that bends along the planned route in turns + obstacle avoidance planning
- 🧠 **Sharpening modern C++** architecture, performance, and clean testing practices

---

### 🇹🇷 Türkçe

<details>
<summary><strong>Türkçe profil özeti için tıklayın</strong></summary>

<br>

**Merhaba, ben Ayberk Doruk!** Zonguldak Bülent Ecevit Üniversitesi Bilgisayar Mühendisliği öğrencisiyim ve **BEUN OVAT** (Teknofest Robotaksi) takımında otonom araç yazılımı geliştiriyorum.

Ham **LiDAR nokta bulutlarını** ve **kamera görüntülerini** gerçek zamanlı sürüş kararlarına dönüştüren algılama ve kontrol sistemleri üzerine çalışıyorum:

- 🚦 **[YOLO26 Traffic Sign Detection](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection)** — 25 sınıflı Türkçe trafik tabelası ve trafik ışığı algılama modeli (**%98.40 mAP@50**, **%95.28 mAP@50-95**, **%99.02 Precision**). Hazır `best.pt` ağırlıkları ve `predict.py` aracıyla birlikte.
- 🚗 **[Robotaksi Autonomy](https://github.com/ayberkdoruk/robotaksi-autonomy)** — ROS 2 Jazzy (`C++17` + `PyQt5`) otonom sürüş yığını: Helios 32 LiDAR ile `DUR / DİKKAT / GÜVENLİ` engel kararı, GLIM haritalama, NDT konum bulma, Pure Pursuit rota takibi, Teensy USB araç kontrolü ve 4 sekmeli operatör arayüzü.

Robotik, otonom araç algılama ve bilgisayarlı görü alanlarında **staj ve Erasmus** fırsatlarına açığım. İletişim: **[ayberkdoruk.dev@gmail.com](mailto:ayberkdoruk.dev@gmail.com)**

</details>

<br>

<div align="center">
  <a href="mailto:ayberkdoruk.dev@gmail.com">
    <img src="assets/footer-pulse.gif" alt="Open to Robotics & Computer Vision Internships — Zonguldak, Türkiye" width="100%">
  </a>
</div>
