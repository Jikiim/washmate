# WashMate

공용 세탁실의 세탁기 상태를 실시간으로 보여 주고, 세탁이 끝나거나 차례가 오면 알려 주는 앱의 프로토타입입니다.

**실행:** https://jikiim.github.io/washmate/

## 기능

| 기능 | 설명 | 바로가기 |
|---|---|---|
| 세탁실 현황 | 세탁기·건조기마다 사용 가능, 사용 중, 수거 대기, 점검 중 상태와 남은 시간을 보여 줍니다. 기기를 누르면 종료 예정 시각과 대기 인원을 볼 수 있습니다. | [#status](https://jikiim.github.io/washmate/#status) |
| QR로 세탁 시작 | 세탁기에 붙은 QR을 찍고 코스를 고르면 ‘내 세탁’으로 등록됩니다. | [#qr](https://jikiim.github.io/washmate/#qr) |
| 내 세탁 | 남은 시간과 세탁·헹굼·탈수 진행 단계를 보여 주고, 알림 설정을 바꿀 수 있습니다. | [#mywash](https://jikiim.github.io/washmate/#mywash) |
| 완료 알림과 수거 | 세탁이 끝나면 푸시 알림이 오고, 빨래를 꺼내면 수거 완료로 처리되어 다음 대기자를 부릅니다. | [#done](https://jikiim.github.io/washmate/#done) |
| 미수거 재알림 | 빨래를 꺼내지 않으면 10분 뒤 다시 알리고, 20분이 지나면 수거 지연으로 표시해 한 번 더 알립니다. | [#remind](https://jikiim.github.io/washmate/#remind) |
| 대기열 | 빈 세탁기가 없을 때 대기를 등록하면 순번과 예상 시작 시간을 보여 주고, 차례가 오면 알립니다. 5분 안에 QR을 찍지 않으면 다음 사람에게 넘어갑니다. | [#queue](https://jikiim.github.io/washmate/#queue) |
| 고장 신고 | 증상을 골라 관리자에게 고장을 알립니다. | [#report](https://jikiim.github.io/washmate/#report) |

## 참고

- 센서, 서버, 푸시 알림, 다른 이용자는 브라우저 안에서 시뮬레이션합니다.
- 시간은 기본 20배속으로 흐르며, 앱의 **전체** 탭에서 배속과 **다음 일로 건너뛰기**로 조절할 수 있습니다.
- **빨래 꺼냈어요** 버튼은 문 센서가 문 열림을 감지한 상황을 대신합니다.
