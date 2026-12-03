```plantuml
@startuml

title Добавление и публикация нового места

|Пользователь|
start

:Начать добавление нового места;
:Указать расположение места на карте;
:Заполнить сведения о месте
и загрузить фотографии;

repeat
    :Отправить заявку на модерацию;

    |Система BestPlace|
    :Сохранить заявку
    и установить статус "На модерации";

    |Модератор|
    :Проверить сведения о месте
    и наличие дубликатов;
    :Принять решение по заявке;

    if (Доработка или отклонение?) then ([Да])
        :Указать комментарий
        к решению;
    else ([Нет])
    endif

    |Система BestPlace|
    switch (Принятое решение)

        case ([Одобрить])
            :Опубликовать место
            и установить статус
            "Одобрена";

        case ([На доработку])
            :Сохранить комментарий
            и установить статус
            "На доработке";

        case ([Отклонить])
            :Сохранить комментарий
            и установить статус
            "Отклонена";

    endswitch

    |Пользователь|
    :Просмотреть результат модерации;

    if (Заявка возвращена на доработку?) then ([Нет])
        break
    else ([Да])
    endif

    backward :Исправить сведения
    с учётом комментария модератора;

repeat while (Доработать заявку?) is ([Да]) not ([Нет])

stop

@enduml
```

[LINK](//www.plantuml.com/plantuml/png/nLNDJjj04BxlKwmumIl0eQXFq7lLWmb6MAI0ObTSSY1nMre95LMgH0y5LFK5N8YB2uxp2j--KUVhRgm9M2ZgfPP0kpipttppCvFDD8i6sPlNVMEo9El75b_Gu2SANECU9QQeK5fK5ZENo_kztEzGkFUet9aLSIEA3MxGMDGetSYDKHWpn9MythjJt88QXJoNl0_DNuV6hED2NayeSQSMaowltUWROlk390JRMxjZEOmmeqlv-pL7K4O4at-aVamk13b7uMsexO56ug_4n0D8WDfnQL1P-iIDOEHo2aPlqOXOQ9A7t2fK6yOCuiCuoeoLRnsNeZ2ZMF2z5KZ-JAvtBW_aQZHqBMe-lvy4XUP3V4VbAQ0MnUTnchteHxruwD55tBXtDCEq0vrAhA3BVIgOrfQ6VvAZ2EqABZfue5ffYNnJ8WdP7SyfNCaJKKMqN2u3AKREfd8dlc2JXIuR4tD3kQWmTMUXvWBreQqq2wcYHXae9pjsbIrDnW8iXIAmUAOF6-vickaSwjcQpNRZVRlwKkoALsl6XkzXrycbGOsQXamYwU5tguuxnT5NayznFus9VI6YSK2FzxUJdQLgdHubMM_Nhkfa28loGJhMJ4kZ5tb_btx4vkLHSOKErGFEj8Sesv8rsc2fVbemM54CoB88JQL9-lQRB5RBvPfhTxy_NOj_Pjn51sKNySksZmAZ_yPPCz5vPfFvxl7N9pQqccWtGisuMRHsx73hScfw3XtxGi_UUJkIXUKo5tVNZfeVFJsBQMVHrHZgKU6tDOYZFJLCQb3rA6r5lRsZQB0jiNnr8xr-ExOJBUIHwJvndzdkgBig9AgB0OyzyNRXswFTf1y_MZh5exKi0IPfIzxk7sGwLfDc1uV6R4eyykFy1m00)

![img.png](images/umlactivity.png)