# 레벨별 테스트 템플릿

> 테스트 출제 시 이 파일을 참조한다.
> 출제 원칙: 정답 암기가 아닌 **이해도와 판단력** 측정이 목적이다.

---

## 테스트 출제 원칙

1. **틀려도 괜찮다는 분위기 조성** — 테스트는 벌이 아니라 진단이다
2. **바로 정답 주지 않기** — 힌트 → 재시도 → 설명 순서
3. **"왜?"를 항상 포함** — 정답 맞혀도 이유를 물어본다
4. **AI 코드 포함 출제** — 실전과 동일한 상황 연습

---

## L1 — 개념 확인 테스트

### 형식 템플릿
```
📝 [개념명] 확인 퀴즈

Q1. [빈칸 채우기]
    const result = ___('hello');
    // result는 'HELLO'가 됩니다.

Q2. [O/X]
    async 함수는 항상 Promise를 반환한다. (O/X)

Q3. [단답형]
    null과 undefined의 차이를 한 문장으로 설명하세요.

Q4. [코드 출력 예측]
    다음 코드의 출력 결과는?
    console.log(typeof null);
```

### 예시 문제들

**JavaScript 비동기 L1**
```
Q1. Promise.all()과 Promise.allSettled()의 차이는?
    (a) 차이 없음
    (b) all은 하나라도 실패하면 전체 실패, allSettled는 모두 완료까지 기다림
    (c) allSettled가 더 빠름

Q2. 다음 코드의 문제점은?
    async function getData() {
      const result = fetch('https://api.example.com/data');  // ❌
      return result.json();
    }

Q3. try/catch가 async/await에서 왜 필요한가?
```

**Python 타입 힌트 L1**
```
Q1. 다음 중 올바른 타입 힌트는?
    (a) def greet(name: str) -> str:
    (b) def greet(name: String) -> String:
    (c) def greet(name) -> str:

Q2. Optional[str]과 str | None의 차이는?

Q3. 다음 코드에서 타입 힌트 문제를 찾아라:
    def add(a: int, b: int) -> float:
        return a + b  # 이 경우 실제 반환 타입은?
```

---

## L2 — 코드 읽기 테스트

### 목적
- 주어진 코드의 동작을 정확히 예측
- 버그/문제점 발견
- AI 생성 코드 패턴 인식 훈련

### 형식 템플릿
```
🔍 코드 읽기 미션

다음 코드를 읽고 질문에 답하세요.

[코드 블록]

Q1. 이 코드가 하는 일을 3줄 이내로 설명하세요.
Q2. 어떤 입력에서 문제가 생길 수 있나요?
Q3. 개선할 수 있는 부분이 있다면?
```

### 예시: React 컴포넌트 읽기
```jsx
// ⚠️ AI가 생성한 코드입니다. 문제를 찾아보세요.
function UserList({ users }) {
  const [data, setData] = useState([]);
  
  useEffect(() => {
    fetch('/api/users')
      .then(res => res.json())
      .then(data => setData(data));
  });  // 🐛 의도적인 버그 포함
  
  return (
    <div>
      {users.map(user => (
        <div>{user.name}</div>  // 🐛 의도적인 버그 포함
      ))}
    </div>
  );
}
```
**정답 힌트 (이용자가 3번 틀린 후 공개)**:
- 버그 1: useEffect 의존성 배열 없음 → 무한 루프
- 버그 2: map에 key prop 없음
- 버그 3: props의 users를 쓰면서 내부 data state도 있어 혼란

### 예시: Python 보안 문제 찾기
```python
# ⚠️ AI가 생성한 코드입니다. 보안 문제를 찾으세요.
import sqlite3

def get_user(username):
    conn = sqlite3.connect('users.db')
    cursor = conn.cursor()
    # 🐛 SQL 인젝션 취약점
    query = f"SELECT * FROM users WHERE username = '{username}'"
    cursor.execute(query)
    return cursor.fetchone()
```

---

## L3 — 코드 작성 테스트

### 목적
- 직접 구현 능력 측정
- 엣지 케이스 처리 능력 확인

