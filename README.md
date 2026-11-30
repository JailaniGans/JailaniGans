<div align="center">
  <img src="assets/hero.svg" alt="Jailani (JailaniGans) — software developer building systems, graphics, and security tools" width="100%" />

  <a href="https://github.com/JailaniGans">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=7AA2F7&center=true&vCenter=true&width=640&lines=Halo%2C+saya+Jailani+%F0%9F%91%8B;I+build+engines%2C+scanners+and+tools;Vulkan+%C2%B7+Rust+%C2%B7+C%2B%2B+%C2%B7+Security;Political+Science+student+%2B+low-level+hacker" alt="Typing animation" />
  </a>

  <p>
    <img src="https://komarev.com/ghpvc/?username=JailaniGans&label=Profile+views&color=7aa2f7&style=flat-square" alt="Profile views" />
    <img src="https://img.shields.io/github/followers/JailaniGans?label=Followers&style=flat-square&color=bb9af7" alt="Followers" />
    <img src="https://img.shields.io/github/stars/JailaniGans/Vulkana?label=Vulkana+stars&style=flat-square&color=e0af68" alt="Vulkana stars" />
    <img src="https://img.shields.io/github/stars/JailaniGans/artemis?label=Artemis+stars&style=flat-square&color=9ece6a" alt="Artemis stars" />
  </p>

  <p>
    <a href="https://github.com/JailaniGans/Vulkana"><img src="https://img.shields.io/badge/Vulkana-Vulkan_Engine-AC162C?style=for-the-badge&logo=vulkan&logoColor=white" alt="Vulkana" /></a>
    <a href="https://github.com/JailaniGans/artemis"><img src="https://img.shields.io/badge/Artemis-Rust_Recon_CLI-DEA584?style=for-the-badge&logo=rust&logoColor=black" alt="Artemis" /></a>
    <a href="https://github.com/JailaniGans?tab=repositories"><img src="https://img.shields.io/badge/All_Repos-181717?style=for-the-badge&logo=github&logoColor=white" alt="All repos" /></a>
  </p>
</div>

---

## // about

> Self-taught developer building low-level systems, graphics, and security tools.

Halo! I'm **Jailani**, a self-taught developer from **Jambi, Indonesia** 🇮🇩. By day I study **Political Science at Universitas Jambi**; the rest of my hours go into understanding how software really works once the framework is taken away.

I like small, sharp tools, readable systems, and projects that teach me something I can't unlearn.

<table>
<tr>
<td width="55%" valign="top">

### 🧭 Quick facts

- 🎓 Political Science student @ Universitas Jambi
- 📍 Based in Jambi, Indonesia
- 🔭 Curious about where **democracy, digital systems and security** meet
- 🏛️ Into local culture too: I built an AR app for **Jambi batik**
- 🛠️ Self-taught: C++, Rust, Vulkan, Linux, web
- 🧪 Learning GPU-driven rendering and Rust systems design
- 🗣️ Fluent in **Bahasa Indonesia** and English
- ⚡ Ask me about: Vulkan, recon tooling, CMake, game-engine architecture

</td>
<td width="45%" valign="top">

### 🎮 Player card

```text
 ┌──────────────────────────────┐
 │  JAILANI        Lv. 20       │
 │  Class : Systems Tinkerer    │
 │  Guild : Universitas Jambi   │
 ├──────────────────────────────┤
 │  C++/Vulkan  ████████░░  80% │
 │  Rust        ███████░░░  70% │
 │  Security    ███████░░░  70% │
 │  Web / React ██████░░░░  60% │
 │  Coffee      ██████████ 100% │
 ├──────────────────────────────┤
 │  Quest : ship Vulkana v1     │
 └──────────────────────────────┘
```

<sub>Self-assessed, for fun. Adjust the bars as you level up.</sub>

</td>
</tr>
</table>

## // what I work on

| Area | What you'll find |
|---|---|
| 🎨 **Graphics** | Vulkan rendering, swapchains, pipelines, buffers, ECS, game-engine architecture |
| ⚙️ **Systems** | C++/Rust, CMake, Linux, GPU boilerplate, CLI tools, developer infrastructure |
| 🔐 **Security** | Web reconnaissance, endpoint discovery, hidden-parameter probing, safe-by-default scanning |
| 🌐 **Web & apps** | React, Node.js, Flutter, Unity, Roblox, full-stack tools |

## // now

- 🔨 Building **Vulkana**, a Vulkan game engine / rendering framework from scratch
- 🚀 Shipping **Artemis**, a Rust reconnaissance CLI that maps hidden paths and parameters
- 📚 Learning GPU-driven rendering and Rust systems design
- 🧼 Keeping things minimal, readable, and reproducible

## // featured

<table>
<tr>
<td width="50%">
  <a href="https://github.com/JailaniGans/Vulkana">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=JailaniGans&repo=Vulkana&theme=tokyonight&hide_border=true" alt="Vulkana" />
  </a>
</td>
<td width="50%">
  <a href="https://github.com/JailaniGans/artemis">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=JailaniGans&repo=artemis&theme=tokyonight&hide_border=true" alt="Artemis" />
  </a>
</td>
</tr>
</table>

