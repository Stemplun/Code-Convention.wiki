# 📌 Overview

- 코드 전반에서 사용하는 네이밍 규칙을 정의합니다.

## ✅ Rules
### 1. 변수 / 함수

- camelCase 사용

```
  const userName = 'harim';

  function getUserInfo() {}
```
### 2. 컴포넌트

- PascalCase 사용

```
  function UserCard() {}
```

### 3. 상수

- UPPER_SNAKE_CASE 사용

```
  const MAX_COUNT = 10;
```

### 4. boolean 변수

- is / has / can prefix 사용

```
  const isLoading = true;
  const hasError = false;
```

### 🚫 Anti-pattern
```
  const username = '';
  const USERname = '';
```