<div align="center">
  <img src="assets/hero.svg" alt="Jailani: systems, graphics and security. Self-taught developer from Jambi, Indonesia. Political Science student at Universitas Jambi." width="100%" />
  <br />
  <a href="https://github.com/JailaniGans/Vulkana"><b>Vulkana</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/JailaniGans/artemis"><b>Artemis</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/JailaniGans?tab=repositories"><b>All repositories</b></a> &nbsp;·&nbsp;
  <a href="https://www.instagram.com/jaiiii.bkbg/"><b>Instagram</b></a>
</div>

<!-- Typing animation (best-effort external widget; page reads fine without it).
     Host: readme-typing-svg.demolab.com -->
<div align="center">
  <img alt="Rotating intro: I build engines, scanners and tools; Vulkan · Rust · C++ · Security; Halo dari Jambi, Indonesia" src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=20&duration=3500&pause=1200&color=D9A441&center=true&vCenter=true&width=640&height=44&lines=I+build+engines%2C+scanners+and+tools;Vulkan+%C2%B7+Rust+%C2%B7+C%2B%2B+%C2%B7+Security;Halo+dari+Jambi%2C+Indonesia" width="80%" />
</div>

<img src="assets/divider.svg" width="100%" alt="" />

## 01 — About

Halo, saya Jailani. I'm a self-taught developer from Jambi, Indonesia. I study Political Science at Universitas Jambi, and most of my free hours go into understanding how software really works once the framework is taken away.

> Small, sharp tools. Readable systems. Projects that teach me something I can't unlearn.

<table>
  <tr><td width="130"><sub><b>BASED IN</b></sub></td><td>Jambi, Indonesia</td></tr>
  <tr><td><sub><b>STUDYING</b></sub></td><td>Political Science, Universitas Jambi</td></tr>
  <tr><td><sub><b>BUILDING</b></sub></td><td>Vulkana (a Vulkan 1.3 engine, C++17) and Artemis (a Rust recon CLI)</td></tr>
  <tr><td><sub><b>LEARNING</b></sub></td><td>GPU-driven rendering and Rust systems design</td></tr>
  <tr><td><sub><b>OFF-SCREEN</b></sub></td><td>Jambi batik and local culture. I built an AR app around it.</td></tr>
  <tr><td><sub><b>SPEAKS</b></sub></td><td>Bahasa Indonesia, English</td></tr>
</table>

<img src="assets/divider.svg" width="100%" alt="" />

## 02 — Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/JailaniGans/Vulkana">
        <img src="assets/card-vulkana.svg" width="100%" alt="Vulkana, a Vulkan game engine in C++17" />
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JailaniGans/artemis">
        <img src="assets/card-artemis.svg" width="100%" alt="Artemis, a Rust web reconnaissance CLI" />
      </a>
    </td>
  </tr>
</table>

<details>
<summary><b>Vulkana, engine notes</b></summary>

<br />

- Windows, Linux and macOS; C++17, Vulkan 1.3, CMake.
- Dependencies are vendored as submodules, so there is no separate Vulkan SDK setup.
- Graphics stack: Vulk · VMA · GLFW · GLM · EnTT.
- Subclass `Vulkana::Application` and implement `onInit`, `onUpdate`, `onRender`, `onCleanup`.

```cpp
class MyGame : public Vulkana::Application {
    void onInit()    override { /* create entities, load assets */ }
    void onUpdate()  override { /* game logic */ }
    void onRender()  override { /* draw */ }
    void onCleanup() override { /* free resources */ }
};
```

</details>

<details>
<summary><b>Artemis, recon notes</b></summary>

<br />

- <code>artemis scan &lt;TARGET&gt;...</code> discovers HTML, forms, JavaScript, robots, sitemap, OpenAPI and metadata.
- Bounded active path probes and hidden query-parameter confirmation.
- Scope rules, rate limits, a private-network guard, and no automatic WAF evasion.
- History lives in SQLite; `--no-database` leaves no record.
- Windows MSI v1.1.0, or `cargo install --git`. MIT.
- **Use it only on targets you own or have written permission to test.**

</details>

**Also made**

