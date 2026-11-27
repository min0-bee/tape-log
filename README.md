# Tape Log

카세트 감성의 음악 기록 앱 (macOS · 개인 프로젝트)

음악을 들으면서 가사 한 줄마다 감상을 남기는 맥용 음악 기록 앱입니다.
기획부터 빌드까지 3일간 혼자 만들었고 지금도 매일 쓰고 있습니다.

![플레이어](images/01_player.jpg)

> 이 저장소에는 소개 자료만 있고 소스 코드는 올리지 않았습니다.

## 주요 기능

- **카세트 플레이어**: 곡 썸네일을 카세트 몸체에 입혀 곡마다 디자인이 달라짐
- **가사 창**: 재생 화면 오른쪽에 가사 창을 열어 곡을 들으면서 가사를 봄
- **가사별 코멘트**: 원하는 가사 한 줄에 바로 감상을 남기고 곡별로 모아 봄
- **플레이리스트**: 플레이리스트를 만들어 곡을 모으고, 카세트 위쪽 라벨에 플레이리스트 이름이 표시됨
- **드래그앤드롭 정리**: 플레이리스트 안에서 곡 순서를 끌어서 바꾸고, 곡을 다른 플레이리스트로 끌어서 옮김

![듣고, 열고, 남기고](images/02_flow_v2.jpg)

![자리에 맞춰 열리는 코멘트창](images/03_comment_window_v2.jpg)

![가사 확인](images/04_lyrics_check_v2.jpg)

> 이미지 속 가사는 저작권 때문에 회색 줄로 가렸습니다.

## 만든 과정

- 좋아하는 곡을 소장하는 느낌을 주는 카세트테이프 콘셉트로 UI 설계
- 화면 시안을 Claude 아티팩트로 만들어 배치안 비교 후 선정
- AI와 협업해 Electron 기반 맥 앱으로 구현
- 매일 직접 쓰면서 발견한 불편을 반영해 개선

담당: 기획, UI/UX 디자인, AI 협업 개발, QA
도구: Claude, Electron

## 데모 영상

[재생부터 가사 열기, 가사별 코멘트까지 (2분 30초)](https://youtu.be/CJT5z-jDHP4)

## 소개 페이지

[Tape Log 테스터 모집 페이지](https://claude.ai/artifact/FzJEM82UNSCu5tPGdMBhNG)

---

## English

**Tape Log** is a cassette-style music journaling app for macOS. While a song plays, you can leave a note on any single line of the lyrics, and your notes collect song by song. Songs are organized into playlists, and you can drag and drop to reorder songs or move them between playlists. I planned, designed and built it on my own in three days, working with AI on the implementation, and I use it every day.

This repository contains only an overview and screenshots. The source code is not public. Lyrics in the screenshots are replaced with gray bars for copyright reasons.

[Demo video (2:30)](https://youtu.be/CJT5z-jDHP4)

[Tester recruitment page](https://claude.ai/artifact/FzJEM82UNSCu5tPGdMBhNG)

---

© 2026 Min0. All rights reserved.
