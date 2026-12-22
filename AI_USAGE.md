# 생성형 AI 사용 기록

이 과제에서 생성형 AI(ChatGPT, Claude, Gemini, Copilot 등)를 쓸 때마다 아래 표에 **한 줄씩** 추가할 것.

- **날짜**: 사용한 날 (YYYY-MM-DD)
- **도구**: 사용한 AI 도구 이름
- **관련 기능**: F1–F5 중 무엇 (Git 사용법·README 등 기능과 무관하면 `기타`)
- **무엇을 물었나**: 질문·요청 내용을 구체적으로 (예: "pygame 에서 사각형 충돌을 확인하는 함수")
- **결과를 어떻게 반영/수정했나**: 받은 답을 그대로 썼는지, 어디를 고쳤는지, 쓰지 않았다면 왜인지

AI 를 전혀 쓰지 않았다면 표를 지우고 "이 과제에서 생성형 AI 를 사용하지 않았습니다." 라고 적을 것.
아래 `예시` 줄은 지우고 제출할 것.

| 날짜 | 도구 | 관련 기능 | 무엇을 물었나 | 결과를 어떻게 반영/수정했나 |
|---|---|---|---|---|
| 2026-11-19 | Claude | 기타 | Python 3.14 에서 pygame 설치가 실패하는 오류의 의미를 질문함 | pygame 이 설치되고 실행되는 Python 3.12 conda 환경으로 바꿔서 해결함 |
| 2026-11-19 | Claude | F1 | 방향키로 플레이어를 좌우로 이동시키고 화면 밖으로 나가지 않게 제한하는 코드를 요청함 | 제안받은 키 입력 확인과 화면 경계 제한 코드를 Player.update 에 직접 작성하고, 게임을 실행해 확인함 |
| 2026-11-20 | Claude | F2 | Player.shoot 에서 Bullet 만드는 방법 | 제안받는 코드를 entities.py에 직접 작성후 python main.py 로 실행하여 확인함 |
| 2026-11-20 | Claude | F2 | Bullet.update 에서 총알을 위로 움직하고 화면 밖에 self.kill 하는 방법 | 제안받는 코드를 entities.py에 작성및 확인함 |
| 2026-11-20 | Claude | F2 | 총알이 화면 밖으로 나가면 사라지는지 확인하는 방법 | 알려 준 대로 main.py의 update 에 임시로 print(len(self.bullets))를 넣어 확인함 |
| 2026-11-20 | Claude | F2 | handle_events 에서 SPACE 키로 총알를 쏘는 코드 요청 | 제안받는 코드를 main.py에 직접 입력하고 실행한 뒤 확인함 | 
| 2026-11-20 | Claude | F3 | groupcollide 로 총알과 적이 부딪히면 점수 올리는 코드와 왼쪽 위에 SCORE 를 표시하는 코드 | 제안받는 코드를 main.py의 update와 draw에 직접 입력한 뒤 시행해서 확인함 |
| 2026-11-21 | Claude | F4 | spritecollide 로 적이 player에 닿으면 life를 줄이는 코드, 적이 화면 아래로 지나가면 life 줄이는 코드, 생명이 0 이하이면 end_game 호출 코드, GAME OVER, SCORE 와 이번 판 점수 표시한 코드 | 제안받는 코드를 main.py에 직접 입력하고 실행하고 확인함 | 
| 2026-11-22 | Claude | F5 | 최고 점수를 파일에 저장하고 읽는 방법, 이번 점수가 최고 점수보다 높을 때만 갱신하는 방법, 게임 오버에서 R 키로 재시직하는 코드, HIGH SCORE 와 재시작 안내 화면에 표시 방법 | 코드 구조와 예시를 참고해서 직접 작성하고 실행해서 확인함 |
| 2026-12-22 | ChatGPT | 기타 | 연속 발사 기능을 위한 독립적인 브랜치 생성 방법을 질문 | issue/10-autofire 브랜치를 생성하여 작업함 |
| 2026-12-22 | ChatGPT | 기타 (추가 기능) | 스페이스바를 누르고 있을 때 연속 발사하는 방법을 요청 | FIRE_INTERVAL 상수와 fire_bullet(), update_autofire() 메서드를 추가함 |
| 2026-12-22 | ChatGPT | 기타 (추가 기능) | 연속 발사 중 키 입력, 일시정지 및 재시작 처리 방법을 요청 | space_down과 fire_cooldown을 활용하고 기존 일시정지 기능을 유지함 |
| 2026-12-22 | ChatGPT | 기타 | FIRE_INTERVAL ImportError 및 update_autofire AttributeError 해결 방법을 질문 | 누락된 상수와 메서드를 추가하고 게임이 정상 실행되는 것을 확인함 |
| 2026-12-22 | ChatGPT | 기타 (추가 기능) | 시작 화면에 연속 발사 조작 안내를 추가하는 방법을 요청 | draw_title()의 조작 안내 문구를 수정함 |
