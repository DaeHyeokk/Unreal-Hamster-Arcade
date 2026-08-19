# 🐹 Unreal Hamster Arcade

**Unreal Engine 5.4 Blueprint**로 개발한 크레이지 아케이드 스타일의 격자 기반 캐주얼 아케이드 게임 프로젝트입니다.  
격자 기반 맵, BFS 경로 탐색, Behavior Tree 등을 활용하여 **플레이어, AI vs AI 2vs2 대전**을 구현했습니다.

🎮 **시연 영상**  
[![Unreal Hamster Arcade | Gameplay Video](https://img.youtube.com/vi/txi-80JgTOc/0.jpg)](https://youtu.be/txi-80JgTOc?si=_UPXBREfb41s470N&t=60)

[이미지를 클릭하시면 유튜브로 이동합니다]

📦 **실행 파일 다운로드**  
- Google Drive: [Hamster Arcade 실행 파일.zip](https://drive.google.com/file/d/1xEtaq_M8R-8C1LrLwHGftbG7m4bfNv6X/view?usp=sharing)  
  - 압축 해제 후 `Hamster Arcade.exe` 실행
---

## 📌 프로젝트 개요

- **프로젝트명**: Unreal Hamster Arcade (C++ Console Crazy Arcade Remake)
- **개발 기간**: 2025.04.30 ~ 2025.05.27 (4주)
- **개발 방식**: 1인 개발

- **담당 범위**
  - 격자 기반 게임 프레임워크 구조 설계 및 구현  
    - `Grid Map Manager`, `Danger Map Manager`
  - 캐릭터 / 아이템 / 물폭탄 상호작용 설계 및 구현
  - 로컬 저장소 기반 데이터 Save/Load 기능 구현  
    - 로그인 / 회원가입  
    - 상점(캐릭터 구매) / 인벤토리(캐릭터 장착)
  - 물폭탄 / 물줄기 이펙트 **Object Pooling** 구현
  - **Behavior Tree 기반 AI + BFS 경로 탐색** 이동 로직 구현  
    - 폭탄 회피, 타겟 탐색

- **기술 스택**
  - Unreal Engine 5.4 Blueprint
  - Behavior Tree
  - BFS
  - Object Pooling

---

## 🎯 개발 목표

- **Blueprint Only 제약** 하에서 확장성과 유지보수성을 고려한 구조로 구현
- 콘솔 C++로 제작한 Crazy Arcade를 Unreal 버전으로 **리메이크 및 확장**
- FSM 기반 AI 경험을 바탕으로, Unreal의 **Behavior Tree 기반 AI로 재설계**
- 실시간으로 변하는 맵 상태에 대응할 수 있는 **위험도 기반 의사결정 AI** 구현

---

## 🔧 주요 기능

### 🧱 1. 격자 기반 게임 프레임워크 구조
- 맵의 모든 상호작용을 **Grid 좌표** 기준으로 통일
- `Grid Map Manager`로 Actor/오브젝트의 격자 점유 상태를 관리
- `Danger Map Manager`로 폭탄 폭발 예정 영역/시간을 계산하여 위험도 맵을 구성

### 🎮 2. 캐릭터 이동 & 상호작용 시스템
- 플레이어/AI 캐릭터의 이동, 폭탄 설치, 아이템 획득을 격자 시스템 기반으로 구현
- 폭탄/블록/아이템 등과의 상호작용을 격자 좌표 단위로 일관되게 처리

### 💣 3. 폭탄 설치 & 폭발 / 위험도(Danger Map) 시스템
- 폭탄 설치 시 폭발 범위 및 남은 시간을 기반으로 **Danger Map 갱신**
- 위험 좌표 여부에 따라 AI가 즉시 회피 판단을 내릴 수 있도록 설계
- **연쇄 폭발까지 고려한 위험도 계산**으로 회피 정확도 향상

### 🔥 4. Object Pooling (물폭탄/물줄기 이펙트)
- 폭탄/이펙트의 반복 생성/파괴 비용을 줄이기 위해 풀링 적용
- Blueprint 환경에서 Queue 컨테이너 부재 문제를 고려하여 **TArray에서 마지막 원소를 꺼내는 방식**으로 구현

### 🤖 5. Behavior Tree + BFS 기반으로 행동하는 AI 시스템
- 폭탄 위험 지역이면 안전지점 탐색 → 안전지점으로 이동하는 경로의 **첫 번째 좌표까지만 이동** 후 재판단  
  (실시간으로 위험/안전 상태가 변하는 게임 특성 반영)
- AI 성격 시스템  
  - ex) 아군 구출 우선 / 공격 우선 등 우선순위 차이로 성향 분화

---

## 📈 개발 결과
- Unreal Engine 사용 능력 향상
- 콘솔 프로젝트에서 설계했던 구조를 Unreal 기반 프로젝트로 이식하며 **구조의 재사용/확장 경험**을 확보
- 폭탄의 연쇄 폭발 예측 기능을 구현하고 BFS 로직을 추상화 해서 구현하는 경험을 통해 알고리즘의 이해도 향상
