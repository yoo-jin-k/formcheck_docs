# 테이블 및 컬럼 정의

PostgreSQL 16의 저장 구조와 종목 데이터 변경안까지 정리했습니다. 0014는 자세 안내 값을 바꾸고, 0015는 반복 운동 8종을 추가합니다. 0016은 랭킹 공개 동의 약관을 추가하고, 기록을 제출할 당시의 성별을 저장하며, 같은 운동을 랭킹에 중복 등록하지 못하게 합니다. 세 변경 모두 개발 DB와 운영 DB에 아직 적용하지 않았습니다. 운영 DB 실측값은 포함하지 않습니다. [ERD와 해석](erd.md)에서 전체 관계를 확인하세요.

운동한 날은 사용자의 현지 날짜인 `workouts.day`에 기록합니다. 생성과 변경 시각은 시간대를 포함한 `timestamptz`로 저장합니다. 예를 들어 밤늦게 운동하고 다음 날 전송해도 달력에는 운동한 날이 표시되어야 합니다. `user_settings.updated_at`은 휴대폰에서 설정을 바꾼 시각입니다.

## users

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | 회원 ID | 0001 |
| role | text | N | 'user' | — | user, admin | 권한. 가입으로는 admin이 될 수 없음(운영은 DB에서 직접 변경) | 0005 |
| session_version | integer | N | 0 | — | 0 이상 | 접근 토큰에 넣고 요청마다 비교. 비밀번호 변경, 다른 기기 로그아웃, 토큰 재사용 감지 때 1 올림 | 0004 |
| created_at | timestamptz | N | now() | — | — | 가입 시각 | 0001 |

## auth_providers

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| key | text | N | — | PK | ^[a-z_]{2,20}$ | 로그인 수단 코드 | 0005 |
| name | text | N | — | UK | — | 화면에 보일 이름 | 0005 |
| enabled | boolean | N | TRUE | — | — | 새 로그인과 연결에 쓸 수 있는지. 아이디 로그인은 이 값으로 막지 않음 | 0005 |
| position | integer | N | — | — | 0 이상 | 로그인 화면 순서 | 0005 |

## auth_identities

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | — | 0001 |
| user_id | uuid | N | — | FK users.id (CASCADE), UK② | — | — | 0001 |
| provider | text | N | — | FK auth_providers.key (RESTRICT), UK① UK② | — | 로그인 수단 | 0001 (FK 0005) |
| subject | text | N | — | UK① | password면 ^[a-z0-9_]{4,20}$, 그 외 1~255자 | 소문자 아이디 또는 제공자의 사용자 번호 | 0001 (검사 0004) |
| password_hash | text | Y | — | — | provider가 password면 필수 | 비밀번호 해시 | 0001 |
| created_at | timestamptz | N | now() | — | — | 연결 시각 | 0001 |
| last_used_at | timestamptz | Y | — | — | — | 이 수단으로 마지막 로그인한 시각 | 0004 |

## refresh_tokens

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | — | 0001 |
| user_id | uuid | N | — | FK users.id (CASCADE) | — | — | 0001 |
| family_id | uuid | N | — | — | — | 한 번의 로그인에서 이어진 토큰 묶음. 재사용 감지 시 묶음 전체 폐기 | 0001 |
| token_hash | bytea | N | — | UK | — | 토큰 원문의 SHA-256 | 0001 |
| expires_at | timestamptz | N | — | — | created_at보다 뒤 | 만료 시각(발급 후 30일) | 0001 (검사 0004) |
| revoked_at | timestamptz | Y | — | — | — | 교체, 폐기 시각 | 0001 |
| created_at | timestamptz | N | now() | — | — | 발급 시각 | 0001 |

## user_agreements

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | — | 0002 |
| user_id | uuid | N | — | FK users.id (CASCADE), UK | — | — | 0002 |
| kind | text | N | — | FK agreement_documents (kind, version) (RESTRICT), UK | — | 약관 종류 | 0002 (FK 0005) |
| version | date | N | — | FK agreement_documents (kind, version), UK | — | 동의 화면에 보여 준 약관 판(시행일) | 0002 (FK 0005) |
| agreed_at | timestamptz | N | now() | — | — | 동의 시각(서버) | 0002 |

