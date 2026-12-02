<div align="center">

# UWorld Remote · 유월드 리모트

**Control your own computers from anywhere — directly, with no account and no middleman server.**
**내 컴퓨터를 어디서나 — 계정도, 중간 서버도 없이 바로 원격 제어합니다.**

[![Latest release](https://img.shields.io/github/v/release/UWorld-Group/uworldremote?label=Windows%20%7C%20macOS&logo=github&color=0a7bbd)](https://github.com/UWorld-Group/uworldremote/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/UWorld-Group/uworldremote/total?label=downloads&color=2ea043)](https://github.com/UWorld-Group/uworldremote/releases)

| | Windows | macOS |
|:---|:---:|:---:|
| **Host** — the computer you control · 제어당하는 컴퓨터 | [**Download**](https://github.com/UWorld-Group/uworldremote/releases/latest/download/UWorldRemote-Agent-windows-x64-setup.exe) | [**Download**](https://github.com/UWorld-Group/uworldremote/releases/latest/download/UWorldRemote-Agent-macos-arm64.dmg) |
| **Viewer** — the device you control from · 제어하는 기기 | [**Download**](https://github.com/UWorld-Group/uworldremote/releases/latest/download/UWorldRemote-windows-x64-setup.exe) | [**Download**](https://github.com/UWorld-Group/uworldremote/releases/latest/download/UWorldRemote-macos-universal.dmg) |

</div>

---

## Why UWorld Remote · 왜 유월드 리모트인가

Most remote-desktop tools route every session through the vendor's servers and ask you to sign in to an account. UWorld Remote works the other way round: **the computer you want to control is the server**. You register each of your own devices once with a 6-digit code (or a QR code), and from then on that device connects straight to your computer — inside your home network or from outside over the internet — with end-to-end encryption and no password to type.

대부분의 원격 제어 프로그램은 모든 접속을 회사 서버를 거쳐 잇고 계정 로그인을 요구합니다. 유월드 리모트는 반대입니다. **제어할 컴퓨터가 곧 서버**가 됩니다. 내 기기를 6자리 번호(또는 QR 코드)로 한 번만 등록하면, 그 뒤로는 집 안에서든 밖에서든 그 기기가 내 컴퓨터에 바로 붙습니다. 처음부터 끝까지 암호화되고, 비밀번호를 칠 일이 없습니다.

## Features · 주요 기능

### 🔐 Register once, connect directly · 한 번 등록하면 바로 접속
- Pair a device with the 6-digit code or QR code shown on the host. The code is checked with SPAKE2, so it cannot be guessed offline.
  호스트 화면의 6자리 번호나 QR 코드로 기기를 등록합니다. 번호는 SPAKE2 로 확인되어 오프라인으로 맞혀 볼 수 없습니다.
- Only registered devices can connect. Remove a lost phone from the host's settings and it is locked out immediately.
  등록한 기기만 접속할 수 있습니다. 잃어버린 폰은 호스트 설정 창에서 지우면 바로 막힙니다.

### 🌐 No account, no relay server · 계정도, 중계 서버도 없음
- Every connection goes straight between your device and your computer over TLS 1.3, pinned to the host's certificate.
  모든 연결은 기기와 컴퓨터 사이를 TLS 1.3 으로 곧장 잇고, 호스트 인증서 지문을 고정합니다.
- From outside your home, the host opens its port on your router automatically (UPnP). A router DDNS name keeps working when your home IP changes.
  집 밖에서는 호스트가 공유기 포트를 스스로 엽니다(UPnP). 공유기 DDNS 이름을 넣어 두면 집 IP 가 바뀌어도 찾아옵니다.

### 🖥️ Smooth screen, real input · 부드러운 화면, 그대로 먹는 입력
- H.264 video over WebRTC, peer to peer. Mouse, keyboard, scrolling and Korean input (한글) work as if you were at the desk.
  화면은 WebRTC(H.264)로 P2P 전송됩니다. 마우스·키보드·스크롤·한글 입력이 책상 앞에 앉은 것처럼 됩니다.
- Multi-monitor hosts, full-screen view, and a virtual display for Macs with no monitor attached.
  모니터가 여러 대인 호스트, 전체 화면 보기, 모니터 없는 맥을 위한 가상 화면을 지원합니다.

### 📋 Clipboard & files · 클립보드·파일
- Copy and paste text both ways, send images to the host, and move files in either direction — or just drag them onto the remote screen.
  글자 복사·붙여넣기를 양방향으로, 그림은 호스트로 보내고, 파일은 어느 쪽으로든 옮깁니다. 원격 화면에 끌어다 놓아도 됩니다.

### 📡 Finds your computers · 내 컴퓨터를 저절로 찾기
- On the same network the viewer lists your hosts automatically — tap one, type the code, done.
  같은 망에서는 뷰어가 호스트를 저절로 찾아 보여 줍니다. 누르고 번호만 넣으면 끝입니다.

---

## Install · 설치 안내

You need two things: the **Host** on each computer you want to control, and the **Viewer** on the device you control from.
제어할 컴퓨터에는 **호스트**를, 제어하는 기기에는 **뷰어**를 설치합니다.

### Host on Windows · 윈도우 호스트

**Requirements · 사양**: Windows 10 / 11 (64-bit).

1. Download **`UWorldRemote-Agent-<version>-windows-x64-setup.exe`** from the [latest release](https://github.com/UWorld-Group/uworldremote/releases/latest) and run it. No administrator rights are needed. The installer and programs are code-signed by **유월드 (UWorld)**.
   [최신 릴리스](https://github.com/UWorld-Group/uworldremote/releases/latest)에서 호스트 설치 파일을 받아 실행합니다. 관리자 권한은 필요 없으며, 설치 파일과 프로그램은 "유월드" 이름으로 서명되어 있습니다.
2. When Windows asks, allow network access (needed for direct connections).
   방화벽 허용 창이 뜨면 허용합니다(직접 연결에 필요합니다).
3. In the settings window, press **New device (새 기기 등록)** to show a 6-digit code and QR code.
   설정 창에서 **「새 기기 등록」**을 누르면 6자리 번호와 QR 코드가 뜹니다.

### Host on macOS · 맥 호스트

**Requirements · 사양**: macOS 11 or later, Apple silicon (M1 or later) · Apple 실리콘(M1 이상) 맥.

1. Download **`UWorldRemote-Agent-<version>-macos-arm64.dmg`**, open it and drag the app to **Applications**, then open it once. The app is signed with UWorld's Developer ID and **notarized by Apple**.
   호스트 DMG 를 받아 열고, 앱을 응용 프로그램 폴더로 끌어다 놓은 뒤 한 번 실행합니다. 유월드 Developer ID 서명과 Apple 공증을 받은 앱입니다.
2. Allow **Screen Recording** and **Accessibility** when asked — the screen and mouse/keyboard need them.
   **화면 기록**과 **손쉬운 사용** 권한을 허용합니다. 화면과 마우스·키보드에 필요합니다.

### Viewer · 뷰어

- **Windows**: run **`UWorldRemote-<version>-windows-x64-setup.exe`**. · 뷰어 설치 파일을 실행합니다.
- **macOS**: open **`UWorldRemote-<version>-macos-universal.dmg`** and drag **UWorld Remote** to Applications. · DMG 를 열어 응용 프로그램 폴더로 끌어다 놓습니다.
- Then **Add host → enter the host's address and the 6-digit code** (on the same network the host is listed automatically).
  **호스트 추가 → 호스트 주소와 6자리 번호**를 넣습니다(같은 망이면 호스트가 저절로 보입니다).

Checksums (SHA-256) for every file are listed in each release's notes.
각 파일의 SHA-256 값은 릴리스 노트에 있습니다.

---

## About this repository · 이 저장소에 대해

This repository is used **only to distribute installers**. The source code is not published here.
The "Source code" archives that GitHub attaches to every release contain only this README and the license.

이 저장소는 **설치 파일 배포 전용**입니다. 앱 소스코드는 공개하지 않으며, 릴리스마다 GitHub 가 자동으로 붙이는 "Source code" 압축 파일에는 이 안내문과 사용권 안내만 들어 있습니다.

## Support · 문의

- Website · 웹사이트: https://service.uworld.co.kr

<div align="center">

© UWorld. All rights reserved.

</div>
