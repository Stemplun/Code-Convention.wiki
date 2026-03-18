# Code Style

## 📌 Overview
코드의 일관성과 가독성을 유지하기 위한 기본 스타일 규칙을 정의합니다.

---

## ✅ Rules

### 1. 들여쓰기
- space 2칸 사용

---

### 2. 세미콜론
- 모든 문장 끝에 세미콜론 사용

`const count = 1;`

---

### 3. 문자열
- single quote(') 사용

`const name = 'harim';`

---

### 4. trailing comma
- 멀티라인에서는 trailing comma 사용

`
const arr = [
  1,
  2,
];
`

---

### 5. 줄 길이
- 한 줄 최대 100자 권장

---

## 🚫 Anti-pattern

`const name = "harim"`

---

## 💡 Notes
- Prettier 설정을 통해 자동 정렬을 권장합니다.