## agreement_documents

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| kind | text | N | — | PK | ^[a-z_]{2,30}$ | 약관 종류(terms, privacy, ranking 등) | 0005 |
| version | date | N | — | PK | — | 판(시행일 기준 날짜) | 0005 |
| required | boolean | N | — | — | — | 가입에 꼭 필요한 동의인지 | 0005 |
| effective_at | date | N | — | — | — | 시행일. 오늘 이전에 시행된 판 중 가장 최근 판이 지금 판 | 0005 |

## user_settings

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| user_id | uuid | N | — | PK, FK users.id (CASCADE) | — | 회원당 1행 | 0003 |
| rest_seconds | integer | Y | — | — | 0~600 | 기본 휴식(초). 비면 앱 기본값 | 0003 |
| voice_mode | text | Y | — | — | off, count, full | 음성 안내. 비면 앱 기본값 | 0003 |
| weight_unit | text | N | 'kg' | — | kg, lb | 화면에 무게를 보여 줄 단위. 저장값은 항상 kg이고 lb 표시는 다음 단계에서 지원 | 0003 |
| updated_at | timestamptz | N | now() | — | — | 휴대폰에서 바꾼 시각. 더 나중 값만 반영 | 0003 |

내 설정에는 앱 설정만 둡니다. 0006에서 이 테이블에 넣었던 키, 몸무게, 출생 연도는 0010에서 [프로필](#profiles)로 옮깁니다.

## routines

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | 앱이 정한 값 허용 | 0003 |
| user_id | uuid | N | — | FK users.id (CASCADE), UK | — | — | 0003 |
| name | text | N | — | UK | 1~40자 | 루틴 이름 | 0003 (검사 0004) |
| position | integer | N | — | — | 0 이상 | 목록 순서. 작을수록 위 | 0003 (검사 0004) |
| created_at | timestamptz | N | now() | — | — | — | 0003 |
| updated_at | timestamptz | N | now() | — | — | 고칠 때 API가 갱신 | 0003 |

## routine_items

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | — | 0003 |
| routine_id | uuid | N | — | FK routines.id (CASCADE), UK | — | — | 0003 |
| position | integer | N | — | UK | 0 이상 | 루틴 안 순서(0부터) | 0003 (검사 0004) |
| exercise_key | text | N | — | FK exercises.key (RESTRICT) | — | 종목 코드 | 0004 |
| exercise | text | N | — | — | 1~40자 | 화면에 보일 종목 이름 | 0003 (검사 0004) |
| target_sets | integer | N | — | — | 1~20 | 목표 세트 | 0003 |
| target_reps | integer | N | — | — | 1~100 | 목표 횟수 또는 버티기 목표 시간(초) | 0003 |
| rest_seconds | integer | Y | — | — | 0~600 | 비면 내 설정의 휴식 | 0003 |
| load_kg | numeric(6,2) | Y | — | — | 0~1000 | 비면 지난 기록 무게 | 0003 |

## exercises

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| key | text | N | — | PK | ^[a-z_]{2,30}$ | 종목 코드 | 0004 |
| name | text | N | — | UK | — | 대표 이름 | 0004 |
| position | integer | N | — | — | 0 이상 | 목록 순서 | 0004 |
| active | boolean | N | TRUE | — | — | 거짓이면 새 운동 목록에서 숨김. 지난 기록은 그대로 | 0005 |
| judges_form | boolean | N | FALSE | — | — | 자세 안내 여부. 변경안에서 스쿼트와 추가 9종에 참으로 설정 | 0005 |
| equipment | text[] | N | '{}' | — | bodyweight, dumbbell, barbell, kettlebell, machine, other 중에서만 | 이 종목을 할 수 있는 기구. "덤벨로 할 수 있는 종목" 검색에 씀 | 0008 |

## workouts

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | 앱이 정한 값 허용 | 0001 |
| user_id | uuid | N | — | FK users.id (CASCADE) | — | — | 0001 |
| routine_id | uuid | Y | — | FK routines.id (SET NULL) | — | 루틴으로 한 운동일 때 | 0003 |
| exercise_key | text | N | — | FK exercises.key (RESTRICT) | — | 종목 코드 | 0004 |
| day | date | N | — | — | — | 사용자 현지 운동 날짜 | 0001 |
| exercise | text | N | — | — | 1~40자 | 화면에 보일 종목 이름 | 0001 (검사 0004) |
| record_mode | text | N | — | — | album, live | 기록을 만든 방식. album은 영상 분석, live는 실시간 코칭. 영상이 있는 곳이 아니라 어떤 화면에서 기록했는지를 뜻함 | 0001 (0009에서 source를 이름 변경하고 코드로 바꿈) |
| target_sets | integer | Y | — | — | 1~20 | 목표 세트 | 0001 (검사 0004) |
| target_reps | integer | Y | — | — | 1~100 | 목표 횟수 또는 버티기 목표 시간(초) | 0001 (검사 0004) |
| sets | jsonb | N | — | — | 배열, 1~20개 | 세트 목록. 버티기 종목은 count에 초 단위로 기록하며 API가 형식을 검사 | 0001 (검사 0004) |
| sets_version | integer | N | 1 | — | 1 이상 | sets 형식 번호. 지금은 1 | 0005 |
| equipment | text[] | N | '{}' | — | exercises.equipment와 같은 6개 코드 중에서만 | 세트에서 실제로 쓴 기구를 중복 없이 모은 검색용 목록. 원본은 세트별 기구이고, 서버가 저장하거나 고칠 때 다시 계산. 예: 1세트 맨몸, 2세트부터 바벨이면 bodyweight, barbell | 0008 |
| video_ref | jsonb | Y | — | — | 비어 있거나 1~20개 배열 | 영상 위치. 영상 파일은 서버에 올리지 않고 휴대폰 사진첩의 영상을 찾기 위한 참조값과 기기, 촬영 시각 같은 단서만 저장. 앱 폴더 경로는 재설치하면 바뀌어 쓰지 않음. 항목 안쪽 형식은 API가 검사 | 0009 |
| created_at | timestamptz | N | now() | — | — | 저장 시각. 가져온 기록은 원래 시각 | 0001 |
| updated_at | timestamptz | N | now() | — | — | 고치거나 지울 때 API가 갱신 | 0001 |
| deleted_at | timestamptz | Y | — | — | — | 지운 시각. 있으면 목록과 조회에서 빠짐. 같은 ID가 다시 오면 410, 30일이 지난 뒤 정리 명령을 실행할 때 삭제 | 0005 |

## security_events

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | bigint | N | IDENTITY (ALWAYS) | PK | — | 자동 증가 | 0004 |
| occurred_at | timestamptz | N | now() | — | — | 일어난 시각 | 0004 |
| event | text | N | — | — | ^[a-z_]{2,40}$ | 사건 이름(login_failed 등, 목록은 api.md) | 0004 |
| severity | text | N | — | — | info, warning | — | 0004 |
| user_id | uuid | Y | — | FK users.id (SET NULL) | — | 알 수 있을 때만 | 0004 |
| username_tag | text | Y | — | — | ^[0-9a-f]{12}$ | 아이디 SHA-256 앞 12자리 | 0004 |
| provider | text | Y | — | FK auth_providers.key (RESTRICT) | — | 로그인 수단 | 0004 (FK 0005) |
| ip | inet | Y | — | — | — | 요청 IP | 0004 |

## login_attempts

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| key_hash | bytea | N | — | PK | 32바이트 | login:아이디 또는 reauth:회원 ID의 HMAC-SHA256 | 0004 |
| failures | integer | N | — | — | 0 이상 | 이어진 실패 수. 5회면 1분 잠금 | 0004 |
| last_attempt_at | timestamptz | N | — | — | — | 마지막으로 센 시도 시각 | 0004 |

## 프로필과 랭킹 테이블

서버는 랭킹 참여 정보를 profiles에서 확인하고, 제출한 기록은 lift_entries에, 신고는 entry_reports에 저장합니다. 0016에서 랭킹 공개 동의 약관을 추가했습니다.

### profiles

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| user_id | uuid | N | — | PK, FK users.id (CASCADE) | — | 회원당 1행. 처음 저장할 때 만듦 | 0008 |
| nickname | text | Y | — | UK | 2~12자, 랭킹 참여 시 필수 | 랭킹에 보일 닉네임. 다른 회원과 겹칠 수 없음 | 0008 (0010에서 NULL 허용) |
| sex | text | Y | — | — | male, female | 성별. 선택 입력 | 0008 |
| height_cm | numeric(4,1) | Y | — | — | 100~250 | 키(cm). 다른 회원에게 공개하지 않음 | 0010 (0006 내 설정에서 이동) |
| body_weight_kg | numeric(5,2) | Y | — | — | 20~300 | 현재 몸무게(kg). 다른 회원에게 공개하지 않음 | 0010 (0006 내 설정에서 이동) |
| body_weight_at | timestamptz | Y | — | — | 몸무게와 함께 비거나 채워짐 | 몸무게를 마지막으로 바꾼 시각. 서버가 정함 | 0010 (0006 내 설정에서 이동) |
| birth_year | integer | Y | — | — | 1900~2100 | 출생 연도. 올해 이하인지는 API가 검사. 나이는 저장하지 않고 화면에서 계산 | 0010 (0006 내 설정에서 이동) |
| ranking_opt_in | boolean | N | FALSE | — | — | 랭킹 참여 여부. 기본은 참여하지 않음 | 0008 |
| updated_at | timestamptz | N | now() | — | — | 프로필을 고친 시각 | 0008 |

일반 프로필에는 닉네임 없이도 신체 정보를 저장할 수 있습니다. [랭킹에 참여](features.md)하려면 닉네임, 성별, 키, 몸무게와 공개 동의가 필요합니다.

### lift_entries

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | 랭킹 기록 ID | 0008 |
| user_id | uuid | N | — | FK profiles.user_id (CASCADE) | — | 프로필이 있는 회원만 기록을 낼 수 있음 | 0008 |
| workout_id | uuid | Y | — | FK workouts.id (SET NULL), UK | — | 같은 운동 기록은 한 번만 등록하며 원본을 삭제하면 연결만 해제 | 0008 (0016에서 고유 인덱스 추가) |
| sex | text | Y | — | — | male, female | 제출 당시 성별 | 0016 |
| exercise_key | text | N | — | FK exercises.key (RESTRICT) | — | 종목 코드 | 0008 |
| load_kg | numeric(6,2) | N | — | — | 0 초과 1000 이하 | 들어 올린 무게(kg) | 0008 |
| reps | integer | N | — | — | 1~100 | 선택한 바벨 세트에서 측정한 반복 횟수 | 0008 |
| body_weight_kg | numeric(5,2) | N | — | — | 20~300 | 제출할 때 회원이 확인한 몸무게(kg) | 0008 |
| weight_class | text | N | — | — | 1~20자 | 제출 당시 성별과 몸무게로 서버가 계산한 체급 | 0008 |
| dots | numeric(7,2) | N | — | — | 0 이상 | 몸무게로 보정한 점수(DOTS) | 0008 |
| status | text | N | 'pending' | — | pending, accepted, review, rejected | 검토 상태 | 0008 |
| submitted_at | timestamptz | N | now() | — | — | 낸 시각 | 0008 |
| reviewed_at | timestamptz | Y | — | — | — | 검토를 마친 시각 | 0008 |

체급과 점수는 낼 때의 몸무게로 계산해 저장합니다. 나중에 몸무게를 바꿔도 지난 순위가 바뀌지 않게 하기 위해서입니다.

### entry_reports

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | 신고 ID | 0008 |
| entry_id | uuid | N | — | FK lift_entries.id (CASCADE), UK | — | 신고한 랭킹 기록 | 0008 |
| reporter_id | uuid | Y | — | FK users.id (SET NULL), UK | — | 신고한 회원. 같은 기록은 한 번만 신고. 탈퇴하면 이 값만 비우고 신고는 남김 | 0008 |
| reason | text | N | — | — | 1~500자 | 신고 사유 | 0008 |
| created_at | timestamptz | N | now() | — | — | 신고 시각 | 0008 |

신고한 회원이 탈퇴해도 신고를 남기는 이유는, 신고가 쌓인 기록을 검토할 근거가 사라지지 않게 하기 위해서입니다.
