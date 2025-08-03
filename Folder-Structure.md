폴더 구조는 다음과 같다.
```
src
├── app
│   ├── (user)
│   │   ├── login
│   │   └── signup
│   │       ├── form
│   │       ├── success
│   │       └── terms
│   ├── brand
│   ├── cart
│   ├── community
│   │   └── [boardType]
│   │       └── [id]
│   ├── like
│   ├── menu
│   ├── my-page
│   │   ├── [boardType]
│   │   │   ├── [id]
│   │   │   │   └── edit
│   │   │   └── new
│   │   ├── edit-profile
│   │   │   ├── form
│   │   │   ├── success
│   │   │   └── verify
│   │   ├── order-list
│   │   │   └── [orderId]
│   │   │       └── [productId]
│   │   │           └── review-post
│   │   └── review
│   │       └── [reviewId]
│   │           └── edit-review
│   ├── order
│   ├── order-complete
│   ├── search
│   └── shop
│       └── [productType]
│           └── [id]
│               └── [qnaId]
│                   └── qna-post
├── assets
├── components
│   ├── cart
│   ├── common
│   ├── layout
│   ├── order
│   ├── order-complete
│   ├── post
│   └── product
├── constants
├── data
│   ├── actions
│   └── functions
├── hooks
├── stores
├── types
└── utils
```

- `components`:
  - **공통 컴포넌트(header, footer 등)** → `src/components`
  - **페이지 전용 컴포넌트** → 해당 페이지 폴더 내에서 관리한다.
  - **특정 영역 전용 컴포넌트**는 하위 폴더로 분리한다.