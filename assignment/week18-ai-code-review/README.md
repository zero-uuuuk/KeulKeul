# Week 18: GitHub Actions로 AI 리뷰 봇 만들기

이 저장소에 **AI 리뷰 봇**을 직접 붙인다. PR이 올라오면 GitHub Actions가 저장소 상태를 모아 OpenAI에 보내고, 받은 리뷰를 PR 코멘트로 남긴다. 봇이 보는 것은 하나다. `assignment/`의 모든 주차 폴더가 메인 `README.md`의 "실습 구성" 목차에 들어 있는지 확인한다.

핵심 흐름:

```text
PR이 열리거나 업데이트된다
-> GitHub Actions가 돈다. assignment/** 나 README.md 를 건드린 PR만 대상이다
-> 주차 폴더 목록, README 실습 구성 목차, 각 주차 README 앞부분을 모은다
-> OpenAI Responses API를 호출하고 JSON으로 응답을 받는다
-> PR 코멘트를 쓴다. 이미 있으면 같은 코멘트를 고쳐 쓴다
```

```text
.github/
├── workflows/
│   └── readme-review.yml   # 언제, 어떤 권한으로 돌지
└── scripts/
    └── readme_review.py    # 수집, 프롬프트, OpenAI 호출, 코멘트
```

## 봇이 남기는 코멘트

- 빠진 주차가 있으면 폴더 이름과 목차에 넣을 설명 한 줄을 제안한다.
- 목차에는 있는데 폴더가 없는 줄이 있으면 함께 알린다.
- 모두 반영돼 있으면 "목차 반영 확인" 한 줄을 남긴다.
- 코멘트는 참고용이다. 필수 검사가 아니라서 머지를 막지 않는다.

## 설정

| 항목 | 위치 | 값 |
| --- | --- | --- |
| `OPENAI_API_KEY` | Settings → Secrets and variables → Actions → Secrets | OpenAI API 키 |
| `OPENAI_MODEL` | 같은 화면의 Variables, 넣지 않아도 된다 | 비워 두면 `gpt-5.6-luna` |

fork에서 올린 PR에는 GitHub가 시크릿을 넘기지 않는다. 그런 PR에서는 리뷰를 건너뛴다. 이 저장소에 브랜치를 만들어 PR을 올려야 봇이 돈다.

## 직접 해 보기

1. 이 저장소에 브랜치를 만들고 `assignment/` 아래에 새 주차 폴더를 추가한다. README 목차는 고치지 않는다.
2. PR을 연다. Actions 탭에서 `README review`가 도는지 본다.
3. PR 코멘트에 새 주차가 빠졌다는 리뷰와 제안 문장이 달리는지 확인한다.
4. 제안을 참고해 `README.md` 목차를 고치고 push한다. 같은 코멘트가 "목차 반영 확인"으로 바뀌는지 확인한다.

API를 부르지 않고 봇이 OpenAI에 보낼 프롬프트만 보려면 저장소 루트에서 실행한다.

```bash
python3 .github/scripts/readme_review.py --dry-run
```

## 생각해 볼 것

- 폴더가 목차에 있는지는 스크립트로도 정확히 확인할 수 있다. 어떤 판단을 AI에 맡기고, 어떤 판단을 규칙으로 남길지 정해 본다.
- 프롬프트의 `SYSTEM_PROMPT`를 고쳐서 봇이 다른 것도 보게 만들어 본다. 예를 들어 주차 README에 실습 후 리소스 삭제 안내가 있는지 확인하게 할 수 있다.
