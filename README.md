# coding-mentor skill

AI 코딩 독학을 위한 멘토 스킬 파일입니다. ChatGPT, Claude.ai, Claude Code에서 모두 사용할 수 있습니다.

칭찬만 하는 AI 대신 — 냉정하게 평가하고, 직접 짜게 시키는 코딩 멘토입니다.

---

## 사용 방법

### ChatGPT

1. 이 페이지에서 `SKILL.md` 파일을 클릭합니다
2. 내용 전체를 복사합니다 (Ctrl+A → Ctrl+C)
3. ChatGPT 접속 → 왼쪽 아래 프로필 아이콘 → **설정**
4. **개인 맞춤 설정** → **맞춤 지침** 클릭
5. 아래 칸 *"ChatGPT는 어떻게 응답해야 하나요?"* 에 붙여넣기
6. 저장 후 새 대화에서 "코딩 배우고 싶어"로 시작

> ⚠️ 기존 커스텀 인스트럭션이 있다면 교체됩니다. 기존 내용을 먼저 저장해두세요.

---

### Claude.ai

1. `SKILL.md` 파일 내용 전체를 복사합니다
2. claude.ai 접속 → 왼쪽 사이드바 **프로젝트** 클릭
3. **새 프로젝트 만들기** → 이름: "코딩 멘토"
4. 프로젝트 설정 → **프로젝트 지침**에 붙여넣기
5. 프로젝트 안에서 새 대화 시작

---

### Claude Code (터미널)

```bash
claude skill add https://github.com/TheRoundrycode/coding-mentor
```

설치 후 `/coding-mentor` 명령어로 시작합니다.

Claude Code에서는 학습 기록이 파일로 저장돼 세션이 끊겨도 이어집니다.

---

## 스킬이 하는 일

- **목표 맞춤 언어 추천** — 만들고 싶은 것과 학습 시간에 따라 Python / JavaScript / Flutter 중 추천
- **직접 짜게 시킵니다** — 개념 설명 후 반드시 코딩 미션 부여. 복붙 없이 손으로 짜야 다음으로 넘어감
- **냉정한 평가** — "잘하셨어요" 없음. 동작 여부 / 요구사항 충족도 / 현재 레벨을 근거와 함께 평가
- **AI 코드 검증법 훈련** — AI가 짠 코드를 그냥 쓰지 않고 읽고 판단하는 능력을 같이 키움

---

## 파일 구조

```
SKILL.md                  ← 핵심 파일 (이것만 복사해도 됩니다)
coding-mentor.skill       ← Claude Code 설치용 패키지
references/
  curriculum.md           ← 언어별 커리큘럼
  honest-assessment.md    ← 평가 기준
  vibe-coding.md          ← 바이브코딩 검증 가이드
  learner-profile.md      ← 학습자 프로파일링
  senior-standards.md     ← 시니어 기준
  test-templates.md       ← 미션 템플릿
```

---

## 라이선스

MIT — 자유롭게 사용, 수정, 배포 가능합니다.
