# 스크럼

## 스크럼 내용

### 1. 컨벤션 정하기
1.1 git

1.1.1 git commit 메시지

- git commit은 `Emoji Type: Example Commit Message`로 한다
```
예시
 ✨feat: Add music recommendation feature
 🐛bug: Fix duplicate results in recommendation
```
1.1.2 git Branch는 `구분/이슈번호-작업할내용-이름초성`으로 한다
```
예시
 feature/3-mainpage-ksy
 refactor/5-footer-kjs
```
1.1.3 이슈를 올릴때는 기존에 올려둔 템블릿에 따른다

1.1.4 PR 리뷰 및 머지
- 리뷰 승인자 명수정하기 → 2명 → 불편하면 줄일 예정
- 머지할때 본인이 할건지 혹은 PM이 할건지 → 각자(까먹지 말기)

---

1.2 폴더 구조
- 컨포넌트 폴더는 src 하위에 위치하여야한다.

---

1.3 폴더, 파일 네이밍 규칙

| 항목 | 표기법 | 예시 |
| -- | -- | -- |
| 디렉토리 이름 | kebab-case | my-page  |
| 동적 라우팅 디렉토리 이름 | camelCase | [productType]  |
| 컴포넌트 파일 | PascalCase | ListItem.tsx |
| 유틸 파일(필요하면) | kebab-case? camelCase? |  
| 컴포넌트명 | PascalCase, 가능한 파일명과 일치 | ListItem |
| 변수명 | camelCase | userName, boardType |
| 함수명 | camelCase | handleClick, fetchProducts |
| 상수 | SCREAMING_SNAKE_CASE |   |
| 인터페이스 | PascalCase | User, PostReply |
| Props 타입 | 접미어 Props 사용 | newPageProps |
 
---

1.4 CSS 스타일링
- Tailwind CSS 사용
- 클래스 순서 통일: layout → box model → text → color → transition

---

1.5  ESLint, Prettier
1.5.1 ESLint: `no-unused-vars` 경고 처리
1.5.2 Prettier: `printWidth` 사이즈 → 120

---

1.6 상태 관리: Zustand

---

1.7 반응형 & 다크모드 대응
- 모바일로만 접근 가능하도록 할건지 혹은 PC사이트도 구현할 예정인지 →일단 모바일
- 다크모드 구현 예정? → 우선순위 X

---

### 2. 주제 정하기
   - 아이스크림 판매
    - 중고 취미 키트 공유 플랫폼
    - 디자인 소품 정기 구독 상점
    - 옷 판매
        - 쥬얼리
        - 잠옷 → 결정