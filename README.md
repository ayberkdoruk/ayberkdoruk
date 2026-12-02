<div align="center">

# Ayberk Doruk

**Computer Engineering Student · Autonomous Vehicle Perception**

Zonguldak Bülent Ecevit University &nbsp;·&nbsp; Software @ BEUN OVAT Autonomous Vehicle Team

![Focus](https://img.shields.io/badge/Focus-LiDAR%20%C2%B7%20Computer%20Vision%20%C2%B7%20ROS%202-0d1117?style=for-the-badge&labelColor=22314E)
![Teknofest](https://img.shields.io/badge/Teknofest-Robotaksi-0d1117?style=for-the-badge&labelColor=C8102E)
![Location](https://img.shields.io/badge/Location-T%C3%BCrkiye-0d1117?style=for-the-badge&labelColor=555555)

</div>

---

### 👋 About Me

I build perception software for autonomous vehicles — turning raw sensor data into decisions a vehicle can act on.
As a software member of **BEUN OVAT**, I'm developing the **ROS 2 autonomy stack** for our **Teknofest Robotaksi** vehicle:
real-time obstacle and moving-object detection with a **RoboSense Helios 32 LiDAR**, map-based localization, route following and an operator control center.

I care about understanding *why* a system works, not just making it run — clean architecture, readable C++ and real-world testing.

---

### 🚗 Featured Project

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/ayberkdoruk/robotaksi-autonomy">
<img src="https://raw.githubusercontent.com/ayberkdoruk/robotaksi-autonomy/main/docs/images/panel_otonom_surus.png" alt="Robotaksi Autonomy — Control Center, Autonomous Drive tab" width="100%">
</a>
<a href="https://github.com/ayberkdoruk/robotaksi-autonomy">
<img src="https://raw.githubusercontent.com/ayberkdoruk/robotaksi-autonomy/main/docs/images/panel_rota_planlayici.png" alt="Robotaksi Autonomy — Route Planner on a point cloud map" width="100%">
</a>
</td>
<td width="50%" valign="top">

#### [Robotaksi Autonomy](https://github.com/ayberkdoruk/robotaksi-autonomy)

ROS 2 Jazzy autonomy stack (C++17 nodes, PyQt5 operator UI) for a robotaxi competition vehicle.

- 🛑 **Real-time obstacle decision** — STOP / CAUTION / SAFE in the vehicle corridor from Helios 32 point clouds, plus moving-object detection, tracking and LiDAR odometry
- 🚗 **Two driving modes** — *No route:* drive straight, stop for obstacles, resume when clear. *With route:* localize on a prebuilt point cloud map (NDT) and follow a drawn route (pure pursuit), stopping for obstacles
- 🗺️ **Map pipeline** — raw SLAM recording on the vehicle (MCAP), map extraction on the desk with GLIM (GPU / CUDA), route drawing in the UI
- 📷 **Optional ZED 2** — pedestrian / vehicle detection inside a selected area
- 🔌 **Vehicle link** — throttle / brake / steering to a Teensy over USB, RC switch for MANUAL / AUTONOMOUS; fail-safe decision node (stale data or a blind LiDAR means brake)
- 🖥️ **Control Center** — 4-tab PyQt5 app (Autonomous Drive, SLAM Recording, Route Planner, Vehicle Settings) with live decision reason, 3D vehicle model and STOP / CAUTION zones ahead

**Status:** validated on the desk with real LiDAR recordings; on-vehicle field tests are next. The vehicle has no encoder, GPS or wheel-angle sensor. No obstacle avoidance yet (planning stage).

`C++17` `Python` `ROS 2` `PCL` `Qt` `CUDA`

</td>
</tr>
</table>

---

### 🛠️ Tech Stack

| | |
|---|---|
| **Languages** | ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Robotics & Perception** | ![ROS 2](https://img.shields.io/badge/ROS%202%20Jazzy-22314E?style=flat-square&logo=ros&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![PCL](https://img.shields.io/badge/PCL-F47C20?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) |
| **Sensors** | ![LiDAR](https://img.shields.io/badge/RoboSense%20Helios%2032-LiDAR-333333?style=flat-square) ![ZED 2](https://img.shields.io/badge/ZED%202-Stereo%20Camera-333333?style=flat-square) ![Teensy](https://img.shields.io/badge/Teensy-Microcontroller-333333?style=flat-square) |
| **Tools** | ![Qt](https://img.shields.io/badge/Qt%20%2F%20PyQt5-41CD52?style=flat-square&logo=qt&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu%2024.04-E95420?style=flat-square&logo=ubuntu&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) |

---

### 🔭 Currently

- 🚙 On-vehicle field tests of the full pipeline (so far validated on the desk with real recordings)
- 🛣️ Curved obstacle corridor that follows the route in turns
- 🧱 Obstacle avoidance planning
- 🔗 LiDAR + ZED 2 fusion (on hold)
- 📚 Strengthening my C++ fundamentals and writing well-documented, tested code

### 🤝 Open To

Internships and Erasmus opportunities in **robotics, perception and autonomous systems**.

---

<details>
<summary><strong>🇹🇷 Türkçe</strong></summary>

<br>

### Merhaba, ben Ayberk Doruk

**Zonguldak Bülent Ecevit Üniversitesi Bilgisayar Mühendisliği öğrencisiyim.** Otonom araçlar için algılama yazılımı geliştiriyorum — ham sensör verisini, aracın uygulayabileceği kararlara dönüştürüyorum.

**BEUN OVAT** otonom araç ekibinde yazılım tarafında, **Teknofest Robotaksi** aracımız için **ROS 2** yazılım yığınını geliştiriyorum: **RoboSense Helios 32 LiDAR** ile gerçek zamanlı engel ve hareketli nesne algılama, harita üzerinde konum bulma, rota takibi ve operatör kontrol merkezi.

**Öne çıkan proje: [Robotaksi Autonomy](https://github.com/ayberkdoruk/robotaksi-autonomy)** (ROS 2 Jazzy, C++17 düğümler, PyQt5 arayüz)

- **Engel kararı:** Helios 32 LiDAR ile araç koridorunda gerçek zamanlı DUR / DİKKAT / GÜVENLİ; hareketli nesne algılama, izleme ve LiDAR odometrisi
- **İki sürüş modu:** *Rotasız* (düz git, engelde dur, yol boşalınca kalk) ve *Rota ile* (hazır nokta bulutu haritasında NDT ile konum bulma, çizilen rotayı pure pursuit ile izleme, engelde durma)
- **Harita akışı:** araçta ham SLAM kaydı (MCAP), masada GLIM (GPU / CUDA) ile harita çıkarma, arayüzde rota çizme
- **İsteğe bağlı ZED 2:** seçili alanda yaya / araç algılama
- **Araç bağlantısı:** USB üzerinden Teensy'ye gaz / fren / direksiyon, kumandayla MANUEL / OTONOM geçişi; veri bayatsa ya da LiDAR körse fren yapan güvenli karar düğümü
- **Kontrol Merkezi:** 4 sekmeli PyQt5 arayüz (Otonom Sürüş, SLAM Kayıt, Rota Planlayıcı, Araç Ayarları); canlı karar sebebi, aracın 3B modeli ve önündeki DUR / DİKKAT bölgeleri
- **Durum:** masada gerçek kayıtlarla doğrulandı, araçta saha denemeleri sırada. Araçta enkoder, GPS ve teker açısı sensörü yok; engelden dolanma henüz yok (planlama aşamasında)

**Şu an üzerinde çalıştıklarım**

- Tüm sistemi araçta sahada denemek (şimdiye kadar masada gerçek LiDAR kayıtlarıyla doğrulandı)
- Virajda rotayı izleyen kavisli engel koridoru
- Engelden kaçma planlaması
- LiDAR + ZED 2 füzyonu (şu an askıda)
- C++ temelimi güçlendirmek; okunabilir, belgelenmiş ve test edilmiş kod yazmak

**İlgi alanlarım:** robotik · bilgisayarlı görü · otonom araçlar · yapay zekâ · simülasyon

Robotik, algılama ve otonom sistemler alanında **staj ve Erasmus** fırsatlarına açığım.

</details>

<div align="center">
<sub>Thanks for stopping by ✨</sub>
</div>
