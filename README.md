<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./docs/img/banner-dark.png">
    <img src="./docs/img/banner-light.png" alt="My Scene Manager: scene transitions, in one line." width="100%">
  </picture>
</p>

<p align=center>
  <a href=""><img src="https://img.shields.io/badge/Unity-6.7-57b9d3.svg?color=29A19C&logo=unity" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/mygamedevtools/scene-loader?color=29A19C" /></a>
  <a href="https://github.com/mygamedevtools/scene-loader/releases/latest"><img src="https://img.shields.io/github/v/release/mygamedevtools/scene-loader?color=29A19C&sort=semver" /></a>
  <a href="https://openupm.com/packages/com.mygamedevtools.scene-loader/"><img src="https://img.shields.io/npm/v/com.mygamedevtools.scene-loader?color=29A19C&label=openupm&registry_uri=https://package.openupm.com" /></a>
  <a href="https://openupm.com/packages/com.mygamedevtools.scene-loader/"><img src="https://img.shields.io/badge/dynamic/json?color=29A19C&label=downloads&query=%24.downloads&suffix=%2Fmonth&url=https%3A%2F%2Fpackage.openupm.com%2Fdownloads%2Fpoint%2Flast-month%2Fcom.mygamedevtools.scene-loader" /></a>
</p>

<p align=center>
  <a href="https://codecov.io/github/mygamedevtools/scene-loader"><img src="https://codecov.io/github/mygamedevtools/scene-loader/branch/main/graph/badge.svg?token=J4ISVSF390" /></a>
  <a href="https://github.com/mygamedevtools/scene-loader/actions/workflows/test.yml"><img src="https://github.com/mygamedevtools/scene-loader/actions/workflows/test.yml/badge.svg" /></a>
  <a href="https://github.com/mygamedevtools/scene-loader/actions/workflows/release.yml"><img src="https://github.com/mygamedevtools/scene-loader/actions/workflows/release.yml/badge.svg" /></a>
  <a href="https://github.com/semantic-release/semantic-release"><img src="https://img.shields.io/badge/semantic--release-angular-e10079?logo=semantic-release" /></a>
</p>

## ⚡ Overview

**My Scene Manager** is a Unity package to **simplify** scene operations: **load**, **unload** and **transition**. In a quick example:

```cs
MySceneManager.TransitionAsync("my-target-scene", "my-loading-scene");
```

Instead of:

```cs
yield return SceneManager.LoadSceneAsync("my-loading-scene", LoadSceneMode.Additive);
yield return SceneManager.LoadSceneAsync("my-target-scene", LoadSceneMode.Additive);
SceneManager.SetActiveScene(SceneManager.GetSceneByName("my-target-scene"));
SceneManager.UnloadSceneAsync("my-loading-scene");
SceneManager.UnloadSceneAsync("my-previous-scene");
```

That same line works whether the scenes come from your Build Settings or from Addressables — the
strings resolve themselves, so there is no separate addressable API to learn.

Every operation hands back a handle you can watch, drive and cancel:

```cs
SceneOperation op = MySceneManager.TransitionAsync("my-target-scene", "my-loading-scene");

op.Progressed   += progress => bar.value = progress;
op.StateChanged += o => { if (o.State == SceneOperationState.ScreenOut) BeginIntro(); };

SceneResult result = await op;   // or op.Cancel(), or yield return op.ToCoroutine()
```

Here it is running in Unity's 3D Game Kit — the coroutine loader above replaced by that one call ([case study](https://scene-loader.mygamedevtools.com/docs/case-studies/unity-3d-game-kit)):

https://github.com/user-attachments/assets/88c918fd-75c7-43a3-b340-61b8dae23987

## 🚀 Features

- **Seamless Scene Transitions**: Transition between scenes with ease, with optional loading screens for a smooth user experience.
- **Addressable and Non-Addressable Scene Support**: One API for both — a plain string finds your scene wherever it lives.
- **A Handle For Every Operation**: Progress, phase, per-scene events and cancellation, all after the call rather than before it.
- **Await It Any Way You Like**: `await` directly, bridge to `Task`, or `yield return` it from a coroutine.
- **Loading Screens Beyond Scenes**: Scenes, prefabs or UI Toolkit documents, with built-in components for each.
- **Modular Design** — Use only the components you need, fully customizable.

