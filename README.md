## Shayan Raza

Computer Engineering student at Habib University, Karachi. I work on security for small connected
devices, the kind that run on a microcontroller with a few hundred KB of RAM and still need
proper encryption and authentication.

My final year project is a secure communication tunnel for the ESP32, with a classical version
and a post-quantum version (ML-KEM-512). Outside of that I have worked on IoT security,
networking, and digital design.

### Current work

**[Post-quantum secure tunnel for constrained devices](https://github.com/shayanRaza92/Post-Quantum-Cryptography-Based-VPN-Framework-For-Constrained-Devices)**, final year project

A lightweight tunnel that gives an ESP32 and a gateway mutual authentication, a shared key and
encrypted data, designed to stay secure against future quantum computers while fitting on a
microcontroller. Target uses are IoT devices such as drones and smart meters.

The project runs in two parts.

*Done so far*
- Benchmarked signature and key exchange algorithms on the ESP32, including several ML-KEM levels, to pick the design
- Classical tunnel: Ed25519 mutual authentication, X25519 key exchange, AES-256-GCM, rekeying, and a Python gateway. The full handshake is 346 bytes
- Post-quantum key exchange: X25519 replaced by ML-KEM-512 (FIPS 203)
- Compared against mutual TLS 1.3 and WireGuard on the same hardware
- Tested on a drone telemetry link, including attack and failure cases
- Web dashboard to run the gateway, register and flash devices, and show traffic with and without the tunnel

*In progress*
- Choosing and benchmarking a post-quantum signature scheme, then completing the fully post-quantum tunnel
- Full benchmarks of the post-quantum tunnel (time, memory and bytes on the wire)
- Many devices on one gateway, and a device-to-device tunnel tested with real sensor data
- Desktop management console
- Penetration testing of the whole system, with a written report

**[mldsa-esp32](https://github.com/shayanRaza92/mldsa-esp32)**, ML-DSA-44 (FIPS 204) signatures running on the ESP32

### Other projects

| Project | What it is |
|---|---|
| [esp32-aws-iot-smart-home-security](https://github.com/shayanRaza92/esp32-aws-iot-smart-home-security) | ESP32 node for fire, gas and tamper detection over MQTT/TLS to AWS IoT Core, with Lambda alerts and Grafana |
| [Implementation-Of-HSRP-VRRP-And-GLBP](https://github.com/shayanRaza92/Implementation-Of-HSRP-VRRP-And-GLBP) | Gateway redundancy protocols set up and compared |
| [rtl-to-gds-vtr-librelane](https://github.com/shayanRaza92/rtl-to-gds-vtr-librelane) | 5-stage pipelined RISC-V CPU, taken through FPGA (VTR) and ASIC (LibreLane) flows |
| [KarPool](https://github.com/shayanRaza92/KarPool_Software_Engineering_Project) | Carpooling web app, team software engineering project |

### Tools I use

**Security and crypto:** libsodium, mbedTLS, mlkem-native, Wireshark, OpenSSL<br>
**Embedded:** ESP32, Arduino / ESP-IDF, C, C++<br>
**Software:** Python, TypeScript, FastAPI, React, SQL<br>
**Networking and cloud:** TCP/IP, MQTT, Cisco routing, AWS IoT<br>
**Hardware design:** Verilog, Icarus Verilog, GTKWave

### GitHub activity

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=shayanRaza92&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=shayanRaza92&theme=github" alt="Contributions over the last year" width="700">
  </picture>
</p>
<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=shayanRaza92&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=shayanRaza92&theme=github" alt="GitHub stats" width="345">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=shayanRaza92&theme=github_dark">
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=shayanRaza92&theme=github" alt="Languages by commit" width="345">
  </picture>
</p>

### Contact

[LinkedIn](https://www.linkedin.com/in/shayan-raza9214) · shayanraza2333@gmail.com
