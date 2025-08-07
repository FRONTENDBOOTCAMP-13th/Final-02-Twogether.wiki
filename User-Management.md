작성 중입니다..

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

# 2. 로그인
## 2.1 로그인(/login)
- `react-hook-form` 기반의 유효성 검사
- 부가 기능: 비밀번호 보기 toggle, 이메일 저장 기능, 이메일 찾기 링크 제공
- 인증되지 않은 이메일은 로그인 불가 → alert로 안내
- 리다이렉트 접근 시, ‘로그인이 필요한 서비스입니다.’ 메시지 표시 후 로그인 성공 시 원래 페이지로 이동
- 하단에 [회원가입], [이메일 인증 문제 해결하기] 버튼 제공

<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/0751c1fe-de79-4c0a-a0e1-40993f5c20e4" />    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/8d3dad3e-e1e3-4033-9f97-2b1fabfea172" />
    </td>
  </tr>
</table>

## 2.2 이메일 찾기 (/find-email)
- 이름 + 휴대폰 번호를 통한 사용자 인증
- 유효성 검사 통과 시 [확인] 버튼 활성화
- 정보가 일치하지 않으면 에러 메시지 제공
- 일치할 경우, 이메일 일부 마스킹된 형태로 제공 (예: ab**@gmail.com)
<table>
  <tr>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/c0b37503-7b9a-4c42-a753-5a29bac8437d" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/84acca76-0c63-4abd-a142-dcef0643faaa" />
    </td>
  </tr>
</table>

# 마이페이지 - 리뷰
## 리뷰 작성

## 리뷰 조회

## 리뷰 수정

## 리뷰 삭제


# 4. 마이페이지 - 개인 정보 수정
## 4.1 개인 정보 수정 (/my-page/edit-profile)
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
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/b365f48f-d5db-4f2a-9c21-926e37b3f877" />
    </td>
    <td>
      <img width="300" alt="image" src="https://github.com/user-attachments/assets/864c0fe4-57a7-404c-a465-d428c9de50ce" />
    </td>
    <td>
      <img width="600" alt="image" src="https://github.com/user-attachments/assets/302d1a7a-6e8d-4848-9ff2-81ba4f3bdaee" />
    </td>
  </tr>
</table>





<table>
  <tr>
    <td>
    </td>
  </tr>
</table>

# 