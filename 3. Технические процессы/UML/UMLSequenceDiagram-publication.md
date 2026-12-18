# Подача заявки на модерацию
```plantuml
@startuml

title Подача заявки на модерацию

actor "Пользователь" as User

participant "Веб-приложение" as Web
participant "API Gateway" as Gateway
participant "Сервис модерации" as Moderation
participant "Сервис файлов" as Files
database "MySQL" as DB
participant "Yandex Object Storage" as Storage

User -> Web: Заполнить сведения о месте

loop Заявка не принята и пользователь продолжает заполнение

    loop Есть новые фотографии для загрузки
        User -> Web: Выбрать фотографию
        Web -> Web: Проверить формат и размер

        alt Клиентская валидация пройдена
            Web -> Gateway: Передать фотографию
            Gateway -> Files: Сохранить фотографию
            Files -> Files: Проверить права загрузки,\nфактический формат и размер

            alt Серверная проверка пройдена
                Files -> Storage: Сохранить фотографию
                Storage --> Files: Фотография сохранена

                Files -> DB: Сохранить метаданные файла
                DB --> Files: Метаданные сохранены

                Files --> Gateway: fileID
                Gateway --> Web: fileID
                Web --> User: Фотография загружена
            else Ошибка серверной проверки
                Files --> Gateway: Ошибка проверки файла
                Gateway --> Web: Ошибка проверки файла
                Web --> User: Отобразить ошибку
            end
        else Ошибка клиентской валидации
            Web --> User: Отобразить ошибку
        end
    end

    User -> Web: Отправить заявку
    Web -> Web: Проверить обязательные поля

    alt Клиентская валидация пройдена
        Web -> Gateway: Передать заявку и fileIDs
        Gateway -> Moderation: Отправить на модерацию
        Moderation -> Moderation: Проверить права доступа\nи валидировать данные заявки

        alt Серверная проверка пройдена
            Moderation -> DB: Сохранить заявку\nсо статусом "На модерации"
            DB --> Moderation: applicationID

            Moderation --> Gateway: Заявка принята, applicationID
            Gateway --> Web: Заявка принята, applicationID
            Web --> User: Отобразить результат отправки
        else Ошибки серверной проверки
            Moderation --> Gateway: Ошибки проверки заявки
            Gateway --> Web: Ошибки проверки заявки
            Web --> User: Отобразить ошибки
        end
    else Ошибки клиентской валидации
        Web --> User: Отобразить ошибки
    end

    opt Обнаружены исправимые ошибки
        User -> Web: Исправить сведения\nили состав фотографий
    end

end

@enduml
```

