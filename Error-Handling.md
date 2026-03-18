# Error Handling

## 📌 Overview
에러 처리 방식과 사용자 대응 기준을 정의합니다.

---

## ✅ Rules

### 1. try/catch 사용

`
try {
  // logic
} catch (error) {
  // handle
}
`

---

### 2. 사용자 메시지
- 사용자에게는 이해 가능한 메시지 제공

---

### 3. 로깅
- 개발용 에러는 별도로 관리

---

## 🚫 Anti-pattern

- 에러를 무시하거나 console만 찍고 끝내는 경우