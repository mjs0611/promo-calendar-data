# promo-calendar-data

쏠쏠달력(promo-calendar) 미니앱의 프로모션 데이터 저장소입니다.
데일리 큐레이션 루틴이 공식 이벤트·보도자료 기반으로 `promotions.json`을 갱신합니다.

- 모든 항목은 `sourceUrl`(출처)과 기간 필수, 날짜는 KST(+09:00) 명시
- 스키마 검증: `node scripts/validate-promotions.mjs promotions.json`
- 앱은 raw URL로 이 파일을 읽습니다 (이 레포는 public 필수)

## 결제 방법

`payMethod`는 선택 항목입니다. 출처에서 결제 방법을 하나로 확인했을 때만 아래 표기 중 하나를 씁니다.
여러 방법을 허용하거나 목록에 없거나 확인할 수 없으면 `null`을 씁니다.
디토 앱은 이 칸이 없는 기존 자료에서만 제목으로 결제 방법을 추정합니다.

- 토스페이, 토스 페이스페이, 네이버페이, 네이버페이 QR 결제, 카카오페이, 삼성페이, 애플페이
- 현대카드, 삼성카드, 신한카드, KB국민카드, BC카드, 쿠팡 와우카드
