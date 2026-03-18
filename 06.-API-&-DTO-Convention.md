# API & DTO Convention

## 📌 Overview
API 호출 및 데이터 구조 정의 방식을 규정합니다.

---

## ✅ Rules

### 1. API 함수

`export const fetchUser = () => {};`

---

### 2. DTO 정의

`
type UserDto = {
  id: number;
};
`

---

### 3. 데이터 가공
- API 또는 hook에서 처리

---

### 4. 네이밍
- fetch / create / update / delete prefix 사용

---

## 🚫 Anti-pattern

- 컴포넌트 내부에서 직접 API 호출 및 데이터 가공