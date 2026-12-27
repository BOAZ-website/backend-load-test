# backend-load-test

모집 API가 지원자가 몰릴 때도 견디는지 확인하는 부하 시험 저장소입니다. 실제 백엔드는 [backend](https://github.com/BOAZ-website/backend) 저장소에서 개발합니다.

## 어디에 무엇이 있나요

| 브랜치 | 내용 |
|---|---|
| `dev`(기본) | 시험용으로 복사한 예전 백엔드 코드 |
| `test/#2-scenario-v2` | k6 스크립트(`k6-script/script.js`), 실행 안내(`docs/load-test-guide.md`), 시험 계획(`docs/load-test-plan.md`), Prometheus 설정(`prometheus.yml`) |

`test/#2-scenario-v2`에는 backend의 배포 워크플로가 함께 들어 있으므로 그대로 `dev`나 `main`에 머지하지 않습니다.

## 시험하기 전에

- 부하 시험은 대상 서버에 실제 요청과 데이터를 만듭니다. 대상 주소를 먼저 확인하고, 운영 서버가 대상이면 PM의 승인을 받습니다.
- 시험용 토큰 파일(`tokens.csv`), `.env`, SSH 키는 커밋하지 않습니다.

## 개발 규칙

브랜치, 커밋, 이슈, PR 규칙은 [engineering-playbook](https://github.com/BOAZ-website/engineering-playbook)을 따릅니다. 이 저장소에만 있는 규칙은 [AGENTS.md](AGENTS.md)에 있습니다.

클론한 뒤 아래 명령을 한 번 실행해 커밋 메시지 검사를 켭니다.

```bash
git config core.hooksPath .githooks
```

<!-- 봇 승인 시험. 머지하지 않음 -->
