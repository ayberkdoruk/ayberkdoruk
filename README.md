<img src="assets/hero-banner.gif" width="100%" alt="Ayberk Doruk · Autonomous vehicle perception · LiDAR, ROS 2 and YOLO26">

<p align="center">
  <a href="#projects">Projects</a> &nbsp;·&nbsp;
  <a href="#türkçe">Türkçe</a> &nbsp;·&nbsp;
  <a href="mailto:ayberkdoruk.dev@gmail.com">ayberkdoruk.dev@gmail.com</a>
</p>

I'm **Ayberk**, a Computer Engineering student at **Zonguldak Bülent Ecevit University**. I develop perception software for **BEUN OVAT**, our university's TEKNOFEST Robotaksi team.

I use **C++ and ROS 2** to track obstacles in LiDAR scans and **Python** to estimate the distance to traffic signs from stereo images. I'm open to robotics and computer vision internships.

## Projects

<table>
<tr>
<th width="50%"><a href="https://github.com/ayberkdoruk/robotaksi-autonomy">Robotaksi Autonomy</a></th>
<th width="50%"><a href="https://github.com/ayberkdoruk/yolo26-traffic-sign-detection">YOLO26 Traffic Sign Detection</a></th>
</tr>
<tr>
<td valign="top">
<a href="https://github.com/ayberkdoruk/robotaksi-autonomy/tree/main/src/algilama/lidar_algilama"><img src="https://raw.githubusercontent.com/ayberkdoruk/robotaksi-autonomy/main/docs/images/rviz_nesneler.png" width="100%" alt="RViz view of tracked objects and their distances in a LiDAR scan"></a>
</td>
<td valign="top">
<a href="https://github.com/ayberkdoruk/yolo26-traffic-sign-detection/tree/main/results"><img src="assets/yolo26-showcase.gif" width="100%" alt="Predictions on validation images of Turkish traffic signs"></a>
</td>
</tr>
<tr>
<td valign="top">

**C++17 · ROS 2 Jazzy · PCL · PyQt5**

The vehicle tracks obstacles in 3D, estimates its position on a LiDAR map with NDT and follows a route using Pure Pursuit. I replay recorded scans to test changes before field trials.

[Architecture](https://github.com/ayberkdoruk/robotaksi-autonomy/blob/main/docs/MIMARI.md) · [Route planner](https://github.com/ayberkdoruk/robotaksi-autonomy/blob/main/docs/images/panel_rota_planlayici.png)

</td>
<td valign="top">

**Python · YOLO26s · PyTorch · OpenCV**

I trained a detector for **25 classes** of signs, traffic lights and track markers. At epoch 44 it reached **98.40% mAP@50** and **95.28% mAP@50–95** on the validation set.

[Training results](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection/blob/main/results/results.csv) · [Run inference](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection/blob/main/predict.py)

</td>
</tr>
</table>

### Estimating the distance to a sign

The [ROS 2 sign detector](https://github.com/ayberkdoruk/robotaksi-autonomy/blob/main/src/algilama/tabela_algilama/scripts/tabela_node.py) runs my YOLO26s model on ZED 2 images. A bounding box often includes a patch of road or sky. To keep those pixels from skewing the distance estimate, I take the median depth near the center of the box. The node publishes the sign class and distance together on `/tabela/liste`.

## Türkçe

Zonguldak Bülent Ecevit Üniversitesi’nde Bilgisayar Mühendisliği öğrencisiyim. **BEUN OVAT** takımında TEKNOFEST Robotaksi için algılama yazılımı geliştiriyorum.

[Robotaksi Autonomy](https://github.com/ayberkdoruk/robotaksi-autonomy) projesinde LiDAR verisiyle engelleri takip ediyor, kayıtlı sürüş verileriyle algoritmaları test ediyorum. [Eğittiğim YOLO26s modeli](https://github.com/ayberkdoruk/yolo26-traffic-sign-detection) trafik levhaları, ışıklar ve pist işaretlerini 25 sınıfta tanıyor. ROS 2 düğümü, levhanın uzaklığını ZED 2 kameranın derinlik haritasından hesaplıyor.

Robotik ve bilgisayarlı görü alanlarında **staj ve Erasmus** fırsatlarına açığım. [Bana e-posta gönderebilirsiniz.](mailto:ayberkdoruk.dev@gmail.com)

<a href="mailto:ayberkdoruk.dev@gmail.com"><img src="assets/footer-pulse.gif" width="100%" alt="Open to robotics and computer vision internships · Zonguldak, Türkiye"></a>
