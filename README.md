# 🧭 티맵 길안내 링크 (tmap-link)

주소 대신 **좌표**로 도착지를 찍어, 카카오톡에 붙여넣으면 상대방 티맵에서 바로 길안내가 시작되는 링크를 만드는 페이지입니다.
주소 검색이 엉뚱한 입구로 안내하는 산·공원·강변·공터 촬영지에 정확한 지점을 보낼 때 씁니다.

- 받는 화면: https://ojw62647-sudo.github.io/tmap-link/
- 만드는 화면(관리자 PIN): https://ojw62647-sudo.github.io/tmap-link/fixer.html

## 두 개의 페이지

| 페이지 | 누가 | 하는 일 |
| --- | --- | --- |
| `index.html` | 링크를 받은 사람 | `?d=…`(또는 옛 형식 `?lat=…&lng=…`)가 있을 때만 도착지 이름·좌표와 티맵 실행 버튼을 보여 줍니다. **파라미터가 없으면 안내 카드만** 뜨고, 링크 만들기 화면은 이 페이지에 아예 없습니다. |
| `fixer.html` | 정우 님(관리자) | PIN 4자리로 잠긴 링크 만들기 화면. Leaflet 지도에서 위치를 찍고 `?d=…` 링크를 만들어 복사·공유합니다. |

- `fixer.html`은 어느 페이지에서도 링크하지 않습니다. 주소를 직접 열어야 합니다.
- `fixer.html`에는 `noindex, nofollow`를 걸어 두었습니다.

## 링크 형식

- 새 형식(짧은 코드): `https://ojw62647-sudo.github.io/tmap-link/?d=eyJuIjoi...`
  - Base64URL(패딩 없음)로 인코딩한 JSON `{ "n": 이름, "a": 위도, "o": 경도 }`
  - 주소창만 보고 좌표·이름을 알아보거나 고치기 어렵습니다.
- 옛 형식(호환): `?name=…&lat=…&lng=…`, `?destination=…` — 받는 화면에서 그대로 동작합니다.

## 관리자 PIN 잠금 (fixer.html)

- 처음 열면 PIN 4자리를 묻는 잠금 화면이 뜹니다. (PIN: 정우 님 지정 4자리)
- 소스에는 평문 PIN 대신 **SHA-256 해시**만 둡니다. 입력값을 SHA-256으로 바꿔 비교합니다.
- 한 번 통과하면 `localStorage`(키 `tmap-fixer-auth-v1`)에 인증 토큰을 저장해 180일 동안 바로 열립니다.
- 우측 상단 **잠금** 버튼을 누르면 토큰을 지우고 다시 잠급니다.
- 확인은 `crypto.subtle`(HTTPS 필요)로 합니다. `file://`로 열면 동작하지 않습니다.
- 주의: 4자리 PIN은 화면 잠금용입니다. 소스의 해시는 누구나 볼 수 있으므로, PIN을 아는 사람은 열 수 있습니다. 정말 감춰야 하는 자료는 두지 마세요.

## 지도로 찍기 (Leaflet, API 키 불필요)

- **일반 지도**(OpenStreetMap) / **위성 지도**(Esri World Imagery + 지명 라벨) 한 버튼 전환
- 지도 탭 → 핀 찍힘, 핀 드래그 → 좌표 다시 계산, 좌표 입력란에 자동 반영 (반대 방향도 동작)
- **📍 내 위치** — `navigator.geolocation`으로 현재 위치로 이동해 핀을 찍고 정확도 원을 표시
- **장소 검색** — Nominatim(`countrycodes=kr`, `accept-language=ko`) + Photon 결과를 합쳐 표시
- 마지막으로 본 지도 위치는 브라우저 `localStorage`에만 저장 (서버 전송 없음)
- Leaflet 로드 실패 시 지도 대신 안내 문구를 띄우고 수동 좌표 입력은 그대로 동작

## 딥링크 규격

- 안드로이드: `tmap://route?goalname=이름&goalx=경도&goaly=위도`
- 아이폰: `tmap://route?rGoName=이름&rGoX=경도&rGoY=위도`
- `goalx`·`rGoX` 는 **경도(lng)**, `goaly`·`rGoY` 는 **위도(lat)** 입니다. 바꿔 넣으면 다른 곳으로 안내합니다.
- 네이버 지도: `https://map.naver.com/p/search/{lng},{lat}`
- 카카오맵: `https://map.kakao.com/link/to/{이름},{lat},{lng}`

## 좌표 붙여넣기 (fixer.html)

`37.566535, 126.977969`, `37.566535 126.977969`, 구글 지도 링크(`/@37.5665,126.9779,17z`), 네이버·다음 지도 링크의 숫자까지 받습니다.
경도·위도를 바꿔 붙여넣어도 값의 범위(한국: 위도 33~39.5, 경도 124~132.5)를 보고 알아서 바로잡습니다.

## 구성

- `index.html` — 받는 화면 (스타일·스크립트 포함, 외부 의존은 Pretendard 폰트)
- `fixer.html` — 만드는 화면 (PIN 잠금 + 지도, 외부 의존은 Pretendard·Leaflet CDN)
- `og.png` — 카톡 링크 미리보기 이미지 (1200×630)
