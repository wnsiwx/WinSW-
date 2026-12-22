<div align="center">

# ⚙️ WinSW — Windows Service Wrapper 🚀

### **Run Any Executable, Java JAR, or Script as a Native Windows Service** 🛡️

<p>
  <b>WinSW (Windows Service Wrapper)</b> is a lightweight, open-source wrapper that turns any standard application into a reliable background daemon on Windows using a portable XML or YAML configuration file.
</p>

<p>
  🪟 <b>Windows 7 – 11 & Server</b> • 📄 <b>XML / YAML Config</b> • 🔄 <b>Auto-Restart</b> • 📦 <b>Single Binary</b> • 📜 <b>MIT License</b>
</p>

---

## 📌 What is WinSW?

**WinSW (Windows Service Wrapper)** converts any standard Windows executable, script, or runtime into a native background service managed by the Windows Service Control Manager (SCM). Unlike registry-based tools, WinSW reads settings from a portable **XML or YAML file** placed next to the binary—making deployments clean, reproducible, and ready for version control.

---

## ✨ Core Capabilities & Features

📄 **Declarative XML & YAML Configuration** — Define service ID, executable path, arguments, working directory, and environment variables in one human-readable config file.

🔄 **Automatic Crash Recovery & Watchdog** — Continuously monitors wrapped child processes and automatically restarts crashed or unresponsive services with configurable failure delays.

📝 **Built-In Rolling Log Rotation** — Captures `stdout` and `stderr` console streams with size-based, time-based, or append-mode log rotation to prevent disk overflow.

🧩 **Universal Runtime Compatibility** — Wraps Java `.jar` archives, `.NET` binaries, Python, Node.js, Go, Ruby, PHP, and PowerShell scripts without modifying source code.

🛑 **Graceful Shutdown & Process Tree Cleanup** — Sends `Ctrl+C` or `WM_CLOSE` signals before forceful termination and cleanly stops child process trees to prevent orphan daemons.

🌐 **Pre-Start Hooks & Auto-Download** — Supports downloading remote artifacts on startup and executing custom pre-start or post-stop actions automatically.

🔐 **Flexible Windows Service Accounts** — Runs background daemons under `LocalSystem`, `NetworkService`, `LocalService`, or custom domain user accounts with dependency support.

---

## 🆚 WinSW vs NSSM vs Native Tools

| Feature | ⚙️ WinSW | 🔧 NSSM | 🛠️ `sc.exe` |
| :--- | :---: | :---: | :---: |
| **Configuration Storage** | 📄 Portable XML / YAML | 🗄️ Windows Registry | 🗄️ Windows Registry |
| **Git & CI/CD Friendly** | ✅ Native | ⚠️ CLI scripting needed | ⚠️ Limited |
| **Runs non-service `.exe` & scripts** | ✅ Yes | ✅ Yes | ❌ No |
| **Auto-restart on crash** | ✅ Full | ✅ Full | ⚠️ Basic |
| **Built-in log rotation** | ✅ Rolling / Size / Time | ✅ Size / Time | ❌ No |
| **Graceful child tree shutdown** | ✅ Yes | ✅ Yes | ❌ No |
| **ARM64 Windows support** | ✅ Native | ⚠️ x86/x64 only | ✅ Yes |

---

## 🎯 Popular Use Cases

☕ **Java & Spring Boot Microservices** — Run standalone `.jar` applications on Windows Server with custom JVM memory flags and rolling log files.

🐍 **Python & Node.js Background Workers** — Host FastAPI, Django, Flask, Express, NestJS, and 24/7 automation bots from system boot.

🔧 **DevOps, CI/CD & Reverse Proxies** — Wrap Jenkins agents, GitLab runners, Prometheus exporters, Nginx, Caddy, and Traefik cleanly.

📦 **Software Packaging & Installers** — Bundle WinSW inside commercial or open-source Windows installers for zero-friction service registration.

---

## ❓ Frequently Asked Questions

### What is the difference between WinSW and NSSM?
**WinSW** stores all settings in a portable **XML or YAML file** alongside the executable (ideal for Git repositories, CI/CD pipelines, and bundled installers), whereas **NSSM** writes configuration into the Windows Registry and includes a visual GUI editor.

### Does WinSW require .NET to be installed on the server?
No. Official WinSW releases include self-contained native executables (`WinSW-x64.exe`, `WinSW-x86.exe`, `WinSW-arm64.exe`) that run out of the box without requiring a separate .NET Runtime installation.

### Is WinSW free for commercial and enterprise projects?
Yes. WinSW is distributed under the permissive **MIT License**, making it completely free for personal, open-source, and commercial Windows Server deployments.

---

## 🏷️ Related Topics & Keywords

`winsw` `windows-service-wrapper` `windows-service` `background-service` `daemon-manager` `java-service` `xml-config` `yaml-config` `auto-restart` `log-rotation` `windows-server` `devops-windows` `nssm-alternative`

---

*Built for portable, version-controlled, and rock-solid Windows service management.* ✨

</div>
