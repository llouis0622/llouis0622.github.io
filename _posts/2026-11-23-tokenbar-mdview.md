---
title: "TokenBar와 MDView: 필요해서 만든 도구 둘"
description: "AI 구독 한도를 보여주는 메뉴바 앱과 읽기 전용 Markdown 뷰어."
category: 만들기
tags: [macOS, Swift, 도구]
---

Claude Code와 Codex 세션을 여러 개 띄워 놓고 일하다 보니 불편한 지점이 두 군데 생겼다. 둘 다 작은 macOS 앱으로 풀었다.

<!--more-->

## TokenBar

한도가 언제 차는지 메뉴바에서 바로 본다.

- Claude와 ChatGPT의 5시간 · 주간 한도, 리셋 시각, 시스템 상태 표시
- 로그인 토큰은 읽기만 하고, 정해진 주소로만 보낸다.
- 화면이 꺼지면 측정을 멈춘다.

[코드](https://github.com/llouis0622/tokenbar)

## MDView

에이전트가 쓴 문서를 읽는 시간이 늘어서 만들었다.

- 원문을 절대 고치지 않는 읽기 전용 뷰어
- 계정, 서버, 네트워크 없이 동작
- 목차와 검색 지원

[코드](https://github.com/llouis0622/MDView)

## 덤

쉬는 시간용 게임 10종 모음 [killing-time](https://llouis0622.github.io/killing-time/)도 만들었다.
