# 테이블 및 컬럼 정의

PostgreSQL 16의 마이그레이션 0006 기준 초안입니다. 운영 DB 실측값은 포함하지 않습니다. [ERD와 해석](erd.md)에서 전체 관계를 확인하세요.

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
| kind | text | N | — | PK | ^[a-z_]{2,30}$ | 약관 종류(terms, privacy, 이후 body_info, marketing 등) | 0005 |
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
| height_cm | numeric(4,1) | Y | — | — | 100~250 | 키(cm). 공개하지 않음 | 0006 |
| body_weight_kg | numeric(5,2) | Y | — | — | 20~300 | 현재 몸무게(kg). 공개하지 않음 | 0006 |
| body_weight_at | timestamptz | Y | — | — | 몸무게와 함께 비거나 채워짐 | 몸무게를 마지막으로 바꾼 시각. 서버가 정하고, 다른 설정만 바꾸면 그대로 둠 | 0006 |
| birth_year | integer | Y | — | — | 1900~2100 | 출생 연도. 올해 이하인지는 API가 검사. 나이는 해마다 바뀌므로 저장하지 않고 화면에서 계산 | 0006 |
| updated_at | timestamptz | N | now() | — | — | 휴대폰에서 바꾼 시각. 더 나중 값만 반영 | 0003 |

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
| target_reps | integer | N | — | — | 1~100 | 목표 반복 | 0003 |
| rest_seconds | integer | Y | — | — | 0~600 | 비면 내 설정의 휴식 | 0003 |
| load_kg | numeric(6,2) | Y | — | — | 0~1000 | 비면 지난 기록 무게 | 0003 |

## exercises

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| key | text | N | — | PK | ^[a-z_]{2,30}$ | 종목 코드 | 0004 |
| name | text | N | — | UK | — | 대표 이름 | 0004 |
| position | integer | N | — | — | 0 이상 | 목록 순서 | 0004 |
| active | boolean | N | TRUE | — | — | 거짓이면 새 운동 목록에서 숨김. 지난 기록은 그대로 | 0005 |
| judges_form | boolean | N | FALSE | — | — | 자세까지 판단하는 종목인지. 지금은 squat만 참 | 0005 |

## workouts

| 컬럼 | 타입 | NULL | 기본값 | 키 | DB 값 검사 | 설명 | 추가 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| id | uuid | N | gen_random_uuid() | PK | — | 앱이 정한 값 허용 | 0001 |
| user_id | uuid | N | — | FK users.id (CASCADE) | — | — | 0001 |
| routine_id | uuid | Y | — | FK routines.id (SET NULL) | — | 루틴으로 한 운동일 때 | 0003 |
| exercise_key | text | N | — | FK exercises.key (RESTRICT) | — | 종목 코드 | 0004 |
| day | date | N | — | — | — | 사용자 현지 운동 날짜 | 0001 |
| exercise | text | N | — | — | 1~40자 | 화면에 보일 종목 이름 | 0001 (검사 0004) |
| source | text | N | — | — | 영상 분석, 실시간 코칭 | 기록 출처 | 0001 (검사 0004) |
| target_sets | integer | Y | — | — | 1~20 | 목표 세트 | 0001 (검사 0004) |
| target_reps | integer | Y | — | — | 1~100 | 목표 반복 | 0001 (검사 0004) |
| sets | jsonb | N | — | — | 배열, 1~20개 | 세트 목록. 안쪽 형식은 API가 검사(database.md 3장) | 0001 (검사 0004) |
| sets_version | integer | N | 1 | — | 1 이상 | sets 형식 번호. 지금은 1 | 0005 |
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
