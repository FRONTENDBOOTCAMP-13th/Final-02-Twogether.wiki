# 1. 회원가입
## 1-1. 회원가입(/signup)  
총 3단계로 구성된 회원가입 플로우를 구현하였습니다.
1. **약관 동의(/signup/terms)**
  - 필수 약관 동의 시에만 다음 단계로 진행 가능
2. **정보 입력(/signup/form)**
  - 입력 항목: 이름, 이메일, 비밀번호, 비밀번호 확인, 휴대폰 번호
  - 유효성 검사: `react-hook-form` 사용
    - 유효성 미충족 시, 인풋 아래에 경고 메시지 표시
    - 중복 확인을 하지 않으면 alert 창으로 안내
  - 이메일과 휴대폰 번호는 중복 확인 필수
  - 모든 입력 조건이 충족되면 [회원가입] 버튼 활성화
3. **가입 완료 (/signup/success)**
  - 상단: 인증 메일 발송 안내 + [로그인] 버튼
  - 하단: 인증 메일을 받지 못한 경우 안내 + [이메일 인증 문제 해결하기] 버튼

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/b806c3fc-55a1-4a65-8c34-d7cbd36b83c2" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/dc1209df-e0cc-4ebf-a913-bce0c6b4233a" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/afd59d9a-adfd-42ac-b1a8-9e6609b77d93" />
    </td>
  </tr>
</table>

## 1-2. 이메일 인증
- 회원가입 시, 입력한 이메일로 인증 메일 발송
- 메일 내 [인증 완료] 버튼 클릭 시 `user.extra.emailConfirm`이 true로 변경
- 이메일 인증을 완료해야만 로그인 가능
<table>
  <tr>
    <td>
      <img width="600" alt="image" src="https://github.com/user-attachments/assets/a0beefc3-c5cb-40b0-9666-5fb4e20f6d1a" />
    </td>
  </tr>
</table>

## 1-3. 이메일 재인증 (/resend-verification)
- 이메일 입력 후, 인증 상태에 따라 안내 메시지 제공  

<table>
  <tr>
    <td>
      상태
    </td>
    <td>
      메시지
    </td>
    <td>
      제공 버튼
    </td>
  </tr>
  <tr>
    <td>
      미가입
    </td>
    <td>
      ‘입력하신 이메일로 가입된 계정이 없습니다.’
    </td>
    <td>
      [이메일 찾기], [회원가입]
    </td>
  </tr>
  <tr>
    <td>
      가입 + 인증 완료
    </td>
    <td>
      ‘이미 인증 완료된 이메일입니다.’
    </td>
    <td>
      [로그인]
    </td>
  </tr>
  <tr>
    <td>
      가입 + 인증 미완료
    </td>
    <td>
      인증 메일 재전송, 안내 메시지 표시
    </td>
    <td>
      [로그인]
    </td>
  </tr>
</table>

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/d58156e3-30b3-40b6-9133-78cc2e9e7d97" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/8403cc79-17a4-414c-aa62-8eb02616d5cf" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/9463a5cb-8b88-4148-b7e8-6138fb6ca905" />
    </td>
  </tr>
</table>

# 2. 로그인
## 2-1. 로그인(/login)
- `react-hook-form` 기반의 유효성 검사
- 부가 기능: 비밀번호 보기 toggle, 이메일 저장 기능, 이메일 찾기 링크 제공
- 인증되지 않은 이메일은 로그인 불가 → alert로 안내
- 리다이렉트 접근 시, ‘로그인이 필요한 서비스입니다.’ 메시지 표시 후 로그인 성공 시 원래 페이지로 이동
- 하단에 [회원가입], [이메일 인증 문제 해결하기] 버튼 제공

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/6727381d-a704-4a9f-acb3-d6d5bd512fb3" />
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/8d3dad3e-e1e3-4033-9f97-2b1fabfea172" />
    </td>
  </tr>
</table>

