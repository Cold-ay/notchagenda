# NotchAgenda

**A tiny notebook that drops down from the top of your Mac.**

Move your cursor to the top centre of the display to jot down a task, check a goal, or write a line in your journal. The panel works on Macs with a notch and on displays without one.

[**Download on the App Store**](https://apps.apple.com/app/notchagenda/id6828259061) · [Build from source](#build-from-source) · [繁體中文](#繁體中文)

![Short Mac demo showing the NotchAgenda panel and entering a task in the daily notebook](docs/notchagenda-mac-demo.gif)

## What you can do

- **Capture a thought on Mac.** Open the floating panel from the top edge, pin it while you work, or open a regular window from the menu bar.
- **Plan your day, week, or month.** Schedule a task for a future date, repeat it on a daily, weekly, or monthly basis, or keep it in Someday.
- **Write alongside your plans.** Keep daily, weekly, and monthly journal entries and choose a notebook theme and paper style.
- **See what’s next on iPhone and iPad.** Add a NotchAgenda widget to keep current tasks on the Home Screen.

The interface is available in English, Traditional Chinese, and Simplified Chinese.

## Get the app

The [App Store edition](https://apps.apple.com/app/notchagenda/id6828259061) is available for Mac, iPhone, and iPad. The listing has the current requirements and release notes. This repository contains an earlier SwiftUI build of the app. Use the App Store edition for newer features such as Weekly Review and optional iCloud sync.

## Build from source

On macOS 14 or later, install the full Xcode with Swift 6. Quit any running NotchAgenda or FlowTasks instance before building and launching a local copy.

```sh
git clone https://github.com/Cold-ay/notchagenda.git
cd notchagenda
./scripts/run-mac.sh --qa
```

This opens the Mac build using separate test data in `.build/qa/`. Hover at the top centre of the screen to open the notebook. Run `./scripts/run-mac.sh --build-only` to build `.build/NotchAgenda.app` without launching it. Run `swift test` with the full Xcode selected to run the Mac tests.

For iPhone or iPad, install XcodeGen and an iOS simulator runtime, then run `./scripts/build-ios.sh --simulator`. The [development guide (Traditional Chinese)](docs/DEVELOPMENT.md) covers project structure, test commands, and signing. The [user guide (Traditional Chinese)](docs/USER_GUIDE.md) covers backups and the older FlowTasks data directory.

## Feedback

Have a workflow you’d like to see, or found something that gets in your way? [Open a GitHub issue](https://github.com/Cold-ay/notchagenda/issues/new). For bug reports, include the app version, OS version, and steps using example data.

If the Mac panel fits the way you work, **star this repository** to find it again and follow the project.

[Website](https://cold-ay.github.io/notchagenda/) · [Privacy policy](https://cold-ay.github.io/notchagenda/privacy.html)

## 繁體中文

**把待辦、目標和日記放在 Mac 螢幕頂部。** 滑鼠移到頂部中央，就可以打開浮動筆記簿。有瀏海和無瀏海的顯示器都適用，也可以從選單列開一般視窗。在 iPhone 或 iPad，可以用主畫面小工具查看待辦。

- [在 App Store 下載](https://apps.apple.com/hk/app/notchagenda/id6828259061)。商店頁列出最新功能與系統需求。
- [從原始碼建置](#build-from-source)。這個 repo 提供較早期的 SwiftUI 版本，可用獨立的 QA 資料試玩。
- [使用指南](docs/USER_GUIDE.md) · [開發指南](docs/DEVELOPMENT.md) · [私隱政策](https://cold-ay.github.io/notchagenda/privacy.html) · [回報問題](https://github.com/Cold-ay/notchagenda/issues/new)