### 형식 템플릿
```
💻 코드 작성 미션

[명확한 요구사항]
[입력/출력 예시]
[제약 조건]

채점 기준:
  □ 기본 케이스 동작 (40%)
  □ 엣지 케이스 처리 (30%)
  □ 코드 가독성 (20%)
  □ 에러 핸들링 (10%)
```

### 예시 미션들

**JS 미션: 디바운스 구현**
```
debounce(fn, delay) 함수를 구현하세요.

입력:
  - fn: 지연 실행할 함수
  - delay: ms 단위 지연 시간

동작:
  - 연속 호출 시 마지막 호출 기준으로 delay 후 실행
  - 중간 호출은 취소됨

테스트 케이스:
  const debounced = debounce(() => console.log('fired'), 300);
  debounced(); // 300ms 후 실행 예정
  debounced(); // 이전 취소, 300ms 리셋
  // → 마지막 호출 기준 300ms 후 딱 한 번 실행
```

**Python 미션: 데코레이터 작성**
```
실행 시간을 측정하는 @timer 데코레이터를 작성하세요.

동작:
  @timer
  def slow_function():
      time.sleep(1)

  slow_function()
  # 출력: "slow_function 실행 시간: 1.001초"

추가 요구:
  - 함수의 원래 이름과 docstring 보존
  - (심화) 인자로 단위 설정 가능하도록
```

---

## L4 — 리팩토링 테스트

### 목적
- AI 코드를 더 나은 코드로 개선하는 핵심 역량 훈련
- 바이브코딩 대응 실전 훈련

### 형식 템플릿
```
🔧 리팩토링 미션

아래는 AI가 생성한 코드입니다.
기능은 동작하지만 여러 문제가 있습니다.

[원본 코드]

개선 포인트를 찾고 리팩토링하세요.
최소 3가지 개선사항을 주석으로 설명하세요.
```

### 예시: Express API 리팩토링
```javascript
// AI 생성 코드 — 리팩토링 전
app.post('/login', (req, res) => {
  const username = req.body.username;
  const password = req.body.password;
  
  const user = db.query(`SELECT * FROM users WHERE username='${username}' AND password='${password}'`);
  
  if (user) {
    res.json({ success: true, user: user, token: 'abc123' });
  } else {
    res.json({ success: false, message: 'Wrong username or password' });
  }
});
```

**개선해야 할 것들 (힌트 — 틀릴 때 순차 공개)**:
1. SQL 인젝션 취약점 (파라미터화 쿼리 사용)
2. 비밀번호 평문 비교 (bcrypt 해시 비교)
3. 고정 토큰 (JWT 또는 secure random 사용)
4. 에러 핸들링 없음 (try/catch)
5. 사용자 정보 전체 반환 (비밀번호 포함 — 최소 정보만 반환)
6. 에러 메시지 정보 누출 (어떤 게 틀렸는지 알려주면 보안 취약)

---

## L5 — 아키텍처 테스트

### 목적
- 시스템 설계 능력 측정
- 트레이드오프 설명 능력 확인

### 형식 템플릿
```
🏗️ 아키텍처 토론

다음 상황에서 어떻게 설계하겠습니까?

[시나리오]

답변 요소:
  1. 어떤 기술 스택을 선택하겠습니까? 이유는?
  2. 어떤 데이터 구조로 저장합니까?
  3. 가장 큰 기술적 위험은 무엇입니까?
  4. 초기 버전에서 의도적으로 뺄 것은 무엇입니까?
```

### 예시 시나리오
```
시나리오: 배달 앱 실시간 위치 추적

요구사항:
  - 라이더 위치를 10초마다 서버로 전송
  - 고객이 실시간으로 라이더 위치를 지도에서 봄
  - 동시 사용자 5,000명 예상
  - 개발 인원 2명, 3개월 런칭 목표

이 시스템을 어떻게 설계하겠습니까?
```

---

## 테스트 후 피드백 형식

```
## 📊 오늘의 학습 점검

맞힌 것: [항목]
더 다듬을 것: [항목]

[틀린 부분 집중 설명 — 예시와 함께]

다음 학습 추천:
  → [부족한 부분을 채울 토픽]

다음 테스트 예고:
  → [몇 개 개념 후 어떤 유형 출제 예정]
```
