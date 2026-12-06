# 카드 세팅

다섯 장 중 세 장, 순서가 승부를 가르는 PvE 카드 배틀 게임.

- `index.html` — 2D 버전 (파일 하나로 동작)
- `3d/index.html` — 3D 버전 (three.js + KayKit 캐릭터)

## 플레이 방법
매 턴 무작위 카드 5장 중 3장(도적은 4장)을 번호 칸에 끌어다 놓고 **전투!**를 누르면 순서대로 발동합니다. 적은 3번 행동합니다.
숲(1–4) → 어두운 숲(5–9) → 지하 동굴 보스(10). 주인공: 기사 · 마법사 · 도적.

## 3D 버전 실행
`3d/index.html`을 웹 서버로 열거나 브라우저에서 직접 열면 됩니다. 모델은 `3d/models/*.js`(base64로 담은 GLB)에서 읽습니다.

## 에셋
3D 캐릭터: [KayKit Character Pack – Adventurers 1.0](https://kaylousberg.itch.io/kaykit-adventurers) by Kay Lousberg, CC0 (`3d/models/KayKit-LICENSE.txt`).
