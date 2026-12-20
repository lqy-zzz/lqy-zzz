<div align="center">

<a href="https://github.com/lqy-zzz">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=640&lines=Embedded+%26+IoT+Software+Developer;ESP32-S3+%C2%B7+FreeRTOS+%C2%B7+Embedded+C%2FC%2B%2B;SDSPI+%C2%B7+Core+Dump+%C2%B7+A%2FB+OTA+%C2%B7+MQTT;Sichuan+Normal+University+%C2%B7+SE+'25" alt="Typing SVG" />
</a>

### Hi, I'm **李青原 (`lqy-zzz`)** 👋
**Software Engineering @ Sichuan Normal University ('25)**  
*四川师范大学软件工程本科在读 · 专注 ESP32-S3 / FreeRTOS / 嵌入式 C&C++ 驱动与端边云 IoT 系统研发*

<p>
  <a href="mailto:3057143042@qq.com"><img src="https://img.shields.io/badge/Email-3057143042%40qq.com-0EA5E9?style=flat-square&logo=maildotru&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Focus-Embedded%20%26%20IoT-10B981?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Edge%20to%20Cloud-ESP32--S3%20%7C%20MQTT%20%7C%20CadQuery-6366F1?style=flat-square" alt="Edge to Cloud" />
</p>

</div>

---

## Featured Engineering Projects / 精选公开仓库

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| **[esp32-embedded-verification-labs](https://github.com/lqy-zzz/esp32-embedded-verification-labs)** | Hardware Bring-up & Evidence | 12 modular ESP32-S3 labs (`I2C`, `SPI/SD`, `Wi-Fi`, `MQTT`), each structured as `code/` + real-board `evidence/` + `README.md`. |
| **[esp32-freertos-idf-labs](https://github.com/lqy-zzz/esp32-freertos-idf-labs)** | RTOS & Embedded C++ | 11 progressive ESP-IDF v5.5.3 projects covering FreeRTOS Tasks, Queues, Mutexes, Event Groups, Software Timers, UART Console & C++ HAL (`MockBus` DI). |
| **[zhishao-node01-showcase](https://github.com/lqy-zzz/zhishao-node01-showcase)** | Architecture & Postmortem | Landslide monitoring terminal (`NODE-01`) hardware BOM, real-board fault postmortem (incl. `ADS1115` replacement resolving `AIN2`), and standalone `SANDBOX-01` rainfall test-rig firmware. |
| **[node01-parametric-enclosure](https://github.com/lqy-zzz/node01-parametric-enclosure)** | Parametric 3D CAD | Python + CadQuery code-generated printable enclosure (`240 × 224 × 95 mm`) for Bambu Lab X2D dual/single-nozzle printing with automated blueprint & 3D verification. |
| **[ai-poetry-grading-miniprogram](https://github.com/lqy-zzz/ai-poetry-grading-miniprogram)** | AI & Full-Stack Mini Program | WeChat Mini Program + CloudBase + Volcengine Ark multimodal LLM for handwritten ancient-poetry exam OCR & structured grading (server-side env secrets, bounded retry, re-entry guard). |

---

## Deep Dive: ZhiShao (`智哨防灾`) `NODE-01` Edge-to-Cloud System

> Core team competition repository (`ict-2026`, private during active contests). My contributions focus on **`NODE-01` ESP-IDF firmware, low-level SDSPI reliability, Flash Core Dump & A/B OTA, field pairing & cloud remote mute, multi-device gateway adapters, and parametric 3D enclosure**.

```mermaid
flowchart LR
  subgraph Edge["NODE-01 (ESP32-S3 N8R8 · ESP-IDF v5.5.3)"]
    SENS["2× ICM-42688-P (I2C)<br/>ADS1115 + 3× SEN0193"] --> RTOS["FreeRTOS Pipeline<br/>I2C Mutex · CRC32 · 5-State Alarm"]
    RTOS --> SD["MicroSD (Hardened SDSPI)<br/>+ 256 KiB Core Dump + A/B OTA"]
    RTOS --> UI["1.8&quot; ST7735S TFT<br/>&amp; GPIO6 Buzzer"]
  end
  subgraph GW["Multi-Device Field Gateway 3.1.1"]
    MQTT["2.4 GHz Hotspot · MQTT 1883<br/>8-Digit Pairing · bbolt Offline Queue"]
  end
  subgraph Cloud["Huawei Cloud Observatory"]
    API["FastAPI + SQLite<br/>(Gateway Auth · Alarm/Mute API)"] --> WEB["Vue 3 + Three.js<br/>3D Slope Monitoring &amp; Control"]
  end
  RTOS <-->|"Telemetry / Buzzer State / One-Shot Mute"| MQTT
  MQTT <-->|"HTTPS (Scoped API Key)"| API
```

### Verified Real-Hardware Engineering Benchmarks / 实板验证指标

| Subsystem | Verified Real-Board Result & Engineering Work |
| :--- | :--- |
| **30-Min Endurance (`0.2.7`)** | `1,800.3 s` continuous offline run · **`53.97 MB`** / **`96`** CRC32-verified CSVs · **`errors=0`**, **`WDT=0`** · `IMU_TOP 100.00 Hz / IMU_TOE 99.44 Hz` · `18,567` live Atlas records (`quarantine=0`). |
| **SDSPI Driver Hardening (`sdspi_host.c` / `sdmmc_cmd.c`)** | `CMD24` single-sector splitting (avoiding SanDisk `SK64G` `CMD25` hangs) · `SDSPI_RESPONSE_MAX_DELAY` token polling · `CMD0` `CS=LOW` drain + `160`-clock hot-reset recovery (**`9/9`** cold/hot-reset mounts) · CPU0 `IDLE0` WDT fix (`IMU max_gap_us` **`68 ms → 15 ms`**) · `constexpr` CRC32 lookup (**`~17.8 µs/row`**). Backed by **65 SDSPI unit tests + 31 Host C++17 regression tests**. |
| **Black-Box Core Dump & Ping-Pong A/B OTA** | `256 KiB` flash coredump (`coredump@0x420000`, `INJECT NULL_DEREF` exported & decoded to `ota.cpp:151`) · Dual `2 MiB` OTA slots with `30 s` health-gate promotion (`OTA_VALID`) & bad-image auto-rollback verified on real hardware. |
| **Field Pairing, Offline Replay & Cloud Mute** | Windows `3.1.1` pairing (`0.3.0-field-pairing`) + **`12`-record offline cache replay** · `ST7735S` TFT + 5-state alarm (`3°/6°` dual-IMU tilt + `+20/+50` soil delta, 4-run sandbox replay verified) · MQTT worker direct buzzer state publish & cloud one-shot mute · Multi-device gateway adapter framework (Windows/macOS/Linux) & `ADR-0002 / ADR-0003` architecture specs. |

---

## Visual Showcase / 平台与结构展示

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/node01_3d_preview.png" alt="NODE-01 3D Enclosure Preview" width="100%" /><br />
      <sub><b>NODE-01 Dual-Color Enclosure (CadQuery 3D Render)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/node01_blueprint_2d.png" alt="NODE-01 2D Engineering Blueprint" width="100%" /><br />
      <sub><b>Orthographic 2D Engineering Blueprint (Bambu Lab X2D)</b></sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="./assets/zhishao_observatory_preview.png" alt="ZhiShao Observatory Monitoring Overview" width="88%" /><br />
      <sub><b>ZhiShao Observatory — Cloud Monitoring Dashboard (<code>MOCK / TEST_ONLY</code> Demo UI)</b></sub>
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
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Interfaces & IoT Protocols**  
![I2C](https://img.shields.io/badge/I2C-ICM--42688--P%20%7C%20ADS1115-334155?style=flat-square)
![SPI](https://img.shields.io/badge/SPI-MicroSD%20%7C%20ST7735S%20TFT-334155?style=flat-square)
![UART](https://img.shields.io/badge/UART-Console%20%26%20CLI-334155?style=flat-square)
![Wi-Fi](https://img.shields.io/badge/Wi--Fi-STA%20%26%20Reconnect-0284C7?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT-Pub%2FSub%20Telemetry-660066?style=flat-square&logo=eclipse-mosquitto&logoColor=white)
![FATFS](https://img.shields.io/badge/Storage-FATFS%20%2F%20CSV%20%2B%20CRC32-475569?style=flat-square)

**Tools, Cloud & CAD**  
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![CadQuery](https://img.shields.io/badge/CAD-Python%20CadQuery%203D-7C3AED?style=flat-square)
![WeChat](https://img.shields.io/badge/WeChat-Mini%20Program%20%2F%20CloudBase-07C160?style=flat-square&logo=wechat&logoColor=white)

---

## Selected Real-Hardware Troubleshooting Highlights / 实板排障精选

- **Producer–Consumer Throughput Mismatch (FreeRTOS + MicroSD)** — Measured **~201 rec/s** sensor acquisition against **~155–157 rec/s** MicroSD append rate during integration testing; introduced bounded I2C waits, explicit error-state preservation (never masking ADC read errors as valid samples), queue high-water/overflow telemetry, and segmented readback checks.
- **MicroSD Tail-Latency Profiling & Verification Integrity** — Recorded **913.86 ms** max append latency during a 300 s dry test (**61,629 records**, **CRC32 PASS**, **0** I2C/sensor/queue/SD error counters); enforced strict separation between device-side verification (`CAPTURE_CSV_VERIFIED`) and independent host-side file validation (`HOST_FILES_NOT_VERIFIED`).
- **Multi-Sensor I2C Bring-up, Concurrency & Hardware Fault Isolation** — Integrated dual `ICM-42688-P` IMUs (`0x68` / `0x69`, `WHO_AM_I = 0x47`) and `ADS1115` (`0x48`, 3× `SEN0193` soil-moisture channels) with I2C mutex protection; fixed a concurrent counter under-reporting race (`B01`) and resolved the `AIN2` transient-jump fault by replacing the defective `ADS1115` module (confirmed hardware-side defect; exact channel-vs-IC sub-cause not further dissected).

---

## GitHub Stats

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=lqy-zzz&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="lqy-zzz GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lqy-zzz&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</div>

<div align="center">
  <sub><i>Note: Private team commits on NODE-01 firmware &amp; field reliability are tracked under private contributions.</i></sub>
</div>

---

## Contact

- **Email**: [3057143042@qq.com](mailto:3057143042@qq.com)
- **Interests**: Embedded Firmware (ESP32 / STM32), FreeRTOS, Driver Hardening, IoT Edge Systems, Reliability Engineering