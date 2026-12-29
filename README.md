# ENG QR 주문
1. Firebase eng-qr-order 프로젝트의 Realtime Database를 잠금 모드로 생성합니다. 규칙 탭에서 database.rules.json 내용을 붙여 넣고 게시합니다. 다른 서비스가 사용하는 기존 규칙은 덮어쓰지 마세요.
2. GitHub 전용 저장소 최상위에 index.html과 config.js를 올립니다. Settings → Pages → Deploy from a branch → main → /(root) → Save.
3. 배포 주소에서 기본 데이터베이스 자동 확인이 끝나면 새 주문판 만들기를 한 번만 누릅니다.
4. 주문판 링크 복사로 전체 주소를 보관하고 운영 기기끼리만 공유하세요. 같은 링크에서 12번 주문 등록, 완료, 삭제를 테스트하세요.
링크 소지자는 주문을 변경하고 삭제할 수 있습니다. 개인정보를 입력하지 마세요. 로그인 없이 새 주문판을 만들 수 있으므로 행사 종료 후에는 규칙에서 읽기와 쓰기를 차단하세요.
