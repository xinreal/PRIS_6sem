# UML-диаграмма классов

[← Вернуться в мастер-документ](../README.md)

```mermaid
classDiagram
    class Employee {
        +UUID employeeId
        +String personnelNumber
        +String fullName
        +EmploymentStatus status
        +activate()
        +block()
    }
    class Consent {
        +UUID consentId
        +ConsentStatus status
        +DateTime signedAt
        +DateTime revokedAt
        +revoke()
    }
    class BiometricTemplate {
        +UUID templateId
        +UUID modelVersionId
        +Bytes encryptedEmbedding
        +TemplateStatus status
        +disable()
        +isCompatible(modelVersion)
    }
    class RecognitionAttempt {
        +UUID attemptId
        +DateTime capturedAt
        +float qualityScore
        +float padScore
        +float top1Score
        +float top2Score
        +RecognitionResult result
    }
    class AccessDecision {
        +UUID decisionId
        +DecisionType decision
        +String reasonCode
        +DateTime decidedAt
    }
    class ModelVersion {
        +UUID modelVersionId
        +String name
        +String version
        +String artifactHash
        +ModelStatus status
        +approve()
        +retire()
    }
    class Checkpoint {
        +UUID checkpointId
        +String name
        +String zoneId
    }
    class Device {
        +UUID deviceId
        +String serialNumber
        +DeviceStatus status
        +DateTime lastSeenAt
    }
    class RecognitionService {
        +assessQuality(frame)
        +detectPresentationAttack(frame)
        +buildEmbedding(face)
        +identify(embedding)
    }
    class PolicyService {
        +evaluate(employeeId, checkpointId, time)
    }

    Employee "1" --> "0..*" Consent
    Employee "1" --> "0..*" BiometricTemplate
    Employee "0..1" --> "0..*" RecognitionAttempt : recognized as
    RecognitionAttempt "1" --> "1" AccessDecision
    ModelVersion "1" --> "0..*" BiometricTemplate
    ModelVersion "1" --> "0..*" RecognitionAttempt
    Checkpoint "1" --> "1..*" Device
    Device "1" --> "0..*" RecognitionAttempt
    RecognitionService ..> BiometricTemplate
    RecognitionService ..> RecognitionAttempt
    PolicyService ..> Employee
    PolicyService ..> Checkpoint
    PolicyService ..> AccessDecision
```

`RecognitionService` отвечает за биометрическую оценку. `PolicyService` не анализирует изображение и работает с идентификатором сотрудника, проходной, временем и правилами доступа. Это не позволяет незаметно превратить similarity score в единственное основание для открытия турникета.
