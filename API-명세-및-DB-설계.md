## 🧩 ERD (Entity Relationship Diagram)
<img width="1000" height="800" alt="erd" src="https://github.com/user-attachments/assets/a5985829-f9ac-4ba7-92b9-68ae9378f696" />

## 📃 Table
### 🧑 user

| col           | type     | desc               |
| ------------- | -------- | ------------------ |
| id            | uuid     | PK                 |
| role          | enum     | admin/host/participant |
| name      | string   | 사용자 이름        |
| email         | string   | 이메일             |
| phone         | varchar  | 전화번호           |
| image | string   | 프로필 이미지 URL |
| created_at    | timestamp| 생성일             |
| updated_at    | timestamp| 수정일             |

---

### 🎫 events (이벤트 게시글)

| col                | type        | desc                       |
| ------------------ | ----------- | -------------------------- |
| id                 | uuid        | PK                         |
| host_id            | uuid        | FK(user.id)                |
| email              | text        | 주최자 연락 이메일           |
| thumbnail          | string      | 썸네일 이미지              |
| title              | string      | 제목                       |
| description        | text        | 내용                       |
| address            | text        | 지역                       |
| event_status       | enum        | upcoming / ongoing / ended |
| participation_mode | enum        | auto / manual              |
| capacity           | int4        | 수용인원                    |
| external_link      | text        | 외부 신청 링크             |
| host_name          | text        | 주최자 이름                |
| extra_info         | text        | 기타 안내 사항             |
| event_start        | timestamp   | 이벤트 시작일              |
| event_end          | timestamp   | 이벤트 종료일              |
| created_at         | timestamp   | 생성일                     |
| updated_at         | timestamp   | 수정일                     |

---

### 📍 tag

| col                | type        | desc                       |
| ------------------ | ----------- | -------------------------- |
| id                 | uuid        | PK                         |
| name               | text        |                 |
| created_at         | timestamp   | 생성일                     |
| updated_at         | timestamp   | 수정일                     |

---

### 🧾 participation_mode (enum)

| index | enum  | desc     |
| ----- | ----- | -------- |
| 1     | auto  | 기본값   |
| 2     | manual| 수동 승인 |

---

### ⭐ event_save (관심 등록)

| col        | type     | desc       |
| ---------- | -------- | ---------- |
| id         | uuid     | PK         |
| user_id    | uuid     | FK         |
| event_id   | uuid     | FK         |
| created_at | timestamp| 생성일     |

---

### 👁️ event_view_counts
| col        | type     | desc       |
| ---------- | -------- | ---------- |
| id         | uuid     | PK         |
| event_id   | uuid     | FK         |
| view_count | int4     | 조회수         |
| last_updated | timestamp| 마지막 업데이트 일시 |

---
### 👥 event_participants (이벤트 신청자)

| col               | type                | desc           |
| ----------------- | ------------------- | -------------- |
| id                | uuid                | PK             |
| user_id           | uuid                | FK             |
| event_id          | uuid                | FK             |
| participant_status| participant_status  | 신청자 상태    |
| created_at        | timestamp           | 생성일         |
| tickets           | int4                | 신청티켓수      |

---

### 🏷️ participant_status (enum)

| index | enum     |
| ----- | -------- |
| 1     | pending  |
| 2     | approved |
| 3     | rejected |
| 4     | canceled |

---

## 📑 API 명세

### 👤 User

| 구분                | Method  | 도메인 | Endpoint              | Description                           |
| ------------------- | ------- | ------ | --------------------- | ------------------------------------- |
| 전체 유저 조회       | `GET`   | User   | `/users`              | 전체 유저 목록 반환                    |
| 특정 유저 조회       | `GET`   | User   | `/users/[userId]`     | ID 기준 유저 정보 반환                 |
| 유저 정보 수정       | `POST`  | User   | `/users/[userId]`     | 이름, 전화번호, 이메일 등 수정 가능    |
| 유저 삭제            | `DELETE`| User   | `/users/[userId]`     | 유저 삭제                              |

---

### 📅 Event

| 구분                | Method  | 도메인 | Endpoint                   | Description           |
| ------------------- | ------- | ------ | -------------------------- | --------------------- |
| 개별 이벤트 조회     | `GET`   | Event  | `/events/[eventId]`        | ID 기준 이벤트 상세 조회 |
| 전체 이벤트 조회     | `GET`   | Event  | `/events`                  | 전체 이벤트 목록 조회     |

---

### 🧑‍💼 Host