## 2-2. 이메일 찾기 (/find-email)
- 이름 + 휴대폰 번호를 통한 사용자 인증
- 유효성 검사 통과 시 [확인] 버튼 활성화
- 정보가 일치하지 않으면 에러 메시지 제공
- 일치할 경우, 이메일 일부 마스킹된 형태로 제공 (예: ab**@gmail.com)
<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/32c3422e-1285-4bfb-9e14-295620f9038d" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/aecf9284-ffd2-42b0-9d00-e24d8fefe4c8" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/f89bdf94-cc5d-4a1a-a0d4-f6579267a47d" />
    </td>
  </tr>
</table>

# 3. 마이페이지 - 리뷰
## 3-1. 리뷰 작성(/my-page/order-list/[orderId]/[productId]/review-post)
- 마이페이지 주문 내역에서 각 주문 상품별로 [리뷰 작성] 버튼 제공
- 클릭 시 리뷰 작성 페이지로 이동
- 입력 항목:
  - 키 (선택): 초기화 버튼 제공
  - 몸무게 (선택): 초기화 버튼 제공
  - 사이즈 (선택): 초기화 버튼 제공
  - 별점 (필수)
  - 사진 등록 (선택): 최대 5장, 각 1MB 이하, 개별 삭제 가능
  - 상품 후기 (필수): 2자 이상 200자 이하
- 필수 항목 미입력 시 각 필드 아래 경고 메시지 표시
- 제출 시
  - ‘등록중입니다. 잠시만 기다려주세요’ 메시지와 반투명 검정 배경 표시
  - 뒷배경 클릭 및 입력 제한, 스크롤만 가능
- 업로드 완료 후 ‘내가 작성한 리뷰’ 페이지로 자동 이동

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/261e4215-4042-423d-a3c6-d5ecd6c6b435" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/845252f3-9952-488a-b5b7-90c51a031d00" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/54307bac-ff07-4b35-9ed9-05f5f6f505ff" />
    </td>
  </tr>
</table>

## 3-2. 리뷰 조회(/my-page/review)
- 마이페이지 ‘내가 작성한 리뷰’에서 확인 가능
- 상품 상세 페이지 내 리뷰 탭에서도 확인 가능
- 리뷰 목록은 최신순 정렬
- 각 리뷰 카드 상단에 상품 정보 표시 (사진, 상품명, 가격)
  - 상품명 클릭 시 해당 상품 상세 페이지로 이동
- 리뷰 사진 클릭 시 모달로 확대 가능
  - 여러 장일 경우 좌우 버튼으로 순차 조회 가능
- 리뷰 카드 하단에 본인이 작성한 경우에만 ‘수정’, ‘삭제’ 버튼 노출
- 상품 상세 페이지 리뷰 탭에서도 본인 리뷰일 경우 ‘수정’, ‘삭제’ 버튼 제공

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/6751a14c-4077-4b7e-b6a8-78fdd2a28641" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/a86a6536-eabe-4d87-8270-a3dd1a5a27f0" />
    </td>
  </tr>
</table>

## 3-3. 리뷰 수정(/my-page/review/[reviewId]/edit-review)
- 리뷰 목록 내 ‘수정’ 링크 클릭 시 리뷰 작성 페이지로 이동
- 기존 리뷰 데이터가 폼에 채워진 상태로 노출
- 텍스트, 라디오 버튼, 사진 모두 기존 내용 유지
- 수정 완료 후 [수정] 버튼 클릭 시 저장 완료 처리
<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/fcb99691-3a0e-4a8b-aaad-d8b1e65e3b3b" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/35fee1b5-2e44-4189-ae2d-3e8522364d37" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/d8610238-eda0-4ca3-bbc9-37291284c845" />
    </td>
  </tr>
</table>

## 3-4. 리뷰 삭제
- 리뷰 목록 내 ‘삭제’ 버튼 클릭 시 ‘작성하신 리뷰를 삭제하시겠습니까?’ 확인 alert 표시
- [확인] 클릭 시 삭제 처리 완료

