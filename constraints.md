# 인덱스와 제약 조건

PostgreSQL 16의 인덱스와 제약 조건을 정리했습니다. 개발 DB와 운영 DB에는 아직 0014, 0015, 0016을 적용하지 않았습니다. 운영 DB 실측값은 포함하지 않습니다. [ERD와 해석](erd.md)에서 전체 관계를 확인하세요.

## users

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| users_pkey | PK | id | — |
| users_role_check | CHECK | role | 0005 |
| users_session_version_check | CHECK | session_version | 0004 |

## auth_providers

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| auth_providers_pkey | PK | key | 0005 |
| auth_providers_name_key | UNIQUE | name | 0005 |
| auth_providers_key_check | CHECK | key | 0005 |
| auth_providers_position_check | CHECK | position | 0005 |

## auth_identities

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| auth_identities_pkey | PK | id | — |
| auth_identities_user_id_fkey | FK | user_id → users.id | ON DELETE CASCADE |
| auth_identities_provider_subject_key | UNIQUE ① | provider, subject | 한 제공자 계정은 한 회원에게만 |
| auth_identities_user_id_provider_key | UNIQUE ② | user_id, provider | 한 회원은 제공자마다 하나(0004, 0005에서 이름 변경) |
| auth_identities_provider_fkey | FK | provider → auth_providers.key | ON DELETE RESTRICT (0005, 검사 조건 대신) |
| auth_identities_password_hash_check | CHECK | provider, password_hash | password면 해시 필수(0005에서 이름 변경) |
| auth_identities_subject_check | CHECK | subject | 0004 |
| auth_identities_user_idx | INDEX | user_id | UNIQUE ②와 겹침 |

## refresh_tokens

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| refresh_tokens_pkey | PK | id | — |
| refresh_tokens_user_id_fkey | FK | user_id → users.id | ON DELETE CASCADE |
| refresh_tokens_token_hash_key | UNIQUE | token_hash | — |
| refresh_tokens_expires_at_check | CHECK | expires_at, created_at | 0004 (0005에서 이름 변경) |
| refresh_tokens_family_idx | INDEX | family_id | — |
| refresh_tokens_user_idx | INDEX | user_id | — |

## user_agreements

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| user_agreements_pkey | PK | id | — |
| user_agreements_user_id_fkey | FK | user_id → users.id | ON DELETE CASCADE |
| user_agreements_user_id_kind_version_key | UNIQUE | user_id, kind, version | 재동의는 행 추가 |
| user_agreements_kind_version_fkey | FK | kind, version → agreement_documents | ON DELETE RESTRICT (0005, 검사 조건 대신) |

## agreement_documents

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| agreement_documents_pkey | PK | kind, version | 0005 |
| agreement_documents_kind_check | CHECK | kind | 0005 |

## user_settings

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| user_settings_pkey | PK | user_id | — |
| user_settings_user_id_fkey | FK | user_id → users.id | ON DELETE CASCADE |
| user_settings_rest_seconds_check | CHECK | rest_seconds | — |
| user_settings_voice_mode_check | CHECK | voice_mode | — |
| user_settings_weight_unit_check | CHECK | weight_unit | — |

0006에서 만든 키, 몸무게, 출생 연도 검사는 0010에서 열과 함께 profiles로 옮깁니다.

## routines

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| routines_pkey | PK | id | — |
| routines_user_id_fkey | FK | user_id → users.id | ON DELETE CASCADE |
| routines_user_id_name_key | UNIQUE | user_id, name | 같은 이름 금지 |
| routines_name_check | CHECK | name | 0004 (0005에서 이름 변경) |
| routines_position_check | CHECK | position | 0004 |
| routines_user_order_idx | INDEX | user_id, position | 목록 조회 |
| (API만) | API 검사 | — | 회원당 루틴 최대 50개 |

## routine_items

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| routine_items_pkey | PK | id | — |
| routine_items_routine_id_fkey | FK | routine_id → routines.id | ON DELETE CASCADE |
| routine_items_exercise_key_fkey | FK | exercise_key → exercises.key | ON DELETE RESTRICT |
| routine_items_routine_id_position_key | UNIQUE | routine_id, position | routine_id 조회 인덱스 역할도 함 |
| routine_items_position_check | CHECK | position | 0004 |
| routine_items_exercise_check | CHECK | exercise | 0004 (0005에서 이름 변경) |
| routine_items_target_sets_check | CHECK | target_sets | — |
| routine_items_target_reps_check | CHECK | target_reps | — |
| routine_items_rest_seconds_check | CHECK | rest_seconds | — |
| routine_items_load_kg_check | CHECK | load_kg | — |
| (API만) | API 검사 | — | 루틴당 종목 1~20개 |

## exercises

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| exercises_pkey | PK | key | — |
| exercises_name_key | UNIQUE | name | — |
| exercises_key_check | CHECK | key | — |
| exercises_position_check | CHECK | position | — |
| exercises_equipment_check | CHECK | equipment | 기구 코드 6개 중에서만(0008) |

