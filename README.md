<div align="center">

# Hi, I'm Shravan 👋

<a href="https://shravsun.com">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=5865F2&center=true&vCenter=true&width=620&lines=Self-taught+programmer;Running+a+homelab+on+a+Raspberry+Pi+5;Robotics+%E2%80%A2+Network+security+%E2%80%A2+Self-hosting;Python+%E2%80%A2+Swift+%E2%80%A2+Kotlin+%E2%80%A2+JavaScript" alt="Typing intro" />
</a>

<p>
  <a href="https://shravsun.com"><img src="https://img.shields.io/badge/Website-shravsun.com-5865F2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://github.com/shravsun14?tab=repositories"><img src="https://img.shields.io/badge/Repositories-browse-1a1b27?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a>
</p>

</div>

### About me

- 🛠️ I like building **practical things that run every day**: a self-hosted homelab, a plant that waters itself, apps I use for exams and focus.
- 🏠 My **Raspberry Pi 5** runs 20+ Docker services behind Traefik, a Cloudflare Tunnel and Authentik single sign-on.
- 🤖 I got into programming through **VEX IQ robotics**. I was assistant programmer on a team that won a **national-level programming award**.
- 🔐 Currently interested in **network security**, Linux and infrastructure, and how to make self-hosted services safe to expose to the internet.
- 🧠 Some projects are coded entirely by me. On others I designed the system and used AI to help write the code.

---

### ⭐ Featured

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/shravsun14/home-server">🏠 home-server</a></h4>
      <p>The infrastructure-as-code for my Raspberry Pi 5 homelab. Every service is a Docker Compose stack: Traefik, Authentik SSO (forward-auth, OIDC, LDAP), a Cloudflare Tunnel, AdGuard Home, Nextcloud, Vaultwarden, Home Assistant, Matrix, Grafana and more. No open HTTP ports, and secrets kept out of Git.</p>
      <p>
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
        <img src="https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" alt="Traefik" />
        <img src="https://img.shields.io/badge/Authentik-FD4B2D?style=flat-square&logo=authentik&logoColor=white" alt="Authentik" />
        <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/shravsun14/smart-plant-feeder">🌱 smart-plant-feeder</a></h4>
      <p>An IoT plant watering system. A Raspberry Pi 3 reads a soil moisture sensor and drives the pump, grow light and camera. My Pi 5 polls it over Tailscale, stores moisture history and hourly timelapse photos, schedules the light, and serves a React dashboard behind SSO.</p>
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
  <img src="https://skillicons.dev/icons?i=python,swift,kotlin,js,react,nodejs,html,css,tailwind,fastapi,flask,sqlite&perline=12" alt="Languages and frameworks" />
  <br />
  <img src="https://skillicons.dev/icons?i=docker,nginx,linux,raspberrypi,bash,cloudflare,git,vscode,androidstudio&perline=12" alt="Infrastructure and tools" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white" alt="Traefik" />
  <img src="https://img.shields.io/badge/Authentik-FD4B2D?style=for-the-badge&logo=authentik&logoColor=white" alt="Authentik" />
  <img src="https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white" alt="Tailscale" />
  <img src="https://img.shields.io/badge/Home%20Assistant-41BDF5?style=for-the-badge&logo=homeassistant&logoColor=white" alt="Home Assistant" />
  <img src="https://img.shields.io/badge/Onshape-165C88?style=for-the-badge" alt="Onshape" />
  <img src="https://img.shields.io/badge/VEX%20Robotics-DA291C?style=for-the-badge&logoColor=white" alt="VEX Robotics" />
</p>

---

### 📊 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=shravsun14&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <a href="https://shravsun.com">🌐 shravsun.com</a>
</p>
