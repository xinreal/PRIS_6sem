# UML-диаграмма последовательности прохода

[← Вернуться в мастер-документ](../README.md)

```mermaid
sequenceDiagram
    autonumber
    actor Employee as Сотрудник
    participant Camera as Камера
    participant Edge as Edge ML
    participant Gallery as Локальная галерея
    participant Policy as Сервис политик
    participant ACS as СКУД
    participant Guard as Дежурный
    participant Audit as Аудит

    Employee->>Camera: Подходит и смотрит в камеру
    Camera->>Edge: Кадр / короткая последовательность
    Edge->>Edge: Контроль качества

    alt Кадр непригоден
        Edge-->>Employee: Просьба повторить съемку
        Edge->>Audit: reason=LOW_QUALITY
    else Кадр пригоден
        Edge->>Edge: PAD
        alt Обнаружена возможная атака
            Edge->>Guard: Security alert
            Edge->>Audit: decision=DENY, reason=PAD_FAIL
        else PAD пройден
            Edge->>Edge: Детекция, выравнивание, эмбеддинг
            Edge->>Gallery: Поиск Top-k
            Gallery-->>Edge: Кандидаты и similarity score

            alt Нет кандидата выше порога
                Edge->>Guard: Ручная проверка
                Edge->>Audit: decision=REVIEW, reason=NO_MATCH
            else Кандидат принят
                Edge->>Policy: employee_id, checkpoint_id, model_version
                Policy->>Policy: Проверить статус, зону и расписание

                alt Доступ разрешен
                    Policy->>ACS: Команда открыть
                    ACS-->>Employee: Турникет открыт
                    Policy->>Audit: decision=ALLOW
                else Доступ запрещен
                    Policy->>Guard: Причина отказа
                    Policy->>Audit: decision=DENY, reason=POLICY
                end
            end
        end
    end
```

## Важные особенности

- исходный кадр не передается в сервис политик;
- версия модели и конфигурации записывается вместе с решением;
- при неопределенности нет автоматического допуска;
- дежурный получает конкретную причину;
- аудит выполняется для разрешения, отказа и ручной проверки.
