# UML-диаграмма компонентов

[← Вернуться в мастер-документ](../README.md)

```mermaid
flowchart LR
    EMP([Сотрудник])
    GUARD([Дежурный])
    ADMIN([Администратор])
    HR([Кадровая система])
    ACS_EXT([Существующая СКУД])

    subgraph TERMINAL["Компонент: терминал проходной"]
        UI[Интерфейс терминала]
        CAP[Capture Service]
        QUAL[Quality Service]
        PAD[PAD Service]
        FACE[Face Embedding Service]
        SEARCH[Local Search Service]
        AGENT[Sync Agent]
        CTRL[Turnstile Adapter]
    end

    subgraph CORE["Компоненты центрального контура"]
        API[API Gateway]
        ENROLL[Enrollment Service]
        IDENT[Identity Service]
        POLICY[Access Policy Service]
        TEMPLATE[Template Management Service]
        DEVICE[Device Management Service]
        EVENT[Event Collector]
        AUDIT[Audit Service]
        MON[Monitoring Service]
        DEPLOY[Model Deployment Service]
    end

    subgraph STORAGE["Хранилища"]
        DB[(Operational DB)]
        VECTOR[(Authoritative Template Store)]
        OBJECT[(Diagnostic Object Store)]
        REGISTRY[(Model Registry)]
        LOGS[(Audit / Log Store)]
    end

    EMP --> UI
    GUARD --> UI
    ADMIN --> API
    HR --> IDENT
    CAP --> QUAL
    QUAL --> PAD
    PAD --> FACE
    FACE --> SEARCH
    SEARCH --> POLICY
    POLICY --> CTRL
    CTRL --> ACS_EXT
    AGENT <--> TEMPLATE
    API --> ENROLL
    API --> IDENT
    API --> POLICY
    API --> DEVICE
    ENROLL --> TEMPLATE
    IDENT --> DB
    POLICY --> DB
    TEMPLATE --> VECTOR
    EVENT --> AUDIT
    EVENT --> MON
    EVENT --> OBJECT
    AUDIT --> LOGS
    DEPLOY --> REGISTRY
    DEPLOY --> AGENT
```

## Ответственность компонентов

- `Quality Service` не допускает к распознаванию непригодный кадр.
- `PAD Service` блокирует презентационные атаки.
- `Face Embedding Service` строит шаблон запроса.
- `Local Search Service` ищет кандидата по локальной галерее.
- `Access Policy Service` решает, разрешен ли вход найденному сотруднику.
- `Template Management Service` управляет жизненным циклом шаблонов.
- `Model Deployment Service` подписывает, распространяет и откатывает модели.
- `Audit Service` обеспечивает расследование решений.