| Repo | What it is | Stack |
|---|---|---|
| **[Vulkana](https://github.com/JailaniGans/Vulkana)** | Low-level C++ engine that handles Vulkan boilerplate (instance, device, swapchain, pipeline, buffers, main loop) so game logic can start at `onInit()`. | `C++17` `Vulkan 1.3` `CMake` `GLFW` `GLM` `EnTT` `VMA` `Volk` |
| **[Artemis](https://github.com/JailaniGans/artemis)** | Active web reconnaissance: crawl, parse HTML/JS/sitemaps/OpenAPI, probe bounded paths, confirm hidden parameters. SQLite history. v1.1.0. | `Rust` `CLI` `SQLite` `MIT` |

<details>
<summary><b>🌋 Vulkana — engine notes</b></summary>

- Vulkan game engine / rendering framework built from scratch.
- C++17, Vulkan 1.3, CMake; Windows / Linux / macOS.
- Dependencies vendored as submodules; no separate Vulkan SDK setup required.
- Subclass `Vulkana::Application` and implement `onInit`, `onUpdate`, `onRender`, `onCleanup`.

```cpp
class MyGame : public Vulkana::Application {
    void onInit()    override { /* create entities, load assets */ }
    void onUpdate()  override { /* game logic */ }
    void onRender()  override { /* draw */ }
    void onCleanup() override { /* free resources */ }
};
```

- Source: https://github.com/JailaniGans/Vulkana

</details>

<details>
<summary><b>🏹 Artemis — recon notes</b></summary>

- `artemis scan <TARGET>...`
- Discovers HTML, forms, JavaScript, robots, sitemap, OpenAPI, metadata.
- Bounded active path probes + hidden query-parameter confirmation.
- Scope rules, rate limits, private-network guard, no automatic WAF evasion.
- History stored in SQLite; `--no-database` leaves no record.
- Windows MSI v1.1.0 + `cargo install --git`.
- ⚠️ Use only on targets you own or have written permission to test.
- Source: https://github.com/JailaniGans/artemis

</details>

## // more projects

| Repo | Language | Notes |
|---|---|---|
| **[Jelajah-batik-jambi-AR](https://github.com/JailaniGans/Jelajah-batik-jambi-AR)** | Kotlin | Jambi batik AR repository |
| **[sdl_learning](https://github.com/JailaniGans/sdl_learning)** | C++ | SDL learning repo |
| **[lemanRPG](https://github.com/JailaniGans/lemanRPG)** | C++ | RPG learning project |
| **[JailaniGans](https://github.com/JailaniGans/JailaniGans)** | Markdown + SVG | This profile README |

## // stats

<div align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=JailaniGans&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="GitHub stats" />
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=JailaniGans&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Top languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=JailaniGans&theme=tokyonight&hide_border=true" alt="Contribution streak" />
</div>

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=JailaniGans&theme=tokyo-night&hide_border=true&area=true" alt="Contribution activity graph" width="100%" />
</div>

### 🏆 Trophies

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=JailaniGans&theme=onedark&no-frame=true&no-bg=true&margin-w=8&row=1&column=7" alt="GitHub trophies" />
</div>

## // minigame: snake

Every day, the snake eats my contribution graph. Keep committing to feed it 🐍

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JailaniGans/JailaniGans/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JailaniGans/JailaniGans/output/github-snake.svg" />
    <img alt="Contribution snake game" src="https://raw.githubusercontent.com/JailaniGans/JailaniGans/output/github-snake.svg" />
  </picture>
</div>

<sub>Needs the workflow in <code>.github/workflows/snake.yml</code>; see the setup notes. Until it runs once, this image stays empty.</sub>

## // quest log

- [x] Ship Artemis v1.1.0
- [x] Get a Vulkan triangle on screen
- [ ] Release Vulkana with an ECS + voxel rendering demo
- [ ] Master GPU-driven rendering
- [ ] Write a blog post on how Vulkana works
- [ ] Contribute to an open-source Rust security project

## // stack

### Languages

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,rust,python,go,dart,js,ts,kotlin&perline=8" alt="C++ Rust Python Go Dart JavaScript TypeScript Kotlin" />
</p>

### Graphics

<p align="center">
  <img src="https://cdn.simpleicons.org/vulkan/AC162C" width="48" alt="Vulkan" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/opengl/5586A4" width="48" alt="OpenGL" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/webassembly/654FF0" width="48" alt="WebAssembly" />
</p>

<p align="center"><sub><code>Vulkan</code> · <code>GLSL</code> · <code>OpenGL</code> · <code>WebAssembly</code> · <code>GLFW</code> · <code>GLM</code> · <code>VMA</code> · <code>EnTT</code></sub></p>

### Systems & infrastructure

<p align="center">
  <img src="https://skillicons.dev/icons?i=cmake,docker,linux,windows,git,github,githubactions,sqlite,vscode&perline=9" alt="CMake Docker Linux Windows Git GitHub GitHub Actions SQLite VS Code" />
</p>

### Web & apps

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,react,nodejs,flutter,unity&perline=6" alt="HTML CSS React Node.js Flutter Unity" />
</p>

<p align="center"><sub>Also: Roblox (Luau) · Icons via <a href="https://skillicons.dev">skillicons.dev</a></sub></p>

## // beyond code

- 🏛️ Political science: democracy, institutions and how digital systems shape public life
- 🧵 Jambi heritage: batik and local culture, one reason I built an AR app around it
- 🧠 Learning in public: small experiments, notes, and tools

<!-- Add your own: music you code to, games you play, books, hobbies. -->

## // let's connect

<p align="center">
  <a href="https://github.com/JailaniGans"><img src="https://img.shields.io/badge/GitHub-JailaniGans-181717?style=for-the-badge&logo=github" alt="GitHub" /></a>
  <!-- Uncomment and fill in what you use:
  <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://linkedin.com/in/YOUR_ID"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" /></a>
  <a href="https://instagram.com/YOUR_ID"><img src="https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
  -->
</p>

## // belief

> Build things that teach you something.
>
> You don't need permission to build the thing you want to understand.

<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random dev quote" />
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" width="100%" alt="" />

<div align="center">
  <a href="https://github.com/JailaniGans">GitHub</a> ·
  <sub>JailaniGans · profile README</sub>
</div>
