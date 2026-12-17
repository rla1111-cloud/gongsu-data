# gongsu-data

'노가다 잡부-공수 계산기' 앱이 읽어 가는 데이터예요.

- `shop.json` — 앱의 🛒 현장템 페이지 목록
  - `banner`: 맨 위 계절 배너 문구
  - `cats`: 공구 전체 · 현장 꿀템 (누르면 안쪽 목록 + 쿠팡에서 더 보기)
  - `basics`: 자주 찾는 기본템 (깔창·장갑·후레쉬·랜턴)
  - `mainBtn`: 메인(달력) 화면 달력 아래 띠 배너 문구
  - `season`: 계절템 — 계절이 바뀌면 여기와 banner만 바꾸면 돼요
  - 이 파일만 고치면 앱 업데이트 없이 목록이 바뀌어요.
  - 앱은 아래 주소에서 읽어 가요:
    `https://raw.githubusercontent.com/rla1111-cloud/gongsu-data/main/shop.json`
  - 고칠 때 JSON 모양(쉼표·따옴표)이 깨지면 앱은 안에 넣어 둔 기본 목록을 대신 보여 줘요.
