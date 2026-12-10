<div align="center">

# Hi, I'm Shravan 👋

<a href="https://shravsun.com">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=5865F2&center=true&vCenter=true&width=620&lines=Self-taught+programmer;Running+a+homelab+on+a+Raspberry+Pi;Robotics+%E2%80%A2+Network+infrastructure+%E2%80%A2+Self-hosting;Python+%E2%80%A2+Swift+%E2%80%A2+HTML%2FCSS+%E2%80%A2+JavaScript" alt="Typing intro" />
</a>

<p>
  <a href="https://shravsun.com"><img src="https://img.shields.io/badge/Website-shravsun.com-5865F2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://github.com/shravsun14?tab=repositories"><img src="https://img.shields.io/badge/Repositories-browse-1a1b27?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a>
</p>

</div>

### About me

- 🛠️ I like building **practical things that run every day**: a self-hosted homelab, a plant that waters itself, apps I use for exams and focus.
- 🏠 My **Raspberry Pi** runs 20+ Docker services behind Traefik, a Cloudflare Tunnel and Authentik single sign-on.
- 🤖 I got into programming through **VEX IQ robotics**. I was assistant programmer on a team that won a **national-level programming award**.
- 🔐 Currently interested in **network infrastructure**, Linux, and how to run self-hosted services reliably and safely on the internet.
- 🧠 Some projects are coded entirely by me. On others I designed the system and used AI to help write the code.

---

### ⭐ Featured

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/shravsun14/home-server">🏠 home-server</a></h4>
      <p>The infrastructure-as-code for my Raspberry Pi homelab. Every service is a Docker Compose stack: Traefik, Authentik SSO (forward-auth, OIDC, LDAP), a Cloudflare Tunnel, AdGuard Home, Nextcloud, Vaultwarden, Home Assistant, Matrix, Grafana and more. No open HTTP ports, and secrets kept out of Git.</p>
      <p>
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
        <img src="https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" alt="Traefik" />
        <img src="https://img.shields.io/badge/Authentik-FD4B2D?style=flat-square&logo=authentik&logoColor=white" alt="Authentik" />
        <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/shravsun14/smart-plant-feeder">🌱 smart-plant-feeder</a></h4>
      <p>An IoT plant watering system. A Raspberry Pi 3 reads a soil moisture sensor and drives the pump, grow light and camera. My home server polls it over Tailscale, stores moisture history and hourly timelapse photos, schedules the light, and serves a React dashboard behind SSO.</p>
      <p>
        <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white" alt="Raspberry Pi" />
        <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
        <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
        <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/shravsun14/phone-control">📱 phone-control</a></h4>
      <p>View and control my own Android phone from a browser in real time. It has screen streaming over WebSockets, remote taps and swipes through an AccessibilityService, end-to-end encryption (X25519 + NaCl box), and Authentik OIDC login.</p>
      <p>
        <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
        <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
        <img src="https://img.shields.io/badge/WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="WebSockets" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/shravsun14/keyboard-style-creator">🎹 keyboard-style-creator</a></h4>
      <p>A local audio studio that turns a song or its stems into Yamaha PSR-SX keyboard styles. It separates stems (Demucs), detects and clusters drum hits, arranges style sections, and exports MIDI, one-shot kits and an Expansion Manager guide.</p>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
      </p>
    </td>
  </tr>
</table>

### 🧩 More projects

| | Project | What it does | Built with |
|:-:|---|---|---|
| ⏱️ | [exam-clock](https://github.com/shravsun14/exam-clock) | Native macOS clock, countdown timer and stopwatch. Keeps the display awake during exams. | Swift, SwiftUI |
| 🔒 | [focus-and-alarm](https://github.com/shravsun14/focus-and-alarm) | Android app blocker plus an alarm that's very hard to dismiss, with a macOS companion app to configure it. | Kotlin, SwiftUI |
| 🗂️ | [files-organise](https://github.com/shravsun14/files-organise) | Indexes a folder, suggests how to organise it (optionally with a local Ollama model), and applies reviewed moves with rollback. | Python, FastAPI |
| 📝 | [text-page](https://github.com/shravsun14/text-page) | Minimal writing page. Saves in the browser, or privately to your account when signed in through SSO. | HTML, JS, Python |
| 📡 | [captive-portal](https://github.com/shravsun14/captive-portal) | Wi-Fi setup hotspot for headless Raspberry Pis, with its own DNS/DHCP responders and a network picker page. | Python, Flask |
| 🔳 | [wifi-qr-code-generator](https://github.com/shravsun14/wifi-qr-code-generator) | Command-line tool that makes a scan-to-join QR code for a Wi-Fi network. | Python |
| 🤖 | [vex-iq-slapshot-2022-2023](https://github.com/shravsun14/vex-iq-slapshot-2022-2023) | Robot code from the VEX IQ *Slapshot* season, from early scrimmages to the national championships. | VEXcode Blocks, Python |

---

### 🧰 Tech I use

<p align="center">
  <img src="https://img.shields.io/badge/Python-2EA043?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/HTML%2FCSS-2EA043?style=for-the-badge&logo=html5&logoColor=white" alt="HTML/CSS" />
  <img src="https://img.shields.io/badge/Swift-F28C28?style=for-the-badge&logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/JavaScript-F28C28?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python" width="48" height="48" alt="Python" title="Python" />
  <img src="https://skillicons.dev/icons?i=swift" width="48" height="48" alt="Swift" title="Swift" />
  <img src="https://skillicons.dev/icons?i=html" width="48" height="48" alt="HTML" title="HTML" />
  <img src="https://skillicons.dev/icons?i=css" width="48" height="48" alt="CSS" title="CSS" />
  <img src="https://skillicons.dev/icons?i=js" width="48" height="48" alt="JavaScript" title="JavaScript" />
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux" width="48" height="48" alt="Linux" title="Linux" />
  <img src="https://skillicons.dev/icons?i=raspberrypi" width="48" height="48" alt="Raspberry Pi" title="Raspberry Pi" />
  <img src="https://skillicons.dev/icons?i=docker" width="48" height="48" alt="Docker" title="Docker" />
  <img src="https://skillicons.dev/icons?i=bash" width="48" height="48" alt="Bash" title="Bash" />
  <img src="https://skillicons.dev/icons?i=git" width="48" height="48" alt="Git" title="Git" />
  <img src="https://skillicons.dev/icons?i=cloudflare" width="48" height="48" alt="Cloudflare" title="Cloudflare" />
  <img src="https://skillicons.dev/icons?i=vscode" width="48" height="48" alt="VS Code" title="VS Code" />
</p>

---

### 📊 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=shravsun14&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <a href="https://shravsun.com">🌐 shravsun.com</a>
</p>
