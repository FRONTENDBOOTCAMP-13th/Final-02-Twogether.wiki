### 1. 네이밍 규칙

| 항목               | 표기법          | 예시                   |
|--------------------|------------------|------------------------|
| 디렉토리 이름       | `kebab-case`     | `my-page`, `edit-profile` |
| 동적 라우팅 폴더    | `camelCase`      | `[productType]`, `[boardId]` |
| 컴포넌트 파일       | `PascalCase`     | `ProductCard.tsx`      |
| 컴포넌트명          | `PascalCase`     | `ProductCard`          |
| 유틸/함수/변수명    | `camelCase`      | `handleClick`, `userName` |
| 상수               | `SCREAMING_SNAKE_CASE` | `API_BASE_URL`    |
| 타입               | `PascalCase`     | `User`, `OrderItem`    |
| Props 타입         | `PascalCase`     | `ProductCardProps`     |

---

### 2. CSS 컨벤션

- **Tailwind CSS** 사용
- **클래스 순서**는 다음 기준에 맞춰 작성한다:  
  `layout → box model → text → color → transition`

```tsx
// 예시
<div className="flex items-center gap-2 p-4 text-sm text-gray-700 bg-white transition-colors" />
```

---

### 3. Lint & Format
#### 3.1. ESLint
- no-unused-vars → 경고 처리
- 기본 preset: next, react-hooks, typescript
#### 3.2. Prettier
- printWidth: 120
- 코드 자동 정렬 활성화

---

### 4. 상태 관리
**Zustand 사용**
- store 파일은 src/stores 폴더 내에 생성한다.
- 각 도메인별 store로 분리하여 관리한다.
  - 예: useUserStore.ts, useCartStore.ts
```
// 예시
const useUserStore = create<UserState>((set) => ({
  user: null,
  login: (user) => set({ user }),
}));
```