| Project | Stack | About |
|---|---|---|
| [Jelajah-batik-jambi-AR](https://github.com/JailaniGans/Jelajah-batik-jambi-AR) | Kotlin | Augmented reality for Jambi batik |
| [sdl_learning](https://github.com/JailaniGans/sdl_learning) | C++ | Notes and experiments with SDL |
| [lemanRPG](https://github.com/JailaniGans/lemanRPG) | C++ | An RPG learning project |

<img src="assets/divider.svg" width="100%" alt="" />

## 03 — Toolbox

<img src="assets/skills.svg" width="100%" alt="Toolbox. Graphics: Vulkan 1.3, Vulk, VMA, GLSL, OpenGL, WebAssembly, EnTT, GLFW, GLM. Systems: C++17, Rust, Python, Go, CMake, Linux, Docker, Git, SQLite. Security: web reconnaissance, endpoint discovery, hidden-parameter probing, scope rules, rate limits. Web and apps: React, Node.js, TypeScript, JavaScript, Flutter, Dart, Unity, Roblox, Kotlin." />

<p align="center"><sub>Also writing: Python · Go · Dart · TypeScript</sub></p>

<img src="assets/divider.svg" width="100%" alt="" />

## 04 — Live stats

<!-- Best-effort external widgets; the page reads well with every widget missing.
     One host per widget, named in the comment above each, so it can be swapped
     for a self-hosted deployment. No widget is required for the rest of the page. -->

<div align="center">
  <!-- Host: github-stats-extended.vercel.app (maintained successor of github-readme-stats, drop-in compatible) -->
  <img src="https://github-stats-extended.vercel.app/api?username=JailaniGans&show_icons=true&bg_color=0d1030&title_color=d9a441&text_color=f4ead5&icon_color=c8553d&border_color=4a3f2a&border_radius=16" width="49%" alt="GitHub stats for JailaniGans: total stars, commits, pull requests, issues and contributions" />
  <!-- Host: github-stats-extended.vercel.app -->
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=JailaniGans&layout=donut&langs_count=6&bg_color=0d1030&title_color=d9a441&text_color=f4ead5&border_color=4a3f2a&border_radius=16" width="49%" alt="Most used languages by JailaniGans, donut chart of the top 6" />
</div>

<!-- FALLBACK (self-hosted, regenerated daily by .github/workflows/stats-cards.yml):
     if a stats host is down or rate-limited, replace the two stats images with
       <img src="./profile/stats.svg" width="49%" alt="GitHub stats" />
       <img src="./profile/top-langs.svg" width="49%" alt="Most used languages" />
     once stats-cards.yml has run. The local cards count public repos only. -->

<div align="center">
  <!-- Host: streak-stats.demolab.com -->
  <img src="https://streak-stats.demolab.com/?user=JailaniGans&background=0d1030&border=4a3f2a&stroke=4a3f2a&ring=d9a441&fire=c8553d&currStreakNum=f4ead5&sideNums=f4ead5&currStreakLabel=d9a441&sideLabels=cfc7b4&dates=8f93b8" width="100%" alt="Contribution streak for JailaniGans: current streak, longest streak and total contributions" />
</div>

<div align="center">
  <!-- Host: github-profile-trophy.vercel.app -->
  <img src="https://github-profile-trophy.vercel.app/?username=JailaniGans&theme=nord&no-bg=true&no-frame=true" width="100%" alt="GitHub profile trophies for JailaniGans" />
</div>

<!-- Badges: shields.io, style=flat-square, labelColor=0d1030 -->
<div align="center">
  <img src="https://img.shields.io/github/followers/JailaniGans?style=flat-square&labelColor=0d1030&color=d9a441" alt="GitHub followers" />
  <img src="https://img.shields.io/github/stars/JailaniGans/Vulkana?style=flat-square&labelColor=0d1030&color=d9a441" alt="Stars on Vulkana" />
  <img src="https://img.shields.io/github/stars/JailaniGans/artemis?style=flat-square&labelColor=0d1030&color=d9a441" alt="Stars on Artemis" />
  <img src="https://img.shields.io/github/last-commit/JailaniGans/JailaniGans?style=flat-square&labelColor=0d1030&color=d9a441" alt="Last commit on this profile repo" />
</div>

<img src="assets/divider.svg" width="100%" alt="" />

## 05 — Now

- Building Vulkana, a Vulkan engine from scratch: ECS, voxel rendering, minimal boilerplate.
- Shipping Artemis, a reconnaissance CLI that stays inside the scope you give it.
- Learning GPU-driven rendering and Rust systems design.
- Keeping everything minimal, readable and reproducible.

<img src="assets/divider.svg" width="100%" alt="" />

## 06 — Playground

Every day the snake eats my contribution graph. Keep committing to feed it.

<!-- Best-effort external widget generated by .github/workflows/snake.yml (Platane/snk) on the `output` branch.
     Host: raw.githubusercontent.com. Page reads well if it is missing. -->
<div align="center">
  <img alt="Contribution snake animation eating my contribution graph" src="https://raw.githubusercontent.com/JailaniGans/JailaniGans/output/github-snake.svg" width="100%" />
</div>

<img src="assets/divider.svg" width="100%" alt="" />

<div align="center">

*Build things that teach you something.*
*You don't need permission to build the thing you want to understand.*

<!-- Contact badges: shields.io, style=flat-square -->
<a href="https://github.com/JailaniGans"><img src="https://img.shields.io/badge/GitHub-JailaniGans-d9a441?style=flat-square&labelColor=0d1030&logo=github&logoColor=d9a441" alt="GitHub: JailaniGans" /></a>
<a href="https://www.instagram.com/jaiiii.bkbg/"><img src="https://img.shields.io/badge/Instagram-jaiiii.bkbg-c8553d?style=flat-square&labelColor=0d1030&logo=instagram&logoColor=f4ead5" alt="Instagram: jaiiii.bkbg" /></a>

</div>
