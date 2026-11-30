<div align="center">
  <img src="assets/hero.svg" alt="Jailani: systems, graphics and security. Political Science student at Universitas Jambi, Indonesia." width="100%" />
  <p>
    <a href="https://github.com/JailaniGans/Vulkana"><b>Vulkana</b></a> &nbsp;·&nbsp;
    <a href="https://github.com/JailaniGans/artemis"><b>Artemis</b></a> &nbsp;·&nbsp;
    <a href="https://github.com/JailaniGans?tab=repositories"><b>All repositories</b></a> &nbsp;·&nbsp;
    <a href="https://www.instagram.com/jaiiii.bkbg/"><b>Instagram</b></a>
  </p>
</div>

<img src="assets/divider.svg" width="100%" alt="" />

## 01 — About

Halo, saya Jailani. I'm a self-taught developer from Jambi, Indonesia. I study Political Science at Universitas Jambi, and most of my free hours go into understanding how software really works once the framework is taken away.

> Small, sharp tools. Readable systems. Projects that teach me something I can't unlearn.

<table>
  <tr><td width="130"><sub><b>BASED IN</b></sub></td><td>Jambi, Indonesia</td></tr>
  <tr><td><sub><b>STUDYING</b></sub></td><td>Political Science, Universitas Jambi</td></tr>
  <tr><td><sub><b>BUILDING</b></sub></td><td>Vulkana (a Vulkan engine) and Artemis (a Rust recon CLI)</td></tr>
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

- `artemis scan <TARGET>...` discovers HTML, forms, JavaScript, robots, sitemap, OpenAPI and metadata.
- Bounded active path probes and hidden query-parameter confirmation.
- Scope rules, rate limits, a private-network guard, and no automatic WAF evasion.
- History lives in SQLite; `--no-database` leaves no record.
- Windows MSI v1.1.0, or `cargo install --git`.
- Use it only on targets you own or have written permission to test.

</details>

**Also made**

| Project | Stack | About |
|---|---|---|
| [Jelajah-batik-jambi-AR](https://github.com/JailaniGans/Jelajah-batik-jambi-AR) | Kotlin | Augmented reality for Jambi batik |
| [sdl_learning](https://github.com/JailaniGans/sdl_learning) | C++ | Notes and experiments with SDL |
| [lemanRPG](https://github.com/JailaniGans/lemanRPG) | C++ | An RPG learning project |

<img src="assets/divider.svg" width="100%" alt="" />

## 03 — Toolbox

<img src="assets/skills.svg" width="100%" alt="Toolbox. Graphics: Vulkan 1.3, GLSL, OpenGL, WebAssembly, EnTT, GLFW, GLM, VMA. Systems: C++17, Rust, CMake, Linux, Docker, Git, SQLite. Security: web reconnaissance, endpoint discovery, hidden-parameter probing. Web and apps: React, Node.js, Flutter, Unity, Roblox, Kotlin." />

<p align="center"><sub>Also writing: Python · Go · Dart · TypeScript</sub></p>

<img src="assets/divider.svg" width="100%" alt="" />

## 04 — Now

- Building Vulkana, a Vulkan engine from scratch: ECS, voxel rendering, minimal boilerplate.
- Shipping Artemis, a reconnaissance CLI that stays inside the scope you give it.
- Learning GPU-driven rendering and Rust systems design.
- Keeping everything minimal, readable and reproducible.

<!-- 05 — Playground: paste the contents of extras.md here once the workflows have run. -->

<img src="assets/divider.svg" width="100%" alt="" />

<div align="center">

*Build things that teach you something.*
*You don't need permission to build the thing you want to understand.*

<a href="https://github.com/JailaniGans"><img src="https://img.shields.io/badge/GitHub-JailaniGans-0d1030?style=flat-square&logo=github&logoColor=d9a441" alt="GitHub" /></a>
<a href="https://www.instagram.com/jaiiii.bkbg/"><img src="https://img.shields.io/badge/Instagram-jaiiii.bkbg-c8553d?style=flat-square&logo=instagram&logoColor=white" alt="Instagram" /></a>

</div>