# 4. 마이페이지 - 개인 정보 수정
## 4-1. 개인 정보 수정 (/my-page/edit-profile)
총 3단계로 구성된 개인 정보 수정 플로우를 구현하였습니다.
1. **본인 인증(/edit-profile/verify)**
- 이메일 입력 후, [이메일 전송] 버튼 클릭 시 인증 메일 발송 (6자리 숫자 코드)
- 현재 로그인된 이메일과 다른 이메일 입력 시 alert 창 표시
- 올바른 이메일 입력 후 [이메일 전송] 클릭 시:
  - 인증 메일 발송 후 버튼 제거, 입력 폼은 비활성화 유지
  - 아래에 인증 번호 입력 필드, [이메일 재전송], [인증] 버튼, 5분 타이머 표시
  - 인증 번호 6자리 입력 시 [인증] 버튼 활성화
  - 인증 성공 시 alert 창 → 다음 단계로 이동
  - 인증 실패 시 실패 안내 및 시도 3회 제한, 초과 시 초기화
  - [이메일 재전송] 클릭 시 UI 초기화됨

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/99576007-e95c-4a11-b991-755faa465ccd" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/a8632c48-75af-41db-a034-eb5c7466472e" />
    </td>
    <td>
      <img width="600" alt="image" src="https://github.com/user-attachments/assets/302d1a7a-6e8d-4848-9ff2-81ba4f3bdaee" />
    </td>
  </tr>
</table>

2. **정보 수정(/edit-profile/form)**
- 입력 항목: 이름, 휴대폰 번호
- 기존 정보가 입력된 상태로 제공
- 각 입력 우측에 리셋 버튼 → 클릭 시 수정 내용 제거, 기존 정보로 초기화
- [비밀번호 변경하기] 체크박스 제공
  - 체크 시 비밀번호 / 비밀번호 확인 인풋 노출
  - 체크 해제 시 해당 인풋 제거
- 유효성 검사:
  - 회원가입과 동일한 조건 적용
  - 휴대폰 번호는 실시간 중복 검사 수행 (유효성 통과 후에만 검사)
- 모든 조건 충족 시 [완료] 버튼 활성화 → 다음 단계로 이동
3. **수정 완료 (/edit-profile/success)**
- '개인 정보 수정이 완료되었습니다.' 메시지 제공
- 하단에 [MY PAGE], [HOME] 버튼 제공

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/fbae9884-c3eb-4806-8793-5980fcb2ca32" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/d1d6e97f-4767-484a-810d-a05cce9f024d" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/8b4d92df-c315-4ed2-b238-fc79865e8257" />
    </td>
  </tr>
</table>

## 4-2. 프로필 사진 변경(/my-page)
- 마이페이지 상단에 프로필 사진 + 사용자 이름 출력
- 프로필 사진 클릭 시 모달 창 노출:
  - [기본 이미지] 버튼 → 프로필 이미지를 기본값으로 초기화
  - [사진 선택] 버튼 → 새 이미지 업로드
- 업로드 중에는 사진 영역에 로딩 GIF 표시
- 업로드 후 즉시 반영되어 적용됨

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/6f94efec-798e-4aab-a1aa-d2bb4b71d791" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/5e63f704-b359-4aaa-adba-42cc296f1c5b" /><br/>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/d6876e92-a3ab-48fd-8d09-7dc2ed947aea" />
    </td>
  </tr>
</table>

# 5. 상품 검색
- 검색 기준: 상품명, 상품 설명에 포함된 단어
- 검색 바 아래에 최근 검색어 최대 5개까지 최신순으로 저장
  - 기존 검색어 재검색 시 → 목록에서 앞으로 이동
- 검색 결과:
  - ‘검색어’ 검색 결과 00(개) 표시
  - 로딩 중에는 → ‘검색 중입니다.’ 표시
  - 결과 없을 경우 → ‘검색 결과가 없습니다.’ 표시
  - 결과 있을 경우 → 검색된 상품 목록 출력

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/e2ca60f7-4916-4597-b751-748de515a88b" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/1e661aa7-b48a-42c3-8d58-31dc8eb6df24" />
    </td>
  </tr>
</table>

# 기타

## 공통 컴포넌트
- 레이아웃 컴포넌트(/components/layout)
  - Header, SubHeader, Footer, Navigation 
- 공통 컴포넌트(/components/common)
  - Button, LinkButton, Input, CheckBox, DropDown, Dialog, SubDialog

# 담당자
유시원 [@SiwonYoo](https://github.com/SiwonYoo)