<div align="center">

<a href="https://github.com/lqy-zzz">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=Embedded+%26+IoT+Software+Developer;ESP32-S3+%C2%B7+FreeRTOS+%C2%B7+Embedded+C%2FC%2B%2B;Hardware+Bring-up+%C2%B7+I2C%2FSPI+%C2%B7+MQTT;Sichuan+Normal+University+%C2%B7+Software+Engineering+'25" alt="Typing SVG" />
</a>

### Hi, I'm **Li Qingyuan (`lqy-zzz`)** 👋
**Software Engineering @ Sichuan Normal University ('25) · Open to Embedded / IoT Software Internships**  
*四川师范大学软件工程本科在读 · 专注 ESP32-S3 / FreeRTOS / 嵌入式 C&C++ 驱动与 IoT 系统研发 · 求职嵌入式/IoT 软件开发实习*

<p>
  <a href="mailto:3057143042@qq.com"><img src="https://img.shields.io/badge/Email-3057143042%40qq.com-0EA5E9?style=flat-square&logo=maildotru&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Focus-Embedded%20%26%20IoT-10B981?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Status-Seeking%20Internship-F59E0B?style=flat-square" alt="Seeking Internship" />
</p>

</div>

---

## Featured Engineering Projects / 精选工程仓库

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| **[esp32-embedded-verification-labs](https://github.com/lqy-zzz/esp32-embedded-verification-labs)** | Hardware Bring-up & Evidence | 12 modular ESP32-S3 labs (`I2C`, `SPI/SD`, `Wi-Fi`, `MQTT`), each structured as `code/` + real-board `evidence/` + `README.md`. |
| **[esp32-freertos-idf-labs](https://github.com/lqy-zzz/esp32-freertos-idf-labs)** | RTOS & Embedded C++ | 11 progressive ESP-IDF v5.5.3 projects covering FreeRTOS Tasks, Queues, Mutexes, Event Groups, Software Timers, UART Console & C++ HAL (`MockBus` DI). |
| **[zhishao-node01-showcase](https://github.com/lqy-zzz/zhishao-node01-showcase)** | System Architecture & Postmortem | Landslide monitoring terminal (`NODE-01`) hardware BOM, real-board fault postmortem, and standalone `SANDBOX-01` rainfall test-rig firmware *(competition firmware kept private)*. |
| **[node01-parametric-enclosure](https://github.com/lqy-zzz/node01-parametric-enclosure)** | Parametric 3D CAD | Python + CadQuery code-generated printable enclosure (`240 × 224 × 95 mm`) for Bambu Lab X2D dual/single-nozzle printing with automated blueprint & 3D verification. |

---

## Visual Showcase — NODE-01 Parametric Enclosure

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/node01_3d_preview.png" alt="NODE-01 3D Enclosure Preview" width="100%" /><br />
      <sub><b>NODE-01 Dual-Color Enclosure (3D Render)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/node01_blueprint_2d.png" alt="NODE-01 2D Engineering Blueprint" width="100%" /><br />
      <sub><b>Orthographic 2D Engineering Blueprint (Bambu Lab X2D)</b></sub>
    </td>
  </tr>
</table>

---

## Tech Stack / 技术栈

**MCU & RTOS**  
![ESP32-S3](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-v5.5.3-1E293B?style=flat-square&logo=espressif&logoColor=white)
![FreeRTOS](https://img.shields.io/badge/FreeRTOS-0F766E?style=flat-square)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)

**Languages**  
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Interfaces & IoT Protocols**  
![I2C](https://img.shields.io/badge/I2C-ICM--42688--P%20%7C%20ADS1115-334155?style=flat-square)
![SPI](https://img.shields.io/badge/SPI-MicroSD%20%7C%20ST7735S%20TFT-334155?style=flat-square)
![UART](https://img.shields.io/badge/UART-Console%20%26%20CLI-334155?style=flat-square)
![Wi-Fi](https://img.shields.io/badge/Wi--Fi-STA%20%26%20Reconnect-0284C7?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-Pub%2FSub%20Telemetry-660066?style=flat-square&logo=eclipse-mosquitto&logoColor=white)
![FATFS](https://img.shields.io/badge/Storage-FATFS%20%2F%20CSV%20%2B%20CRC32-475569?style=flat-square)

**Tools & Engineering Workflow**  
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![CadQuery](https://img.shields.io/badge/CAD-Python%20CadQuery%203D-7C3AED?style=flat-square)

---

## Selected Real-Hardware Troubleshooting Highlights / 实板排障精选

- **Producer–Consumer Throughput Mismatch (FreeRTOS + MicroSD)** — Measured **~201 rec/s** sensor acquisition against **~155–157 rec/s** MicroSD append rate during integration testing; introduced bounded I2C waits, explicit error-state preservation (never masking ADC read errors as valid samples), queue high-water/overflow telemetry, and segmented readback checks.
- **MicroSD Tail-Latency Profiling & Verification Integrity** — Recorded **913.86 ms** max append latency during a 300 s dry test (**61,629 records**, **CRC32 PASS**, **0** I2C/sensor/queue/SD error counters); enforced strict separation between device-side verification (`CAPTURE_CSV_VERIFIED`) and independent host-side file validation (`HOST_FILES_NOT_VERIFIED`).
- **Multi-Sensor I2C Bring-up & Concurrency Fixes** — Integrated dual `ICM-42688-P` IMUs (`0x68` / `0x69`, `WHO_AM_I = 0x47`) and `ADS1115` (`0x48`, 3× `SEN0193` soil-moisture channels) with I2C mutex protection; isolated and fixed a concurrent counter under-reporting race (`B01`) while keeping unresolved root-cause checks (`AIN2` transient jumps) transparently tracked.

---

## GitHub Stats

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=lqy-zzz&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="lqy-zzz GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lqy-zzz&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</div>

<div align="center">
  <sub><i>Note: Private team contributions (e.g., 33 commits on NODE-01 firmware in the ICT competition repo) are tracked under private contributions.</i></sub>
</div>

---

## Contact

- **Email**: [3057143042@qq.com](mailto:3057143042@qq.com)
- **Interests**: Embedded Firmware (ESP32 / STM32), FreeRTOS, Driver Bring-up, IoT Edge Systems, Reliability Engineering