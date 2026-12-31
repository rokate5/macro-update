# 🍞 통합 매크로 · Macro Update

![Latest release](https://img.shields.io/github/v/release/rokate5/macro-update?label=latest)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2B-blue)
![Built with](https://img.shields.io/badge/built%20with-Python%20%2B%20Qt-3776AB)

**물품 배분 업무를 돕는 윈도우 앱 '통합 매크로'의 자동 업데이트 저장소입니다.**
*The auto-update channel for a Windows desktop app that automates donated-goods distribution.*

[한국어](#한국어) · [English](#english) · [업데이트 내역 / Changelog](#업데이트-내역--changelog)

---

## 한국어

### 어떤 프로그램인가요?

통합 매크로는 매일 반복되는 물품 배분 입력을 대신해 주는 윈도우 앱입니다. 수십 명의 명단과 그날의 물품 목록을 사람이 하나씩 입력하면 시간이 오래 걸리고, 같은 사람에게 두 번 주거나 수량을 잘못 넣는 실수도 생기기 쉽습니다. 이 앱은 명단과 목록을 읽어 배분 계획을 먼저 보여 주고, 사용자가 확인하면 입력을 진행한 뒤 결과를 기록으로 남깁니다.

지점이 여러 곳인 지역 푸드뱅크에서 배분 업무를 하면서, 매일 되풀이되는 입력을 줄이려고 직접 만들었습니다. 처음에는 따로 쓰던 다섯 개의 파이썬 스크립트였습니다. 이것을 하나로 합치고, 까만 명령창 대신 버튼과 표가 있는 화면을 붙이고, 설치와 업데이트까지 되는 지금의 앱으로 발전시켰습니다.

### 주요 기능

| 기능 | 설명 |
|---|---|
| 배분 자동 입력 | 명단과 물품 목록으로 배분량을 계산하고, 확인을 받은 뒤 입력합니다. |
| 지난 날짜 배분 | 빠뜨린 배분을 해당 날짜로 정리해 입력합니다. |
| 입고 입력 | 영수증의 수량과 금액을 숫자패드로 치면 앱이 더하고 입고 등록까지 마칩니다. 이미 저장한 것은 빼고 넣습니다. |
| 하루 단가 | 여러 번 나눠 넣은 입고를 모두 더해, 지점마다 그날의 개당 단가를 보여 줍니다. |
| 목록표 인쇄 | 그날의 배분 목록을 A4 한 장에 맞춰 인쇄하거나 PDF로 저장합니다. |
| 지점별 현황 | 여러 지점이 오늘 어디까지 배분했는지 한 화면에서 봅니다. 다른 지점의 새 기록은 저절로 나타납니다. |
| 회사 이름 알아보기 | 목록에 이름이 줄여 적혀 있거나 표기가 달라도 같은 회사로 알아보고, 애매하면 직접 고르게 합니다. |
| 실수 찾기 | 목록과 다르게 나간 물품을 빨간색으로 알려 줍니다. |
| 두 번 배분 막기 | 이미 저장한 물품은 다시 실행해도 건너뜁니다. |
| 자동 기록 | 배분 결과를 월별, 지점별로 정리해 보관합니다. |
| 도움말과 연습 | 지금 하는 일에 맞는 도움말을 화면 옆에 펼쳐 보여 주고, 저장 없이 입력을 연습할 수 있습니다. |
| 자동 업데이트 | 앱을 켜면 이 저장소에서 새 버전을 확인하고 스스로 바꿉니다. |

### 이 저장소의 파일

이 저장소에는 소스 코드가 없습니다. 이미 설치된 앱이 새 버전을 받아 가는 곳으로만 씁니다.

| 파일 | 위치 | 의미 |
|---|---|---|
| `README.md` | 첫 화면 | 지금 보고 계신 설명서입니다. 앱의 동작과는 관련이 없습니다. |
| `update.bin` | [Releases](https://github.com/rokate5/macro-update/releases/latest) | 새 버전이 담긴 암호화된 업데이트 파일입니다. 설치된 앱만 읽을 수 있습니다. |
| `Source code (zip / tar.gz)` | Releases | GitHub가 릴리스마다 자동으로 붙이는 파일입니다. 이 README만 들어 있습니다. |

> [!NOTE]
> `update.bin`은 직접 내려받아 실행하는 파일이 아닙니다. 두 번 눌러도 열리지 않는 것이 정상입니다. 처음 설치할 때 쓰는 파일은 이곳에 올리지 않으며, 담당자에게 따로 받으셔야 합니다.

### 업데이트는 어떻게 이루어지나요?

```mermaid
flowchart LR
    A[앱 켜기] --> B{새 버전이<br/>있나요?}
    B -- 없음 --> C[그대로 사용]
    B -- 있음 --> D[update.bin 받기]
    D --> E{온전한<br/>파일인가요?}
    E -- 아니요 --> C
    E -- 예 --> F[설치하고 다시 켜기]
    F --> G[업데이트 내역 보여 주기]
```

1. 앱을 켜면 최신 릴리스의 `update.bin` 앞부분만 읽어 버전을 확인합니다.
2. 새 버전이면 파일을 받아, 전송 중에 깨지거나 바뀐 곳이 없는지 검사합니다.
3. 검사를 통과한 파일만 설치하고 앱을 다시 켭니다. 통과하지 못하면 지금 버전을 그대로 씁니다.
4. 업데이트한 뒤 처음 켤 때 무엇이 달라졌는지 한 번 보여 줍니다.

앱을 쓰는 중에 새 버전이 나오면 마음대로 바꾸지 않고 먼저 물어보며, 배분 중에는 묻지 않습니다.

### 개인정보

이 저장소에는 이용자 정보가 없습니다. 앱이 이 저장소에 하는 일은 새 버전을 확인하고 내려받는 것뿐이며, 이곳으로 자료를 보내지 않습니다.

### 만든 사람

| | |
|---|---|
| 기획, 제작, 관리 | [@rokate5](https://github.com/rokate5) |
| 쓰는 곳 | 지역 푸드뱅크의 물품 배분 업무 |
| 시작 | 2026년 10월 첫 스크립트, 11월 통합 |
| 만든 도구 | Python, Qt(PySide6), Claude |

개인이 업무를 돕기 위해 만든 프로그램이며, 특정 기관의 공식 배포물이 아닙니다.

---

## English

### What is this?

Macro Update is the release channel for **통합 매크로** ("Integrated Macro"), a Windows desktop app that takes over the repetitive data entry involved in distributing donated goods. Entering dozens of recipients and a daily item list by hand is slow, and it invites mistakes such as serving the same person twice or typing the wrong quantity. The app reads the recipient list and the item list, shows a distribution plan for review, enters it once the user approves, and keeps a record of the result.

It was written by someone who handles distribution for a local food bank with several branches, to cut down on the typing that had to be repeated every day. It began as five separate Python scripts. They were merged into one program, given a proper graphical interface in place of a console window, and finally packaged as an installable app that keeps itself up to date.

### Features

| Feature | Description |
|---|---|
| Automated entry | Calculates quantities from the lists and enters them after the user confirms the plan. |
| Backdated entry | Records missed distributions under the correct past date. |
| Intake entry | Adds up receipts typed on the number pad and registers the incoming goods, skipping anything already saved. |
| Daily unit price | Adds up everything received that day, however many times it was entered, and shows the unit price for each branch. |
| Printable list | Fits the day's item list onto a single A4 page for printing or saving as a PDF. |
| Branch overview | Shows on one screen how far each branch has progressed today, and new records from other branches appear on their own. |
| Company name matching | Recognises abbreviated or differently written company names, and asks the user when it is unsure. |
| Mistake detection | Highlights items that were handed out differently from the plan. |
| Duplicate protection | Skips items that have already been saved, even if the task is run again. |
| Automatic records | Files results by month and by branch. |
| Built-in help | Opens help for the current step beside the screen, and offers a practice mode that saves nothing. |
| Self-updating | Checks this repository on launch and installs new versions by itself. |

### Files in this repository

There is no source code here. This repository exists only so that installed copies of the app can fetch new versions.

| File | Location | Purpose |
|---|---|---|
| `README.md` | Front page | This document. The app does not use it. |
| `update.bin` | [Releases](https://github.com/rokate5/macro-update/releases/latest) | The encrypted update package. Only an installed copy of the app can read it. |
| `Source code (zip / tar.gz)` | Releases | Added automatically by GitHub to every release. It contains only this README. |

> [!NOTE]
> `update.bin` is not meant to be downloaded and opened by hand, so it will not open if you double-click it. The first-time installer is not published here and is provided separately.

### How updating works

1. On launch, the app reads only the beginning of the latest `update.bin` to learn its version.
2. If the version is newer, it downloads the file and verifies that nothing was damaged or altered on the way.
3. Only a verified file is installed, after which the app restarts. Otherwise the current version keeps running.
4. The first launch after an update shows what has changed.

If a new version appears while the app is in use, it asks first, and it never interrupts a distribution in progress.

### Privacy

This repository contains no recipient information. The app only checks for and downloads new versions here, and never uploads anything to it.

### Credits

| | |
|---|---|
| Design, development, maintenance | [@rokate5](https://github.com/rokate5) |
| Used for | Goods distribution at a local food bank |
| Started | First script in October 2026, merged in November |
| Made with | Python, Qt (PySide6), Claude |

This is a personal project made to support day-to-day work. It is not an official release of any organisation.

---

## 업데이트 내역 / Changelog

| 버전 | 날짜 | 달라진 점 | What changed |
|---|---|---|---|
| **v5.0** | 2026-12-31 | 지점별 하루 단가, 화면마다 나오는 도움말과 입력 연습, 새 첫 화면 | Daily unit price per branch, contextual help and practice mode, new home screen |
| **v4.1** | 2026-12-31 | 입고 입력의 분류가 잘못 저장될 수 있던 문제 고침, 숫자패드 한 손으로 하는 입고 입력 | Fixed intake that could be saved under the wrong category, one-handed keypad entry |
| **v4.0** | 2026-12-31 | 입고 입력, 목록표 인쇄, 명단 한 번만 넣기, 설정 화면, 새로 정리한 화면 | Intake entry, printable list, recipient list entered once, settings page, redesigned screens |
| **v3.0** | 2026-12-31 | 회사 이름 알아보기, 예전 기록 한곳에 모으기 | Company name matching, one-time gathering of old records |
| **v2.9** | 2026-12-29 | 다른 지점의 기록이 저절로 보임 | Records from other branches appear automatically |
| **v2.8** | 2026-12-29 | 인터넷 자동 업데이트, 업데이트 내역 창 | Updates over the internet, in-app changelog |
| **v2.7** | 2026-12-29 | 어두운 화면, 사내 공유 폴더로 자동 업데이트 | Dark mode, updates through a shared folder |
| **v2.6** | 2026-12-29 | 설치 프로그램, 바탕화면 아이콘 | Installer and desktop icon |
| **v2.5** | 2026-12-29 | 파이썬 없이 실행 | Runs without a Python installation |
| **v2.4** | 2026-12-29 | 한 번 넣은 오늘 목록을 배분에도 사용 | Today's item list is entered once and reused |
| **v2.3** | 2026-12-29 | 지점별 현황과 실수 찾기 | Branch overview and mistake detection |

<details>
<summary><b>이전 버전 보기 / Earlier versions</b></summary>

| 버전 | 날짜 | 달라진 점 | What changed |
|---|---|---|---|
| v2.2 | 2026-12-28 | 지난 날짜 배분을 앱 안의 표에서 입력 | Backdated entry in an in-app table |
| v2.1 | 2026-12-24 | 로그인 도우미 | Sign-in helper |
| v2.0 | 2026-12-24 | 명령창 대신 윈도우 앱 화면 | Graphical Windows app replaces the console |
| v1.4 | 2026-11-18 | 기록을 월별로 정리 | Records organised by month |
| v1.3 | 2026-11-18 | 기록을 지점마다 한 파일로 | One record file per branch |
| v1.2 | 2026-11-18 | 멈춘 곳에서 이어서 다시 시도 | Retry from where it stopped |
| v1.1 | 2026-11-18 | 화면이 준비되지 않았을 때 다시 시도 | Retry when the page is not ready |
| v1.0 | 2026-11-18 | 다섯 개의 스크립트를 하나로 통합 | Five scripts merged into one program |

</details>

---

<sub>내부 업무용으로 만든 프로그램이라 외부 사용은 지원하지 않습니다. / Built for internal use; no external support is provided.</sub>
