# ER-диаграмма структуры данных

[← Вернуться в мастер-документ](../README.md)

```mermaid
erDiagram
    EMPLOYEE ||--o{ CONSENT : gives
    EMPLOYEE ||--o{ ENROLLMENT_SESSION : participates
    ENROLLMENT_SESSION ||--o{ BIOMETRIC_TEMPLATE : produces
    MODEL_VERSION ||--o{ BIOMETRIC_TEMPLATE : creates
    CHECKPOINT ||--o{ DEVICE : contains
    CHECKPOINT ||--o{ RECOGNITION_ATTEMPT : receives
    DEVICE ||--o{ RECOGNITION_ATTEMPT : captures
    MODEL_VERSION ||--o{ RECOGNITION_ATTEMPT : processes
    EMPLOYEE o|--o{ RECOGNITION_ATTEMPT : recognized_as
    RECOGNITION_ATTEMPT ||--|| ACCESS_DECISION : results_in
    ACCESS_POLICY ||--o{ ACCESS_DECISION : evaluates
    EMPLOYEE ||--o{ ACCESS_POLICY : assigned
    RECOGNITION_ATTEMPT ||--o{ SECURITY_EVENT : may_create
    DEVICE ||--o{ SECURITY_EVENT : emits
    EMPLOYEE ||--o{ AUDIT_RECORD : subject_of

    EMPLOYEE {
        uuid employee_id PK
        string personnel_number UK
        string full_name
        string department
        string employment_status
        datetime valid_from
        datetime valid_to
        datetime updated_at
    }
    CONSENT {
        uuid consent_id PK
        uuid employee_id FK
        string legal_basis
        string status
        datetime signed_at
        datetime revoked_at
        string document_reference
    }
    ENROLLMENT_SESSION {
        uuid enrollment_id PK
        uuid employee_id FK
        uuid operator_id
        datetime started_at
        datetime completed_at
        string result
        string workstation_id
    }
    BIOMETRIC_TEMPLATE {
        uuid template_id PK
        uuid enrollment_id FK
        uuid model_version_id FK
        bytes encrypted_embedding
        string encryption_key_id
        string template_status
        datetime created_at
        datetime expires_at
    }
    MODEL_VERSION {
        uuid model_version_id PK
        string model_name
        string model_type
        string version
        string artifact_hash
        string status
        datetime approved_at
    }
    CHECKPOINT {
        uuid checkpoint_id PK
        string name
        string zone_id
        string location
        string status
    }
    DEVICE {
        uuid device_id PK
        uuid checkpoint_id FK
        string device_type
        string serial_number
        string software_version
        string certificate_id
        string status
        datetime last_seen_at
    }
    RECOGNITION_ATTEMPT {
        uuid attempt_id PK
        uuid checkpoint_id FK
        uuid device_id FK
        uuid model_version_id FK
        uuid recognized_employee_id FK
        datetime captured_at
        float quality_score
        float pad_score
        float top1_score
        float top2_score
        string recognition_result
        int processing_ms
    }
    ACCESS_POLICY {
        uuid policy_id PK
        uuid employee_id FK
        string zone_id
        string schedule_id
        string policy_status
        datetime valid_from
        datetime valid_to
    }
    ACCESS_DECISION {
        uuid decision_id PK
        uuid attempt_id FK
        uuid policy_id FK
        string decision
        string reason_code
        string decision_source
        datetime decided_at
    }
    SECURITY_EVENT {
        uuid security_event_id PK
        uuid attempt_id FK
        uuid device_id FK
        string event_type
        string severity
        string status
        datetime created_at
    }
    AUDIT_RECORD {
        uuid audit_id PK
        uuid employee_id FK
        uuid actor_id
        string action
        string object_type
        uuid object_id
        datetime created_at
        string immutable_hash
    }
```

## Принципы хранения

1. Сотрудники и права доступа хранятся отдельно от биометрических шаблонов.
2. `encrypted_embedding` шифруется; ключ не находится в той же базе.
3. Исходные кадры хранятся отдельно только при наличии цели и срока.
4. В попытке сохраняются score и метаданные, но не сам эмбеддинг.
5. Решение связано с версией модели для воспроизводимости.
6. Отзыв основания обработки блокирует шаблоны и запускает удаление.
7. Аудит защищается от незаметного изменения.
