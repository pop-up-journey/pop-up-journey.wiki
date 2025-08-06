## 3. 🧭 유저 플로우 및 UI 구성 

### 🔸 유저 플로우
<img width="800" height="500" alt="성유정_userflow" src="https://github.com/user-attachments/assets/502f05d4-aad1-432d-86e0-6698bea92937" />

- **비로그인 유저**
  - 메인 페이지 → 이벤트 목록 탐색 → 관심 등록 클릭 → 로그인 모달 유도
- **로그인 유저**
  - 이벤트 탐색 → 상세 페이지 → 신청 / 관심 등록
  - 마이페이지(프로필)에서 참여한 팝업 / 등록한 팝업 관리
- **공통 플로우**
  - 검색 + 태그 필터링 → 이벤트 상세 → 신청 또는 저장

<img width="800" height="500" alt="성유정_userflow (1)" src="https://github.com/user-attachments/assets/773192a5-f771-464e-a4a9-1d04a9fcd4ca" />

- **호스트 유저**
   - 이벤트 등록 -> 등록이벤트 조회 / 참여자 확인


### 🔸 주요 페이지 흐름

| 경로 | 설명 |
|------|------|
| `/` | 메인 페이지: 추천 이벤트, 최신 팝업, 필터 및 검색 UI 제공 |
| `/add-info` | 최초 로그인 시 사용자 정보 추가 입력 |
| `/api` | 서버 API 핸들러 |
| `/auth/required` | 인증 필요 시 리다이렉트용 안내 페이지 |
| `/host-center` | 호스트 전용 등록 팝업 관리 페이지 |
| `/popup/[id]` | 팝업 상세 페이지 |
| `/popup/search` | 전체 팝업 조회 페이지 |
| `/profile` | 유저 프로필: 내가 참여한 팝업 |
| `/register` | 팝업 등록 페이지 |
| `/participate` | 팝업 참여 신청 페이지 |
| `/swagger` | Swagger 문서 페이지 |

### 🔸 UI 디자인 결정 히스토리

- **필터 UI**
  - 버튼형 UI 선택 → 체크박스보다 빠른 조작 가능
- **카드형 목록**
  - 사용자에게 익숙한 콘텐츠 소비 방식 적용 (썸네일 중심 UI)
- **로그인 유도 플로우**
  - 비로그인 상태에서 특정 버튼 클릭 시 SignInModal로 전환
  - 기존 모달을 context provider로 변경하여 전역 상태에서도 활용 가능하도록 개선
- **반응형 레이아웃**
  - 모바일 최적화를 고려하여 Tailwind 기반의 반응형 대응

### 🖼️ 와이어프레임

- [와이어프레임 Figma 링크](https://www.figma.com/design/46w3wjH6BU5Ee02lvbmB51/%EC%84%B1%EC%9C%A0%EC%A0%95_%ED%99%94%EB%A9%B4%EC%9E%91%EC%97%85?node-id=0-1&t=mjof1hUN9TaMYcEZ-1)

---

```tip
앞으로 추가될 신규 기능(예: 마이페이지 개선, 알림 기능 등)에 따라 사용자 플로우와 UI는 유연하게 변경될 수 있음.
```
