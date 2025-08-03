### 1. 커밋 메시지 컨벤션

Emoji | Type | Description | Example Commit Message
-- | -- | -- | --
🎉 | init | 초기 프로젝트 설정 | 🎉init: Initialize project
✨ | feat | 새로운 기능 추가 / 기존 기능의 주요 변경 | ✨feat: Add music recommendation feature
🔥 | remove | 코드나 파일 삭제 | 🔥remove: Delete unused image files
🐛 | bug | 버그 수정 | 🐛bug: Fix duplicate results in recommendation
✏️ | typo | 오타 수정 (코드 또는 문서) | ✏️typo: Fix comment typo
📝 | docs | 문서 수정 (README 등) | 📝docs: Update README with project info
💄 | style | CSS, UI 관련 수정 (기능 변경 없이 스타일만 변경) | 💄style: Change button color
♻️ | refactor | 코드 리팩토링 (동작 변화 없음) | ♻️refactor: Improve conditional structure
🧪 | test | 테스트 코드 추가, 수정, 삭제 | 🧪test: Add unit tests for recommendation
🍱 | assets | 이미지, 아이콘 등 에셋 파일 추가 | 🍱assets: Add character images
🐳 | chore | 기타 설정 작업 (패키지 설정, 환경 설정 등) | 🐳chore: Update tsconfig paths
👔 | logic | 비즈니스 로직 수정 | 👔 logic: Add order calculation logic
🔀 | merge | 브랜치 병합 | 🔀merge: Merge develop branch
💬 | comment | 코드에 주석 추가 또는 변경 | 💬comment: Add comment for fetch function
🚚 | rename | 파일명, 폴더명 변경 | 🚚rename: Rename components to ui-components
🚀 | deploy | 배포 | 🚀deploy: deploy

```
// 예시
✨ feat: Add post creation form
🐛 bug: Fix issue with post deletion
```

---

### 2. 브랜치 네이밍 컨벤션
`<작업유형>/<이슈번호>-<작업내용>-<이름초성>`

작업 유형 | 설명
-- | --
feature | 새로운 기능 개발
fix | 버그 수정
refactor | 리팩토링
chore | 설정, 빌드 등 기타 작업
style | UI / CSS 작업
docs | 문서 작업

```
// 예시
feature/3-mainpage-ksy
refactor/5-footer-kjs
```

---

### 3. 이슈 제목 컨벤션
`[구분] 이슈/PR을 요약`

구분 | 설명
-- | --
설정 | 프로젝트 설정
개발 | 새로운 기능의 개발
버그 | 버그 리포트

```
// 예시
[버그] CartItemCard 이미지 경로 문제
[개발] api사용하여 게시판 불러오기
```

---

### 4. 이슈 템플릿
```
## 기능 요청 사항

<!-- 어떤 기능을 추가하거나 개선하고 싶은지 설명해주세요. -->

## 해결 방법

<!-- 이 기능을 어떻게 구현할지에 대한 간단한 설명을 적어주세요. -->

## 대안

<!-- 이 기능의 대체 방안이 있으면 알려주세요. -->

## 추가 정보

<!-- 기능 요청과 관련하여 추가적으로 설명할 내용이 있으면 적어주세요. -->
```