## 📦 Installation

You can install the package via the **[Unity Asset Store](https://assetstore.unity.com/packages/slug/313159)**, **Tarball**, **[OpenUPM](https://openupm.com/packages/com.mygamedevtools.scene-loader)** and **Git**.
Check the full installation guide in the [documentation](https://scene-loader.mygamedevtools.com/docs/getting-started/installation).

#### Unity Asset Store

1. Obtain the package for free at the [Asset Store Page](https://assetstore.unity.com/packages/slug/313159).
2. With your Unity project open, click `Open in Unity`.
3. The `Package Manager` will open with the package selected.
4. Click `Download` or `Update`, depending on the local cache.
5. Click `Import`.
6. Make sure everything is selected and click `Import` again.

> [!NOTE]
> When updating from the Asset Store, make sure to remove the previous version completely before adding the updated version.

#### Tarball (UPM Signed)

1. Choose the [release](https://github.com/mygamedevtools/scene-loader/releases) you want to install and download the `com.mygamedevtools.scene-loader-<release>.tgz` asset.
2. Open `Window/Package Manager`.
3. Click <kbd>+</kbd>.
4. Select `Install package from tarball...`.
5. Select the `com.mygamedevtools.scene-loader-<release>.tgz` file you downloaded.

#### OpenUPM (UPM Signed)

> [!NOTE]
> OpenUPM republishes the signed tarball from each GitHub release unchanged. Versions published before signing was introduced remain unsigned.

* Open `Edit/Project Settings/Package Manager`.
* Add a new **Scoped Registry** (or edit the existing _OpenUPM_ entry):
    ```
    Name: Open UPM
    URL: https://package.openupm.com
    Scope(s): com.mygamedevtools
    ```
* Click `Apply`.
* Open `Window/Package Manager`.
* In the left column, select `Open UPM` inside `My Registries`.
* Select `My Scene Manager` under `My GameDev Tools`.
* Click `Install`.

#### Git (UPM Unsigned)

1. Open `Window/Package Manager`.
2. Click <kbd>+</kbd>.
3. Select `Install package from git URL...`.
4. Paste `https://github.com/mygamedevtools/scene-loader.git#upm` into url.
5. Click `Add`.

> [!IMPORTANT]
> Unity 6.7 only accepts packages from Unity, the Asset Store and your own organizations by default, so the Package Manager window blocks the OpenUPM and tarball installs above, even though both are signed. To allow them, open the `Package Manager` page of the project settings, enable `Advanced` under `Security`, set `Allow packages that have` to `Valid Signatures`, and click `Apply`.

## 🤖 AI Agent Skills

The package ships AI Skills: instructions that teach AI agents how to use it correctly, in the `SKILL.md` format most agents read. They live in `Packages/com.mygamedevtools.scene-loader/AIAssistantSkills/`.

* **Coding agents** (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI and others) read skills from folders at your project root. Click `Tools > My Scene Manager > Install AI Skills for Coding Agents` to copy them to `.agents/skills/` and `.claude/skills/`. Click it again after updating the package to refresh the copies.
* **Any other agent**: add this line to your project's `AGENTS.md` (or your agent's instructions file):
    ```
    For scene loading, transitions and loading screens, read the skills in Packages/com.mygamedevtools.scene-loader/AIAssistantSkills/ before writing code.
    ```
* **Unity AI Assistant** (a paid Unity feature) finds them on its own. New skills start as **Deny**: allow them in `Preferences > AI > Skills` (`Unity > Settings > AI > Skills` on macOS).

## 📚 Documentation

The detailed documentation including usage guides, examples, update guides, and tutorials are available in the [official documentation](https://scene-loader.mygamedevtools.com/).

Upgrading from 4.x? Start with the [upgrade guide](https://scene-loader.mygamedevtools.com/docs/upgrades/from-4-to-5) — the headline call is unchanged, and most of the rest is find-and-replace.

## 🤝 Contributing

We welcome contributions! Please check our [contribution guidelines](https://github.com/mygamedevtools/.github/blob/main/CONTRIBUTING.md).

The documentation site lives on the [`docs`](https://github.com/mygamedevtools/scene-loader/tree/docs) branch, so open documentation pull requests against it rather than `main`.

## 📄 License

This project is licensed under the [MIT License](./LICENSE).
