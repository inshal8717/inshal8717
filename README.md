<div align="center">
  <img src="assets/hero.svg" width="100%" alt="Inshal Ahmed — I build systems that sense the world and report back">
</div>

Hi, I'm Inshal — a final-year Computer Engineering student at Abu Dhabi University, specialising in AI.

Most of what I build takes a reading from the physical world and turns it into something a person can act on: a CubeSat that warns a ground operator seconds after a magnetic disturbance, a model that finds what changed between two satellite passes, a car that follows a lane from a camera alone, and an ESP32 that refuses to run any firmware it cannot verify, and lastly, a system that stores and works with information reliably, can be scaled and is secure. The rest is the platforms that carry that work — the maps, the dashboards, and the services behind them.

## Projects

<table>
<tr>
<td width="38%" valign="top">
  <img src="assets/card-emergency.svg" width="100%" alt="Responder units routing toward a live incident on a city grid">
</td>
<td width="62%" valign="top">

### [EmergencyConnectUAE](https://github.com/inshal8717/EmergencyConnectUAE)

A distributed emergency coordination platform that puts dispatchers, responders, hospitals and admins on one incident picture. Built with a team for CSC408, Distributed Information Systems.

- A Spring Boot 3 API on Java 21 with Redis distributed locks (Redisson), so two dispatchers can never assign the same unit
- JWTs validated against Supabase and then checked against a live Redis session, so sessions can be revoked; TOTP MFA and role-based access control across five roles
- PostGIS proximity search for the nearest units and hospitals, plus a Redis priority queue that ranks open incidents by criticality and age
- Per-IP rate limiting, an IP blacklist, security headers and an audit log that records denied attempts