[LINK](//www.plantuml.com/plantuml/png/hLVTQXD15BwVfnXotRw05rAbA0MBIX4HUZDDLed492GhshicgJ_Gua915D6MWW-mgTrsqYRfAvnv8yyvdBgxdMnOKlTYkvcPxzjplZdds-bADpITyEsRXb9XFMm46evW2gSGkqyGQpZ7XmXEu0AiXWcDZ7awSJiuyn6i-wAKgOQjZgumyjBj8sYAaDZr8Q7V5Msw-batw2ZLndVLg_MsQOQu_W3dXyjmXLmMBX5qXWCJV4uOyZpOoWFkFLdJ3qqOl3FRl42URx0USt0d65hFYnOi0zTRjQ1ZmdghEGVhTY664STrmgW7zKRGLJKJcYtJ3NHbVNlZwIEUMRsVvtbXchNWlNwyzJgeXde3rJ6l0bufpqgH7dhvBYLvHyCtVDKLgKVfkxxRrww7OIGKEmz56gQKJU9w9AjIZLQhpJZPdfYs9z4YviH5k0p7B8xCtXLUokhWD2eV8tUVDZoDH3P3AOqNln2-qli9F24sjmS9wJH5qYdyOPLtIMMDj9SkOZeQTmDymXfIMgvy-WT8D6GqSlk4L6I28q2AE-8CK2TAEiNkm9YeA7jYm5UFQOdwHs8QeOOVcAEb717O8mKfNXI8Xq-bkgDhcKQo5R6GvAAHGgI8E1RSjpAvq2LGOk7wGevZX7oWvIH_EHQ6PZbyPJYFc1BqTcLfiyd5Ve7liDZt2UjXOLHEpbHIQH--erIfUZn46XVAwQSYhRAO87G9WLxEwFBRmqNOQYc_15KO5RRwp81OaZuEdFBWH3f37CJB4cboOVtqqLvORgymh6m9liIXjLLUERFEf7cArk4Shw46BT0hKpvdCpOnQA0vmg7x31Q6lEUkbwqBslsRTM7BP9Rbz0WAnVPpNvZ9K-UGjHbALqWbJA-vtI2lIxEcYZN2MzwEK2NFZbYdsqV3aSXVvRinyOXP24jw342M4YxCOKICag-DrBHyZ2AbRc_39IpO2rw3bSBlAj-1C-U2MJ8K7e24A0FtoERwCT9D-RiwG7tYpIROh09Me99DrYAonpEb_fiL-xduhkT9kzaamzAK1uSwe9ymrXNu1V6iWvZo_32lcMct6_Kg_q2VAWmki_Vvyr3-ABHqWs-EFopCKw8VkJBFtO1wmh5GrA9IQBAHHIPXonXfEPqof1v3hghcwrIUPt7V0klxbYTCQVTSF8BKBLlj424mf9v9lu9kJoEobre6ZAb7VHxVSB-di8BJFta2fK8JR1MqTjR9UvI6ohSLlEC_Tty1)

![umlsequence-submitapplication.png](images/umlsequence-submitapplication.png)

# Рассмотрение заявки и публикация места
```plantuml
@startuml

title Рассмотрение заявки и публикация места

actor "Модератор" as Moderator

participant "Веб-приложение" as Web
participant "API Gateway" as Gateway
participant "Сервис модерации" as Moderation
participant "Сервис каталога" as Catalog
participant "Сервис файлов" as Files
database "MySQL" as DB
participant "Yandex Object Storage" as Storage

Moderator -> Web: Запросить очередь заявок
Web -> Gateway: Получить очередь заявок
Gateway -> Moderation: Получить заявки на модерации
Moderation -> Moderation: Проверить полномочия модератора

break Недостаточно полномочий
    Moderation --> Gateway: Доступ запрещён
    Gateway --> Web: Доступ запрещён
    Web --> Moderator: Отобразить ошибку
end

Moderation -> DB: Прочитать заявки со статусом "На модерации"
DB --> Moderation: Список заявок
Moderation --> Gateway: Список заявок
Gateway --> Web: Список заявок
Web --> Moderator: Отобразить очередь заявок

Moderator -> Web: Открыть заявку
Web -> Gateway: Получить заявку по applicationID
Gateway -> Moderation: Получить сведения о заявке
Moderation -> DB: Прочитать заявку по applicationID
DB --> Moderation: Данные заявки
Moderation -> Moderation: Проверить полномочия\nи доступность заявки

break Заявка недоступна
    Moderation --> Gateway: Заявка недоступна
    Gateway --> Web: Заявка недоступна
    Web --> Moderator: Отобразить ошибку
end

Moderation --> Gateway: Данные заявки и fileIDs
Gateway --> Web: Данные заявки и fileIDs

loop Для каждого fileID
    Web -> Gateway: Получить фотографию
    Gateway -> Files: Получить фотографию по fileID
    Files -> Files: Проверить права доступа
    Files -> DB: Получить метаданные файла
    DB --> Files: Метаданные файла
    Files -> Storage: Получить фотографию
    Storage --> Files: Фотография
    Files --> Gateway: Фотография
    Gateway --> Web: Фотография
end

Web --> Moderator: Отобразить заявку и фотографии

Moderator -> Web: Найти возможные дубликаты
Web -> Gateway: Запросить похожие места
Gateway -> Catalog: Найти похожие места
Catalog -> DB: Найти опубликованные места
DB --> Catalog: Результаты поиска
Catalog --> Gateway: Результаты поиска
Gateway --> Web: Результаты поиска
Web --> Moderator: Отобразить найденные места

Moderator -> Web: Выбрать решение

opt Возврат на доработку или отклонение
    Moderator -> Web: Указать комментарий
end

Moderator -> Web: Подтвердить решение
Web -> Gateway: Передать applicationID,\nрешение и комментарий
Gateway -> Moderation: Обработать решение

Moderation -> DB: Получить актуальный статус заявки
DB --> Moderation: Статус заявки
Moderation -> Moderation: Проверить полномочия, статус заявки\nи обязательность комментария

break Решение не прошло проверку
    Moderation --> Gateway: Ошибка проверки решения
    Gateway --> Web: Ошибка проверки решения
    Web --> Moderator: Отобразить ошибку
end

alt Одобрено
    Moderation -> Catalog: Опубликовать место
    Catalog -> DB: Сохранить место
    DB --> Catalog: Место сохранено
    Catalog --> Moderation: Место опубликовано
    Moderation -> DB: Установить статус "Одобрена"
else На доработку
    Moderation -> DB: Сохранить комментарий\nи статус "На доработке"
else Отклонено
    Moderation -> DB: Сохранить комментарий\nи статус "Отклонена"
end

DB --> Moderation: Результат модерации сохранён
Moderation -> Moderation: Зафиксировать действие в журнале аудита

Moderation --> Gateway: Решение сохранено
Gateway --> Web: Решение сохранено
Web --> Moderator: Подтверждение сохранения решения

@enduml
```

[LINK](//www.plantuml.com/plantuml/png/jLZTRjnK4Bu_Jt6qr-qBS85AYK2Lg03r0Y7rnabCjR3ihh96qBlD3xGe5H5LfTma8L5v0E-oJXnlrtc5yHinvzEnlUDCrea2LIySUxuvtvdvvYTvD8g2hUYd7tl6HDse5rewfRZOBhRf0-N5JZ6cX1QKKcBfWZySq9GoIgtxVrNiqeJc_37ZBxzHMXnOHYMCtg7Oc60Z6cpP3XrHJZD-FMQh7NOwxjXWP9yEDiEjW2sC6JA3xaPt6FGZDd_B9quUilSnUvupzhoa0DmtuRe4VFBL4_jv48K_1ozXu9yRNiz0OCeajvbanGYyALrcr1tqLs4pt286itye1lBJ80fwWnShOCKUGou1cWBoMRSNZimc0zU3KMWxJry--_eBV5bxBFry6_Gtmr_ib-lVXnkHVSOH2rw4iFJFnbInj0y_TW7woD8XnGXXpfbCEOzlB3--0gE4PlnZbSwSCiCOXfQXO_XV_7fUx3AY7UnHpa4TGiM75D22OYKHflPmtH-RSVXWxZrUkIFOLGwrll8IREhDYN5zAmn-i7JiBa0v9CfV0MAuueakZUL_otn4XDuHl70DNE5cY7PI_5xyIGiWgx2KEMc7i1dCgtmowCInf8cx1MEgRBncXXFAYbqJzZUD31jBg0mNOeAhDXF0kiXj6GVEqhQxEglsMCrBnwmz1ZMHaJCEMmfa9YMXHsqLeX6jLQQjKMhNh5Ooy94Lus9V10inRgaFQGqnsM0ux7Kt48CdQxUk4RxlrF55ouEQy-Mq9NTDjCv6o-KxYld8HR7VQFNthyZdVLVlirhyjC1pKv9LaHvMxsBBjaa36wykp7QqMfpjiFiNg4PNnbsEsEzuI3nP6od5SHkKwGq6GsSwTphA675ECqojtDlWJgtQBlRS9k20w0Tx_FeF4KH6OvpT4iiYaGm05buKNJaylugbacBX0FNGv82T12DxLWUj6iZU0ogY9d2q6Y7Ez5FuBe7p477atzTi3-fpX6PKMrNLkYNqsAvahR6bofqeLRlfiOiMMwOMBVS2C-MybEnCx8uxnNwZnMeR37HJ_0etM4ZhNRDMOhcBIGOt0hsrrux0v6B1PJcMMf0Ud7B4iQUKq0KZvyKRDi3bG033BAlFb3bjXpMJsmwvVP8Na3PF7Us6MdRViX5y08yrvdMvfXip64PiWgnF2nZX29Gk3fuu4Nb9kG1Rmi_OZnUb7qXQEVizPU3kPrs6MVF1eH25CNOtY5m1kngTiHsQ2_D9jGieBT7l4VvGCKuVFEzBlAiJdTQDUy09JPO2eqUr1jpSwcBAq1bZ9mgayb8iUM9Ow3kTCFulzu07DpF1YW1P7X0IImaku1S5FStiibePJcNyMKCO6PZ3S-ptDKMdkzKhn4avlIbk82aLQT7xxjqyt7En27eHczBCcpgdUUDsiYsUNEzhS5rMl8StE-EPQw7WmgmrmBL6U5H-vhpNO32KHqWD2gJQXVKRWkLxu632fk0fLTTfn2hkcB0t2j7vbVwadQD7Gozu25iIK4-YfEHnqcY4-Vz1GHo2A41CIaDGfepoww78C7wTNT4j3ltUa66mZvSaY0bq2QvJGY5FBPqpvp4crDozYPaAsZR5AxPgqGyK_IdJj1MYrQWO9zYlLGU-r9kLRnvnrFblR_y2)

![umlsequence-publication.png](images/umlsequence-publication.png)

# Просмотр статуса заявки
```plantuml
@startuml

title Просмотр статуса заявки

actor "Пользователь" as User

participant "Веб-приложение" as Web
participant "API Gateway" as Gateway
participant "Сервис модерации" as Moderation
database "MySQL" as DB

User -> Web: Запросить статус заявки
Web -> Gateway: Получить статус по applicationID
Gateway -> Moderation: Получить статус заявки по applicationID

Moderation -> Moderation: Проверить полномочия пользователя\nи принадлежность заявки
Moderation -> DB: Прочитать данные владельца,\nстатус и комментарий заявки
DB --> Moderation: Данные заявки

alt Заявка доступна пользователю
    Moderation --> Gateway: Статус и комментарий
    Gateway --> Web: Статус и комментарий
    Web --> User: Отобразить статус заявки
else Заявка недоступна
    Moderation --> Gateway: Заявка недоступна
    Gateway --> Web: Заявка недоступна
    Web --> User: Отобразить ошибку
end

@enduml
```

[LINK](//www.plantuml.com/plantuml/png/ZPJHQXD168Nlvoc6N9iNy49g2KZ1WYBYJM-coLmih9kG7P7UDGseO34WWdUMli6aPDirCPjNEFD6dXcMc5bZt1QMtPdvpd_EFpyvoeqQctTlKo5COb8jSUCkKRa9Vl5vvIwbcxWhMBvEkMWb7lWnmnsMA8LGVJCSomvkK67bhhbPSOkdKVZlZbIvV9thiH0ZbadwoKXbXkU_Sd_UnOQrIgm8tNDXpVSY86_qUGmyVN4YdocZtwkBSA1-RwZUeg3W7KetaTu_5c71kWzKBWDuEXpeiJB9C1C3PTIvohNid5wyUlayRFUEXV1-PVU9D_5OuZiiDdLBIdRXEcf8t0uI7gpD4GvjuRcFUz4DAgb6epJf1qCdFL6J5Dan6kiSjh1FLFoH-blO9oFADjNINW0hhFba1qF56HVttk_iB0ibFKp2Oa6omBsdQP5oaRdO27jT6mXLwa0a5h0KMBlFA2J1LT0DuyHxj8_EiZWz3IozMVuNfBWJxFoCI_UEPRSP_jjkeNYiKyERtwvOcgeJJR7nIV_LaIz2ycytPpGFjssC1udj96m7iJtByu7pWqpm1xShp7d0uk6_CwpJN3Uohr4qyn-AsOvk9co1jGr7wXDApB5qKw6pWH17VFhVkDy0)

![umlsequence-checkstatus.png](images/umlsequence-checkstatus.png)