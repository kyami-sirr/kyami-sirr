<div align="center">

<h1>Muhammad Yasir Assafa</h1>
<p><strong>Robotics · ROS 2 · Simulation · Embedded Systems</strong></p>
<p>Membangun dan mengeksplorasi sistem robot, dari simulasi hingga tools pendukungnya.</p>

<a href="#proyek-pilihan">Proyek</a> ·
<a href="#fokus">Fokus</a> ·
<a href="#toolbox">Toolbox</a> ·
<a href="https://github.com/kyami-sirr?tab=repositories">Semua repository</a>

<br/><br/>

<a href="https://github.com/kyami-sirr/ros2-dashboard">
  <img src="https://img.shields.io/badge/Featured-ROS2_Dashboard-176B87?style=for-the-badge&logo=github&logoColor=white" alt="Featured project: ROS2 Dashboard" />
</a>
<img src="https://img.shields.io/badge/ROS_2-Jazzy-22314E?style=for-the-badge&logo=ros&logoColor=white" alt="ROS 2 Jazzy" />
<img src="https://img.shields.io/badge/Simulation-Gazebo-orange?style=for-the-badge" alt="Gazebo simulation" />

</div>

---

## Tentang

Saya tertarik pada robotika dan cara menyatukan software, sensor, serta simulasi menjadi sistem yang mudah diuji dan dikembangkan. Saat ini fokus eksplorasi saya mencakup **ROS 2**, simulasi robot dengan **Gazebo**, visualisasi di **RViz2**, dan pengembangan tools pendukung.

## Proyek pilihan

| Proyek | Ringkasan |
| --- | --- |
| [ROS2 Dashboard](https://github.com/kyami-sirr/ros2-dashboard) | Aplikasi desktop untuk mengelola workflow ROS 2, Gazebo, dan RViz2 dalam simulasi. |
| [PID-dashboard](https://github.com/kyami-sirr/PID-dashboard) | Eksperimen dashboard kontrol PID. |
| [ESP32_C3_AI](https://github.com/kyami-sirr/esp32_C3_AI) | Eksperimen seputar ESP32-C3 dan AI. |
| [Konduktor BBE](https://github.com/kyami-sirr/konduktor-BBE) | Studi komparatif busbar konduktor dengan perhitungan Python dan simulasi FEMM. |

<details>
<summary><strong>Jelajahi alur sistem robot</strong></summary>
<br/>

```mermaid
flowchart LR
    S["Gazebo<br/>Simulasi"] -->|"sensor & state"| R["ROS 2<br/>Nodes dan topics"]
    R -->|"data robot"| V["RViz2<br/>Visualisasi"]
    V -. "inspeksi & debugging" .-> R
```

Alur ini menunjukkan hubungan umum antara simulasi, komunikasi antarkomponen ROS 2, dan visualisasi. Detail implementasi bergantung pada proyek.

</details>

<details>
<summary><strong>Lihat cara saya mengeksplorasi proyek</strong></summary>
<br/>

- Mulai dari model atau sistem yang bisa diuji dengan aman di simulasi.
- Amati state dan data sensor melalui tools visualisasi.
- Pecah sistem menjadi komponen kecil yang mudah dijalankan dan di-debug.
- Dokumentasikan langkah setup agar eksperimen mudah diulang.

</details>

## Fokus

| Area | Yang saya eksplorasi |
| --- | --- |
| Robotika | ROS 2, integrasi node, sensor, dan workflow robot |
| Simulasi | Gazebo untuk menguji skenario sebelum hardware |
| Visualisasi | RViz2 untuk memeriksa state, sensor, dan hasil simulasi |
| Pengembangan tools | Dashboard desktop dan antarmuka untuk workflow teknis |

## Toolbox

<p>
  <img src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2" />
  <img src="https://img.shields.io/badge/Gazebo-orange?style=flat-square" alt="Gazebo" />
  <img src="https://img.shields.io/badge/RViz2-4B5563?style=flat-square" alt="RViz2" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
</p>

---

<div align="center">

**Tertarik dengan robotika, simulasi, atau tools developer?**<br/>
Lihat [proyek saya](https://github.com/kyami-sirr?tab=repositories) atau mulai diskusi lewat repository yang relevan.

</div>