![Java](https://img.shields.io/badge/Java-0E1728?style=flat-square&logo=openjdk&logoColor=ED8B00)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-0E1728?style=flat-square&logo=springboot&logoColor=6DB33F)
![Redis](https://img.shields.io/badge/Redis-0E1728?style=flat-square&logo=redis&logoColor=FF4438)
![PostGIS](https://img.shields.io/badge/PostGIS-0E1728?style=flat-square&logo=postgresql&logoColor=6D8CFF)
![Supabase](https://img.shields.io/badge/Supabase-0E1728?style=flat-square&logo=supabase&logoColor=3FCF8E)
![TypeScript](https://img.shields.io/badge/TypeScript-0E1728?style=flat-square&logo=typescript&logoColor=4FA3F7)

**[Repository](https://github.com/inshal8717/EmergencyConnectUAE)**

</td>
</tr>

<tr>
<td width="38%" valign="top">
  <img src="assets/card-greenbytes.svg" width="100%" alt="A map with a farmer-drawn safe zone and booking pins">
</td>
<td width="62%" valign="top">

### [GreenBytes (Duroob)](https://github.com/inshal8717/GreenBytes)

A community tourism marketplace connecting visitors with farmers, guides and local businesses in the Al Qua'a region of the UAE. Built for the Tatweer Hackathon 2026.

- A role-based marketplace across tourist, farmer, guide and local business, with a bilingual English and Arabic interface
- Google Maps with farmer-drawn safe-zone polygons, and a booking flow that detects time-slot conflicts
- An evening planner powered by Gemini that generates desert itineraries

![JavaScript](https://img.shields.io/badge/JavaScript-0E1728?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Node.js](https://img.shields.io/badge/Node.js-0E1728?style=flat-square&logo=nodedotjs&logoColor=5FD35F)
![Firebase](https://img.shields.io/badge/Firebase-0E1728?style=flat-square&logo=firebase&logoColor=FFCA28)
![Google Maps](https://img.shields.io/badge/Google%20Maps-0E1728?style=flat-square&logo=googlemaps&logoColor=4285F4)
![Gemini](https://img.shields.io/badge/Gemini-0E1728?style=flat-square&logo=googlegemini&logoColor=8E7CFF)

**[Repository](https://github.com/inshal8717/GreenBytes)** &nbsp; **[Live](https://duroobtourism.vercel.app)** &nbsp; **[Demo video](https://youtu.be/kawjYLrZvtg)**

</td>
</tr>

<tr>
<td width="38%" valign="top">
  <img src="assets/card-change.svg" width="100%" alt="A before and after satellite tile and the change mask derived from them">
</td>
<td width="62%" valign="top">

### [Orbital Change Detection](https://github.com/inshal8717/Orbital-Change-Detection)

Give it two Sentinel-2 images of the same place, taken months apart, and it marks the pixels that changed. A frozen SSL4EO-S12 ResNet-50 foundation encoder does the feature extraction, and only a small change head is trained on top.

- Multi-scale feature differences from five encoder scales, merged by a small decoder into a per-pixel change probability
- Evaluated on the OSCD benchmark: pooled F1 of about 0.53 on the 10 test scenes against 0.33 for the best colour difference, beating it on every test scene across three seeds
- A strict protocol: the threshold is fitted on development scenes only, and the test scenes were scored once, recorded in a ledger
- A CLI, a Streamlit dashboard, Docker and CI; it has only been tested on urban change

![Python](https://img.shields.io/badge/Python-0E1728?style=flat-square&logo=python&logoColor=4DA3E0)
![PyTorch](https://img.shields.io/badge/PyTorch-0E1728?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![NumPy](https://img.shields.io/badge/NumPy-0E1728?style=flat-square&logo=numpy&logoColor=4DABF7)
![Streamlit](https://img.shields.io/badge/Streamlit-0E1728?style=flat-square&logo=streamlit&logoColor=FF4B4B)
![Docker](https://img.shields.io/badge/Docker-0E1728?style=flat-square&logo=docker&logoColor=2496ED)

**[Repository](https://github.com/inshal8717/Orbital-Change-Detection)**

</td>
</tr>

<tr>
<td width="38%" valign="top">
  <img src="assets/card-ota.svg" width="100%" alt="Four attacks on an ESP32 firmware update, each stopped by the secure updater">
</td>
<td width="62%" valign="top">

### [Post-Quantum Secure OTA for the ESP32](https://github.com/inshal8717/secure-ota-esp32-pqc)

A secure over-the-air firmware updater for the ESP32. The board checks that an update comes from the real publisher, receives it encrypted, rejects tampered or old images, and keeps running its current firmware if anything fails. Built with a team for CEN 455, Fundamentals of Security of Embedded Systems.

- ML-KEM-512 key exchange and ML-DSA-44 signatures, with the signature verified before the key is derived; the cipher (AES-256-GCM or Ascon-AEAD128) is chosen by a signed byte in the manifest
- Anti-rollback through a version counter in NVS, and 1 KiB streaming decryption into the inactive OTA partition within about 146 kB of free heap
- Built an insecure baseline first and ran four attacks on it, then repeated them on the secure build on a real board: eavesdropping, fake server, rollback and tampering were all stopped
- Five-run measurements: the post-quantum handshake costs about 45 ms, and a full update takes about 6.5 s with AES-GCM and 8.1 s with Ascon, with an IEEE-style paper

![C++](https://img.shields.io/badge/C++-0E1728?style=flat-square&logo=cplusplus&logoColor=4FC3F7)
![ESP32](https://img.shields.io/badge/ESP32-0E1728?style=flat-square&logo=espressif&logoColor=FF4D7E)
![Python](https://img.shields.io/badge/Python-0E1728?style=flat-square&logo=python&logoColor=4DA3E0)
![ML-KEM](https://img.shields.io/badge/ML--KEM-0E1728?style=flat-square&logoColor=white)
![ML-DSA](https://img.shields.io/badge/ML--DSA-0E1728?style=flat-square&logoColor=white)
![Ascon](https://img.shields.io/badge/Ascon-0E1728?style=flat-square&logoColor=white)

**[Repository](https://github.com/inshal8717/secure-ota-esp32-pqc)**

</td>
</tr>

<tr>
<td width="38%" valign="top">
  <img src="assets/card-helios.svg" width="100%" alt="Magnetic field change rising past the warning and alert thresholds">
</td>
<td width="62%" valign="top">

### [Helios Shield](https://github.com/inshal8717/HeliosShield_by_FalconEye)

A 1U CubeSat engineering model that measures UV and magnetic disturbance, logs it on board, and warns a ground operator within seconds of a limit being crossed. Built with the FalconEye team for SatForge 2026.

- An ESP32 reads a UV module and a 3-axis magnetometer every 2 s, appends each packet to microSD, and posts it over authenticated HTTPS
- A Vercel function and Upstash Redis hold the latest packet, and the dashboard raises the alert level within seconds; thresholds are computed on the ground, so limits change without re-flashing the firmware
- The UV index stays switched off until it is calibrated against a reference — the firmware reports raw millivolts rather than guessing

![C++](https://img.shields.io/badge/C++-0E1728?style=flat-square&logo=cplusplus&logoColor=4FC3F7)
![ESP32](https://img.shields.io/badge/ESP32-0E1728?style=flat-square&logo=espressif&logoColor=FF4D7E)
![JavaScript](https://img.shields.io/badge/JavaScript-0E1728?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Vercel](https://img.shields.io/badge/Vercel-0E1728?style=flat-square&logo=vercel&logoColor=FFFFFF)
![Upstash Redis](https://img.shields.io/badge/Upstash%20Redis-0E1728?style=flat-square&logo=redis&logoColor=FF4438)

**[Repository](https://github.com/inshal8717/HeliosShield_by_FalconEye)** &nbsp; **[Live dashboard](https://helioshield-iota.vercel.app)**

</td>
</tr>

<tr>
<td width="38%" valign="top">
  <img src="assets/card-autocar.svg" width="100%" alt="A car following a detected driving lane with a steering indicator">
</td>
<td width="62%" valign="top">

### [Autonomous Car Simulation](https://github.com/inshal8717/AutonomousCarSimulation)

CPU-only lane following and traffic-light control for ROS 2 Jazzy and Gazebo Harmonic, with no GPU and no neural nets required.

- Classical OpenCV and NumPy perception driving a PID steering controller
- A supervisor state machine with failsafe watchdogs, an offline evaluator and quantified performance metrics
- 43 tests covering the complete pipeline

![Python](https://img.shields.io/badge/Python-0E1728?style=flat-square&logo=python&logoColor=4DA3E0)
![ROS 2](https://img.shields.io/badge/ROS%202-0E1728?style=flat-square&logo=ros&logoColor=6EA8FE)
![Gazebo](https://img.shields.io/badge/Gazebo-0E1728?style=flat-square&logo=gazebo&logoColor=FF7A3D)
![OpenCV](https://img.shields.io/badge/OpenCV-0E1728?style=flat-square&logo=opencv&logoColor=7C6BFF)

**[Repository](https://github.com/inshal8717/AutonomousCarSimulation)**

</td>
</tr>
</table>

## Stack

Languages
&nbsp;
![Python](https://img.shields.io/badge/Python-0E1728?style=flat-square&logo=python&logoColor=4DA3E0)
![TypeScript](https://img.shields.io/badge/TypeScript-0E1728?style=flat-square&logo=typescript&logoColor=4FA3F7)
![JavaScript](https://img.shields.io/badge/JavaScript-0E1728?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Java](https://img.shields.io/badge/Java-0E1728?style=flat-square&logo=openjdk&logoColor=ED8B00)
![C++](https://img.shields.io/badge/C++-0E1728?style=flat-square&logo=cplusplus&logoColor=4FC3F7)
![C](https://img.shields.io/badge/C-0E1728?style=flat-square&logo=c&logoColor=7FB2FF)

Platforms and data
&nbsp;
![Node.js](https://img.shields.io/badge/Node.js-0E1728?style=flat-square&logo=nodedotjs&logoColor=5FD35F)
![Firebase](https://img.shields.io/badge/Firebase-0E1728?style=flat-square&logo=firebase&logoColor=FFCA28)
![Supabase](https://img.shields.io/badge/Supabase-0E1728?style=flat-square&logo=supabase&logoColor=3FCF8E)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0E1728?style=flat-square&logo=postgresql&logoColor=6D8CFF)
![Vercel](https://img.shields.io/badge/Vercel-0E1728?style=flat-square&logo=vercel&logoColor=FFFFFF)
![Redis](https://img.shields.io/badge/Redis-0E1728?style=flat-square&logo=redis&logoColor=FF4438)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-0E1728?style=flat-square&logo=springboot&logoColor=6DB33F)
![Docker](https://img.shields.io/badge/Docker-0E1728?style=flat-square&logo=docker&logoColor=2496ED)

Machine learning and vision
&nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-0E1728?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![OpenCV](https://img.shields.io/badge/OpenCV-0E1728?style=flat-square&logo=opencv&logoColor=7C6BFF)
![NumPy](https://img.shields.io/badge/NumPy-0E1728?style=flat-square&logo=numpy&logoColor=4DABF7)
![Streamlit](https://img.shields.io/badge/Streamlit-0E1728?style=flat-square&logo=streamlit&logoColor=FF4B4B)

Robotics and embedded
&nbsp;
![ROS 2](https://img.shields.io/badge/ROS%202-0E1728?style=flat-square&logo=ros&logoColor=6EA8FE)
![Gazebo](https://img.shields.io/badge/Gazebo-0E1728?style=flat-square&logo=gazebo&logoColor=FF7A3D)
![ESP32](https://img.shields.io/badge/ESP32-0E1728?style=flat-square&logo=espressif&logoColor=FF4D7E)
![Arduino](https://img.shields.io/badge/Arduino-0E1728?style=flat-square&logo=arduino&logoColor=2BD4E8)

Security
&nbsp;
![ML-KEM](https://img.shields.io/badge/ML--KEM-0E1728?style=flat-square&logoColor=white)
![ML-DSA](https://img.shields.io/badge/ML--DSA-0E1728?style=flat-square&logoColor=white)
![AES-GCM](https://img.shields.io/badge/AES--GCM-0E1728?style=flat-square&logoColor=white)
![Ascon](https://img.shields.io/badge/Ascon-0E1728?style=flat-square&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-0E1728?style=flat-square&logo=jsonwebtokens&logoColor=FB015B)

<img src="https://raw.githubusercontent.com/inshal8717/inshal8717/output/snake.svg" width="100%" alt="A snake moving across the contribution graph">

## Reach me

[![GitHub](https://img.shields.io/badge/GitHub-inshal8717-0E1728?style=flat-square&logo=github&logoColor=E6ECF5)](https://github.com/inshal8717)

<!-- Add email / LinkedIn here when ready -->
