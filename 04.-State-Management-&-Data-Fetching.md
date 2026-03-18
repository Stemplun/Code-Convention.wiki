# State Management & Data Fetching

## 📌 Overview
서버 상태 관리 및 데이터 패칭 규칙을 정의합니다.

---

## ✅ Rules

### 1. 서버 상태 관리
- 서버 데이터는 React Query 사용

---

### 2. query key
- 배열 형태로 정의

`['user', userId];`

---

### 3. 커스텀 훅
- 데이터 패칭은 custom hook으로 분리

`function useUser() {}`

---

### 4. 데이터 가공
- select 또는 hook 내부에서 처리

---

## 🚫 Anti-pattern

`
useEffect(() => {
  fetch('/api');
}, []);
`