<h1 align="center">Hi, I'm Vishal 👋</h1>
<h3 align="center">Cyber Security Engineer · Malware Analysis · Blue Team Tooling</h3>

<p align="center">
B.Tech Computer Science & Engineering (4th Year) · Lovely Professional University<br>
Minor in Cyber Security · Cyber security enthusiast
</p>

---

## 👨‍💻 About Me
I'm a final-year B.Tech Computer Science and Engineering student at **Lovely
Professional University**, with a **minor in Cyber Security**. I'm passionate
about understanding how malicious software works and building defensive tools
that help analysts triage it quickly and safely.

My work sits at the intersection of **malware analysis**, **systems-level
programming** and **real-time graphics**. On the security side, I build static
analysis tools that inspect suspicious files without executing them. On the
graphics side, I build procedural worlds and game AI in Unity, which sharpens
my algorithmic thinking and performance optimization skills. I've worked on
several projects; the three below are the ones I'm featuring.

---

## 🔍 Areas of Focus
- **Malware triage & static analysis:** hashing, entropy profiling, PE32/PE32+ parsing, IOC extraction, heuristic risk scoring
- **Memory forensics (studying):** Windows process injection techniques and how Volatility plugins detect them
- **Systems programming:** zero-dependency C++14, bounds-checked binary parsers, unit testing, CI
- **Procedural content generation & real-time graphics:** terrain, GPU instancing, shaders, game AI

---

## 📌 Featured Projects

### 🛡️ [SentinelScope](https://github.com/vishalayush1/sentinel-scope)
**Zero-dependency C++14 static binary and malware triage analyzer.**
Inspects suspicious files safely without ever executing them and produces explainable, risk-scored reports.

- Cryptographic hashing: **MD5 and SHA-256 implemented from scratch**
- **Shannon entropy** profiling (whole-file and 4 KB blocks) to flag packed or encrypted payloads
- **Magic-byte detection** for PE, ELF, Mach-O, PDF, ZIP/OOXML, RAR, 7z, GZIP, PNG, JPEG and scripts, with extension-spoofing detection
- **Bounds-checked PE32/PE32+ parser:** architecture, subsystem, entry point, ASLR/DEP/CFG, section table, RWX sections, overlay data, import directory
- Flags security-sensitive Windows APIs (process injection, networking, crypto, anti-debug)
- **ASCII and UTF-16LE string extraction** with IOC detection: URLs, IPv4 addresses, registry persistence keys, suspicious shell/LOLBin commands
- **Explainable heuristic engine:** 11 named rules (e.g. `SIG-MISMATCH`, `ENT-PACKED`, `PE-RWX`, `PE-APIS`), 0-100 risk score, LOW to CRITICAL verdicts
- Text, JSON and Markdown report output
- Built with CMake / Make / g++, unit tests and a GitHub Actions CI workflow, MIT licensed

**Tech:** C++14 · CMake · Make · GCC / Clang / MSVC · GitHub Actions · PE file format

---

### 🌄 [Procedural Terrain & Graphics Simulation](https://github.com/vishalayush1/Procedural-Terrain-Graphics-Simulation)
**Unity 6 (HDRP) computer graphics and procedural content generation simulation.** ([Demo on YouTube](https://youtu.be/-cHhk1ndGOA))

- **Multi-octave Perlin noise terrain** with power-curve redistribution, single/multi-center island masking, automatic height-based texture painting and a 2D minimap
- **Chunk-based GPU instancing** (`Graphics.DrawMeshInstanced`) with blue-noise distribution, slope/height filtering, frustum and distance culling
- **Flood-fill water detection** that finds terrain basins and places water planes automatically
- **Procedural texture synthesis** (sand, soil) using Voronoi distance fields and Perlin noise
- **Custom CPU particle system** built from scratch, with object pooling, gradients and billboarding
- **3D cellular-automata volumetric clouds**
- **NavMesh NPC AI:** Idle/Patrol/Chase/Attack state machine, vision-cone perception, raycast line-of-sight
- **Sphere-line quadratic intersection math** for multi-layer weapon hit detection
- Day/night cycle with HDRP lighting and fog, survival stats, inventory UI, and a `Unity.Profiling` performance monitor
- Custom **Shader Graph** shaders for water, fog and foliage

**Tech:** Unity 6 · C# · HDRP · Shader Graph · NavMesh (AI Navigation) · Unity.Profiling

---

### 🧠 Studied & Researched: ProcInjectionsFind (original work by Darshan M Tank)
**Volatility memory forensics plugin for detecting Windows process injection.**
*Original research and code by [Darshan M Tank](https://github.com/darshantank/ProcInjectionsFind). I studied this work to learn how injection is detected in memory.*

What I learned from studying it:
- The 8 injection techniques it targets: Remote DLL, Remote Thread, PE injection, Reflective DLL, Process Hollowing, Thread Hijacking, APC injection and AtomBombing
- How detection works by inspecting **VADs** (Virtual Address Descriptors), thread-to-VAD mapping, unbacked memory regions and RWX private memory
- Offline memory-image analysis and live VM introspection (VMI)

**Tech studied:** Python · Volatility · distorm3 · Windows memory internals

---

## 🛠 Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | C++14, C#, Python (read and studied) |
| **Security / Analysis** | Static malware analysis, PE32/PE32+ format, entropy analysis, hashing (MD5, SHA-256), IOC extraction, heuristic scoring, memory forensics concepts (Volatility) |
| **Game Dev / Graphics** | Unity 6, HDRP, Shader Graph, NavMesh, GPU instancing, procedural generation |
| **Build & DevOps** | CMake, Make, GCC / Clang / MSVC, Git, GitHub, GitHub Actions |
| **Concepts** | Algorithms, spatial partitioning, finite state machines, object pooling, unit testing |

---

## 🎓 Education
**B.Tech, Computer Science & Engineering** (Minor: Cyber Security)
Lovely Professional University · 4th Year

---

## 🎯 Currently Learning
Dynamic malware analysis · YARA rules · Volatility 3 and memory forensics · Reverse engineering (IDA, x64dbg)

## 🤝 Looking For
Internships and entry-level roles in malware analysis, DFIR, detection engineering and security tooling.

---

## 📫 Connect
[LinkedIn](https://in.linkedin.com/in/vishal-ayush) · ayush.worksmart@gmail.com
