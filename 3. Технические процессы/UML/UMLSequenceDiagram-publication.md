```plantuml
@startuml

title Добавление и публикация нового места

actor "Пользователь" as User
actor "Модератор" as Moderator

participant "Веб-приложение" as Web
participant "API Gateway" as Gateway
participant "Сервис модерации" as Moderation
participant "Сервис каталога" as Catalog
participant "Сервис файлов" as Files
database "MySQL" as DB

User -> Web: Заполнить сведения о месте

opt [Требуется загрузка фотографий]
    User -> Web: Загрузить фотографии
    Web -> Gateway: Передать фотографии
    Gateway -> Files: Сохранить фотографии
    Files --> Gateway: Идентификаторы файлов
    Gateway --> Web: Идентификаторы файлов
    Web --> User: Фотографии загружены
end

loop [До успешной отправки заявки]

    User -> Web: Отправить заявку
    Web -> Web: Проверить обязательные поля

    alt [Клиентская валидация пройдена]

        Web -> Gateway: Передать заявку
        Gateway -> Moderation: Отправить на модерацию
        Moderation -> Moderation: Валидировать данные заявки

        alt [Серверная валидация пройдена]

            Moderation -> DB: Сохранить заявку\nсо статусом "На модерации"
            DB --> Moderation: Заявка сохранена

            Moderation --> Gateway: Заявка принята
            Gateway --> Web: Заявка принята
            Web --> User: Отобразить результат отправки

        else [Ошибки серверной валидации]

            Moderation --> Gateway: Ошибки валидации
            Gateway --> Web: Ошибки валидации
            Web --> User: Отобразить ошибки

        end

    else [Ошибки клиентской валидации]

        Web --> User: Отобразить ошибки

    end

    opt [Обнаружены ошибки валидации]
        User -> Web: Исправить сведения
    end

end

... Ожидание модерации ...

Moderator -> Web: Запросить заявку
Web -> Gateway: Получить заявку
Gateway -> Moderation: Получить сведения
Moderation -> DB: Прочитать заявку
DB --> Moderation: Данные заявки
Moderation --> Gateway: Данные заявки
Gateway --> Web: Данные заявки
Web --> Moderator: Отобразить заявку

Moderator -> Web: Выбрать решение

opt [Возврат на доработку или отклонение]
    Moderator -> Web: Указать комментарий
end

Moderator -> Web: Подтвердить решение
Web -> Gateway: Передать решение и комментарий
Gateway -> Moderation: Обработать решение

alt [Одобрено]

    Moderation -> Catalog: Опубликовать место
    Catalog -> DB: Сохранить место
    DB --> Catalog: Место сохранено
    Catalog --> Moderation: Место опубликовано
    Moderation -> DB: Установить статус "Одобрена"

else [На доработку]

    Moderation -> DB: Сохранить комментарий\nи статус "На доработке"

else [Отклонено]

    Moderation -> DB: Сохранить комментарий\nи статус "Отклонена"

end

DB --> Moderation: Результат модерации сохранён
Moderation --> Gateway: Решение сохранено
Gateway --> Web: Решение сохранено
Web --> Moderator: Подтверждение сохранения решения

User -> Web: Запросить результат модерации
Web -> Gateway: Получить статус заявки
Gateway -> Moderation: Получить результат
Moderation -> DB: Прочитать статус и комментарий
DB --> Moderation: Статус и комментарий
Moderation --> Gateway: Результат модерации
Gateway --> Web: Результат модерации
Web --> User: Отобразить результат модерации

@enduml
```

[LINK](//www.plantuml.com/plantuml/png/jLXTQnjN47s_l-AYT_i7zA6a7xGK6cWffGz97ZQnA09LCfPAoPiLfMqWeQ8ca50IEsxw0rQs5CaVMl-5kV-ePy-kTlTgxdhjGXCmaNREt7FFp9nPvyvW6EqDV_wfQyomC-oshRoKHAOIoubSo5nMifIvbQMLApV6znVuV2wn-qsMRcBnE45W8gUIMBcKkHkv9n8R4pqQzlTiIuxmxCAza0NZOZoSfvzRDXhOxmVjlIBm3G9cmEypA77x3BdRtsdlHOWmPXSqEuywkr5lYF03v9bkWTC--5m0-s7DbRWVsWzzm2VVV6M_Z8RjNwB73CZ_lP7rc0HESBKHRbCmucrbMMNKwVUkmL8Xw41cfn8J-LaqZBhz7w-1kQU0d15qGiWNdMvxO7O0V1WDshPrz_5tttxD9vz_QaogdztwEBtiHrPU0NkLgftAu9wu5zQDa7SkCoh3QbLgD3Uclpkqz-Hl70yjKTmvKACqR85KfsuVNotIcwIy4a1m5Ohn56ASFJ0MVnI50aSA8UIIG020MvS1sADK1xADhqVca1HDUO0zHkYlQPYiciubn6vvHx_E94Byaf7dwnPqpxsI-CVdjxub7112K-60_KVJhChFfdRFJRktOqottzz5lJ2UrerHsoiezem3U6QP1iF0iJtFaxX9zk612TJgi0JacfKGDowu5l57YCKbMAKy7ZQ1-4KvrIdNr2pOXcwI7HjrqoxxYyP1cTo84ariQWZyUbRu2IdXGddJnZdrveu9yVUxfJAvuUlZE3NqxeyYKmbNoGwAUonpbN96CxOaLV4gKjwAwgnDW3zNjzT6yuC_XER2q-X-3vL8BDq0VDbJYLp2azvA7BA_wd4um6vjwl2gk66Cj9N3oRUURgMiVfBStrTkad8iyNeERmfK4uX6O2E3QE5QRAk56wSzdOcZ1goyJBiBPxw7FCzmu9J3vqPUFL4pLSzyAflry1BhB0sQD8DleuiaPRgIFSsfHWdyyEQ-MOjRq_0eP2lj4C_GS5KBzK0X1eHhctpjHaNPmrkr9C0VszlRO8rZcJn_VTB3P15dJF5wu-zG3heRXNnPko2zTkn-3qK7tK-3z9q2Pi85a252XXloWvTrzbVRxBK8tTgreUiEAiJLRQJfXqfnWDo45AQ05g92vTlJWIJ8Sv95vJja9WaFcj8qaDq2WMwpsMU-3QpMYRB62vp-7f4Wcv_EqRd4NuwInBItiwpbD9W5dY6E5iIz5BX2uqRrut6BEXgrMrQcfH8rEd838dAM5OWF4XY2tcdv2pJpLduPAHTk-NQR49u3wlQX1h29gmUzMJ_M-ym_GlL-YPH4ioM-Pck_9uuXfUbKbhHjRQWLjup9lVTjiF-qclMAX2jyloVB3HB1isHUSZdSQFRaVw6XZe4Q78kW8xtJYrrPirTgzwUiwktgdJSVkaMqRJL3b7sfSVuWi_e4SEzonFXH_QAeDWm-DClIk7gymWJTktaFAIADcqYTN6zJmOuulWdosWveL2xS1Ssm__YcgXEPEnW8_1VFlm00)

![umlsequence.png](images/umlsequence.png)