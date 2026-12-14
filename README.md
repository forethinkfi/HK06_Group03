# HK06_Group03

> 한 줄 소개를 적어주세요.

기술 스택이 정해지기 전에도 바로 쓸 수 있는 범용 프로젝트 템플릿입니다.
문서, 검증(QA), 참고자료를 코드와 함께 한 저장소에서 관리합니다.

## 폴더 구조

```
.
├── AGENTS.md              # AI 에이전트(Claude 등) 작업 규칙
├── CHANGELOG.md           # 버전별 변경 이력
├── docs/                  # 개발 중 생기는 모든 문서
│   ├── index.md           # 문서 목차 (여기서 시작)
│   ├── steps/             # STEP 단위 작업 기록 (STEP-01, STEP-02 ...)
│   ├── adr/               # 중요한 기술 결정 기록 (ADR)
│   ├── design/            # 기획서, 화면 설계, 디자인 가이드
│   ├── verification/      # 검증/QA 결과와 스크린샷 (PC 1440 / 모바일 390)
│   ├── issues/            # 이슈 정리, 버그 분석 메모
│   └── _templates/        # 문서 템플릿 모음
├── references/            # 참고자료 (읽기 전용, 수정하지 않음)
├── src/                   # 소스 코드 (스택 결정 후 구조 정함)
├── tests/                 # 자동화 테스트
│   ├── unit/              # 단위 테스트
│   ├── e2e/               # 사용자 흐름 테스트
│   └── visual/            # 화면 비교 테스트
├── scripts/               # 빌드, 배포, 유틸 스크립트
├── portfolio/             # 완성본 캡처, 포트폴리오용 자료
└── .github/               # 이슈/PR 템플릿, GitHub Actions
```

## 작업 흐름

1. 할 일을 정하면 `docs/_templates/step.md`를 복사해 `docs/steps/STEP-01-작업이름.md`를 만듭니다.
2. 작업 중 중요한 결정은 `docs/adr/`에 남깁니다.
3. 작업이 끝나면 `docs/verification/`에 검증 결과와 스크린샷을 남깁니다.
4. 변경 사항은 `CHANGELOG.md`에 한 줄씩 기록합니다.

## 시작하기

스택이 정해지면 실행 방법을 여기에 적어주세요.
