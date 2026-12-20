# AirWatch

AirWatch is my Android project for civilian air-raid alert awareness in Ukraine. The goal is to show whether an official alert is active in a selected area, how recent the information is, and where to find official guidance.

**This repository is a public project showcase, not the Android app source or a live alert feed.** The demo uses fictional data. For real alerts, use official warnings and follow local authorities.

![AirWatch demo: active alert, stale status, and all clear](docs/demo.svg)

## What this demo shows

- **Active alert:** highlight the selected area’s civilian alert and show an official-guidance link.
- **Status unknown:** explain that an offline or outdated reading cannot establish whether the area is safe.
- **All clear:** show this only when a fresh alert status explicitly confirms it, not when a request fails.

See the [demo walkthrough](docs/demo.md) for the scenarios and their expected behavior. The repository contains no live feeds, private credentials, APKs, or signing material.

## Українською

AirWatch — мій Android-проєкт для цивільного інформування про повітряні тривоги в Україні. Цей репозиторій містить демонстрацію на вигаданих даних, а не реальну систему оповіщення. Під час тривоги керуйтеся офіційними повідомленнями.
