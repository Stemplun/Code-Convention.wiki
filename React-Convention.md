# React Convention

## 📌 Overview
React 컴포넌트 작성 시 구조와 작성 규칙을 정의합니다.

---

## ✅ Rules

### 1. 컴포넌트 구조

`
function Component() {
  // hooks

  // handlers

  // render
  return <div />;
}
`

---

### 2. 이벤트 핸들러
- handle prefix 사용

`const handleClick = () => {};`

---

### 3. props 타입 정의

`
type Props = {
  title: string;
};

function Card({ title }: Props) {}
`

---

### 4. 파일명
- 컴포넌트 파일은 PascalCase 사용

---

## 🚫 Anti-pattern

`function component() {}`