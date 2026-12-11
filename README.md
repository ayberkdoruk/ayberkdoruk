<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1e3a5f,100:0ea5e9&height=210&section=header&text=Ayberk%20Doruk&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=Computer%20Engineering%20%C2%B7%20Autonomous%20Vehicle%20Perception%20%26%20Computer%20Vision&descAlignY=60&descSize=16" width="100%" alt="Ayberk Doruk Banner"/>

[![Focus](https://img.shields.io/badge/Focus-LiDAR%20%C2%B7%20Computer%20Vision%20%C2%B7%20ROS%202-0d1117?style=for-the-badge&labelColor=1e3a5f)](#featured-projects)
[![Team](https://img.shields.io/badge/BEUN%20OVAT-Teknofest%20Robotaksi-0d1117?style=for-the-badge&labelColor=C8102E)](https://github.com/ayberkdoruk/robotaksi-autonomy)
[![Location](https://img.shields.io/badge/ZBEU-Zonguldak%2C%20T%C3%BCrkiye-0d1117?style=for-the-badge&labelColor=334155)](#about-me)
[![Email](https://img.shields.io/badge/Email-ayberkdoruk.dev%40gmail.com-0d1117?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0ea5e9)](mailto:ayberkdoruk.dev@gmail.com)

<br>

[English](#about-me) · [Featured Projects](#-featured-projects) · [Tech Stack](#-tech-stack) · [🇹🇷 Türkçe](#-türkçe)

</div>

---

### 👋 About Me

I build perception and autonomy software for autonomous vehicles — turning raw LiDAR and camera data into real-time decisions a vehicle can act on.

As a software member of **BEUN OVAT** at **Zonguldak Bülent Ecevit University**, I develop the **ROS 2 Jazzy autonomy stack** and **YOLO26 computer vision models** for our **Teknofest Robotaksi** vehicle: real-time 3D obstacle & moving-object detection with a **RoboSense Helios 32 LiDAR**, map-based localization, pure-pursuit route following, 25-class traffic sign detection, and an operator control center.

I care about understanding *why* a system works, not just making it run — clean architecture, readable C++ / Python, and real-world validation.

---

### 🚀 Featured Projects

<table>
<tr>
<td width="48%" valign="top">
<a href="https://github.com/ayberkdoruk/robotaksi-autonomy">
  <img src="https://raw.githubusercontent.com/ayberkdoruk/robotaksi-autonomy/main/docs/images/panel_otonom_surus.png" alt="Robotaksi Autonomy — Autonomous Drive Control Center" width="100%">
</a>
<br><br>
<a href="https://github.com/ayberkdoruk/robotaksi-autonomy">
  <img src="https://raw.githubusercontent.com/ayberkdoruk/robotaksi-autonomy/main/docs/images/panel_rota_planlayici.png" alt="Robotaksi Autonomy — Point Cloud Route Planner" width="100%">
</a>
</td>
<td width="52%" valign="top">

#### 🚗 [Robotaksi Autonomy](https://github.com/ayberkdoruk/robotaksi-autonomy)

**ROS 2 Jazzy autonomy stack** (`C++17` nodes + `PyQt5` operator UI) for a Teknofest Robotaksi competition vehicle.

- 🛑 **Real-time obstacle decision** — `STOP / CAUTION / SAFE` in the vehicle corridor from Helios 32 point clouds, moving-object tracking, and LiDAR odometry
- 🧭 **Dual driving modes** — *Corridor mode* (drive straight, stop for obstacles, resume when clear) & *Route mode* (NDT map localization + pure pursuit route following)
- 🗺️ **Map pipeline** — on-vehicle SLAM recording (MCAP), GPU/CUDA map extraction with GLIM, and interactive route drawing
- 🔌 **Fail-safe vehicle link** — Teensy USB throttle/brake/steering interface with RC manual override and stale-sensor braking
- 🖥️ **4-Tab Control Center** — Autonomous Drive, SLAM Recording, Route Planner, and Vehicle Settings with 3D vehicle preview

![C++17](https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS%202%20Jazzy-22314E?style=flat-square&logo=ros&logoColor=white)
![PCL](https://img.shields.io/badge/PCL-F47C20?style=flat-square)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white)

</td>
</tr>
<tr>
<td width="48%" valign="top">
<a href="https://github.com/ayberkdoruk/yolo26-traffic-sign-detection">
  <img src="https://raw.githubusercontent.com/ayberkdoruk/yolo26-traffic-sign-detection/main/results/val_batch0_pred.jpg" alt="YOLO26 Traffic Sign Detection — Validation Predictions" width="100%">
</a>
<br><br>
<a href="https://github.com/ayberkdoruk/yolo26-traffic-sign-detection">
  <img src="https://raw.githubusercontent.com/ayberkdoruk/yolo26-traffic-sign-detection/main/results/results.png" alt="YOLO26 Training and Validation Curves" width="100%">
</a>
</td>
<td width="52%" valign="top">

#### 🚦 [YOLO26 Traffic Sign Detection](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection)

**Real-time 25-class Turkish traffic sign & traffic light detector** trained with **YOLO26s** for autonomous driving perception.

- 🎯 **High accuracy** — **98.40% mAP@50**, **95.28% mAP@50-95**, **99.02% Precision**, and **96.42% Recall** on validation data
- 🛑 **25 classes** — covers regulatory signs (`dur`, `tasitgiremez`, `sagnot`, `solnot`, `parkedilemez`, `kavsak`, `yayagecidi`), traffic lights (`kirmizi_isik`, `yesil_isik`), and track markers (`zduba`, `ztunel`)
- ⚙️ **Direction-aware training** — `640×640`, 100 epochs, AMP mixed precision, with horizontal flip disabled (`fliplr=0.0`) to preserve directional sign semantics
- 📦 **Ready to run** — includes `best.pt` weights (`20.3 MB`), CLI inference script (`predict.py`) for image/video/webcam, and full evaluation curves

![YOLO26](https://img.shields.io/badge/YOLO26s-0ea5e9?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![mAP50](https://img.shields.io/badge/mAP%4050-98.4%25-22c55e?style=flat-square)

</td>
</tr>
</table>

---

### 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Languages** | ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Robotics & Perception** | ![ROS 2](https://img.shields.io/badge/ROS%202%20Jazzy-22314E?style=flat-square&logo=ros&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![PCL](https://img.shields.io/badge/PCL-F47C20?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) |
| **Deep Learning & Vision** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Ultralytics](https://img.shields.io/badge/YOLO26%20%2F%20Ultralytics-0ea5e9?style=flat-square) |
| **Sensors & Hardware** | ![LiDAR](https://img.shields.io/badge/RoboSense%20Helios%2032-LiDAR-333333?style=flat-square) ![ZED 2](https://img.shields.io/badge/ZED%202-Stereo%20Camera-333333?style=flat-square) ![Teensy](https://img.shields.io/badge/Teensy-Microcontroller-333333?style=flat-square) |
| **Tools & Environment** | ![Qt](https://img.shields.io/badge/Qt%20%2F%20PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu%2024.04-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

### 🔭 Currently Working On

- 🚙 On-vehicle field tests of the full **Robotaksi Autonomy** pipeline (validated on the desk with real LiDAR recordings)
- 🚦 Integrating the **YOLO26 traffic sign detector** into the real-time ROS 2 perception pipeline
- 🛣️ Curved obstacle corridor following the planned route in turns & obstacle avoidance planning
- 📚 Deepening modern C++ fundamentals and writing clean, well-documented, testable robotics software

### 🤝 Open To

Internships and Erasmus opportunities in **robotics, autonomous vehicle perception, and computer vision** — feel free to reach out at [ayberkdoruk.dev@gmail.com](mailto:ayberkdoruk.dev@gmail.com).

---

### 🇹🇷 Türkçe

<details>
<summary><strong>Türkçe profil özeti için tıklayın</strong></summary>

<br>

#### Merhaba, ben Ayberk Doruk

**Zonguldak Bülent Ecevit Üniversitesi Bilgisayar Mühendisliği** öğrencisiyim. Otonom araçlar için algılama ve bilgisayarlı görü yazılımları geliştiriyorum — ham LiDAR ve kamera verisini aracın gerçek zamanlı uygulayabileceği kararlara dönüştürüyorum.

**BEUN OVAT** otonom araç ekibinde yazılım tarafında, **Teknofest Robotaksi** aracımız için **ROS 2 Jazzy** otonom sürüş yığınını ve **YOLO26** tabanlı trafik tabelası algılama sistemini geliştiriyorum.

#### Öne Çıkan Projeler

1. **[Robotaksi Autonomy](https://github.com/ayberkdoruk/robotaksi-autonomy)** (`C++17`, `ROS 2 Jazzy`, `PCL`, `CUDA`, `PyQt5`)
   - RoboSense Helios 32 LiDAR ile gerçek zamanlı `DUR / DİKKAT / GÜVENLİ` engel kararı, hareketli nesne takibi ve LiDAR odometrisi
   - Harita üzerinde NDT konum bulma, Pure Pursuit rota takibi, GLIM ile harita çıkarma ve 4 sekmeli PyQt5 operatör kontrol merkezi
   - Teensy USB araç kontrol bağlantısı ve sensör kopması durumunda güvenli frenleme

2. **[YOLO26 Traffic Sign Detection](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection)** (`YOLO26s`, `PyTorch`, `Python`, `OpenCV`)
   - Otonom sürüş algılama sistemi için 25 sınıflı Türkçe trafik tabelası ve trafik ışığı algılama modeli
   - Doğrulama setinde **%98.40 mAP@50**, **%95.28 mAP@50-95** ve **%99.02 Precision**
   - Hazır `best.pt` ağırlık dosyası, komut satırı çıkarım scripti (`predict.py`) ve tüm eğitim metrik grafikleri

#### Şu An Üzerinde Çalıştıklarım

- Tüm otonom sürüş yığınını araç üzerinde saha testlerinden geçirmek
- YOLO26 tabela algılama modelini gerçek zamanlı ROS 2 algılama hattına entegre etmek
- Virajda rotayı izleyen kavisli engel koridoru ve engelden kaçınma planlaması

Robotik, otonom araç algılama ve bilgisayarlı görü alanlarında **staj ve Erasmus** fırsatlarına açığım. İletişim: [ayberkdoruk.dev@gmail.com](mailto:ayberkdoruk.dev@gmail.com)

</details>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e3a5f,100:0d1117&height=90&section=footer" width="100%" alt="Footer"/>
</div>