## workouts

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| workouts_pkey | PK | id | — |
| workouts_user_id_fkey | FK | user_id → users.id | ON DELETE CASCADE |
| workouts_routine_id_fkey | FK | routine_id → routines.id | ON DELETE SET NULL |
| workouts_exercise_key_fkey | FK | exercise_key → exercises.key | ON DELETE RESTRICT |
| workouts_exercise_check | CHECK | exercise | 0004 (0005에서 이름 변경) |
| workouts_record_mode_check | CHECK | record_mode | album, live 중에서만(0009, 0004의 workouts_source_check를 대체) |
| workouts_target_sets_check | CHECK | target_sets | 0004 |
| workouts_target_reps_check | CHECK | target_reps | 0004 |
| workouts_sets_check | CHECK | sets | 0004 |
| workouts_sets_version_check | CHECK | sets_version | 0005 |
| workouts_user_order_idx | INDEX | user_id, day, created_at, id | 목록과 페이지 커서 |
| workouts_routine_idx | INDEX | routine_id | — |
| workouts_user_exercise_idx | INDEX | user_id, exercise_key | 종목별 조회 |
| workouts_user_updated_idx | INDEX | user_id, updated_at | 바뀐 기록만 받아 오기(0005) |
| workouts_equipment_check | CHECK | equipment | 기구 코드 6개 중에서만(0008) |
| workouts_equipment_idx | INDEX (GIN) | equipment | 기구로 기록 검색(0008) |
| workouts_video_ref_check | CHECK | video_ref | 비어 있거나 1~20개 배열(0009) |

## security_events

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| security_events_pkey | PK | id | — |
| security_events_user_id_fkey | FK | user_id → users.id | ON DELETE SET NULL |
| security_events_event_check | CHECK | event | — |
| security_events_severity_check | CHECK | severity | — |
| security_events_username_tag_check | CHECK | username_tag | — |
| security_events_provider_fkey | FK | provider → auth_providers.key | ON DELETE RESTRICT (0005, 검사 조건 대신) |
| security_events_user_idx | INDEX | user_id, occurred_at | 회원별 최근 기록 |
| security_events_time_idx | INDEX | occurred_at | 보관 기간 정리 |

## login_attempts

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| login_attempts_pkey | PK | key_hash | — |
| login_attempts_key_hash_check | CHECK | key_hash | — |
| login_attempts_failures_check | CHECK | failures | — |

## profiles

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| profiles_pkey | PK | user_id | 0008 |
| profiles_user_id_fkey | FK | user_id → users.id | ON DELETE CASCADE |
| profiles_nickname_key | UNIQUE | nickname | 닉네임 중복 금지 |
| profiles_nickname_check | CHECK | nickname | 2~12자 |
| profiles_nickname_required_check | CHECK | ranking_opt_in, nickname | 랭킹에 참여하면 닉네임 필수(0010) |
| profiles_sex_check | CHECK | sex | male, female |
| profiles_height_cm_check | CHECK | height_cm | 100~250(0010, 내 설정에서 이동) |
| profiles_body_weight_kg_check | CHECK | body_weight_kg | 20~300(0010, 내 설정에서 이동) |
| profiles_body_weight_at_check | CHECK | body_weight_kg, body_weight_at | 몸무게와 입력 시각은 함께 비거나 함께 채움(0010, 내 설정에서 이동) |
| profiles_birth_year_check | CHECK | birth_year | 올해 이하인지는 API가 검사(0010, 내 설정에서 이동) |

## lift_entries

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| lift_entries_pkey | PK | id | 0008 |
| lift_entries_user_id_fkey | FK | user_id → profiles.user_id | ON DELETE CASCADE |
| lift_entries_workout_id_fkey | FK | workout_id → workouts.id | ON DELETE SET NULL |
| lift_entries_exercise_key_fkey | FK | exercise_key → exercises.key | ON DELETE RESTRICT |
| lift_entries_load_kg_check | CHECK | load_kg | 0 초과 1000 이하 |
| lift_entries_reps_check | CHECK | reps | 1~100 |
| lift_entries_body_weight_kg_check | CHECK | body_weight_kg | 20~300 |
| lift_entries_weight_class_check | CHECK | weight_class | 1~20자 |
| lift_entries_dots_check | CHECK | dots | 0 이상 |
| lift_entries_status_check | CHECK | status | pending, accepted, review, rejected |
| lift_entries_user_submitted_idx | INDEX | user_id, submitted_at | 내가 낸 기록 |
| lift_entries_ranking_idx | INDEX | exercise_key, weight_class, dots DESC | 순위에 반영된 기록만 담는 부분 인덱스 |
| lift_entries_workout_unique_idx | UNIQUE INDEX | workout_id | 값이 있을 때 같은 운동 기록의 중복 등록 방지(0016) |
| lift_entries_sex_check | CHECK | sex | male, female(0016) |

## entry_reports

| 이름 | 종류 | 컬럼 | 비고 |
| --- | --- | --- | --- |
| entry_reports_pkey | PK | id | 0008 |
| entry_reports_entry_id_fkey | FK | entry_id → lift_entries.id | ON DELETE CASCADE |
| entry_reports_reporter_id_fkey | FK | reporter_id → users.id | ON DELETE SET NULL |
| entry_reports_entry_id_reporter_id_key | UNIQUE | entry_id, reporter_id | 같은 기록은 한 번만 신고 |
| entry_reports_reason_check | CHECK | reason | 1~500자 |
| entry_reports_reporter_idx | INDEX | reporter_id | 회원이 탈퇴할 때 연결을 빨리 비움 |
