Java-Мышь taem presents our profect at this wiki space

# Описание проекта Animal Shelter

## Введение

Проект Animal Shelter - это тестовое приложение Spring-Boot, интегрированное с Telegram ботом, которое было создано в рамках курса "Java Developer 2.0" от SkyPro.


## Использование

Для использования бота, нажмите кнопку /start на меню бота и выберите команду для бота, затем следуйте его инструкциям, чтобы найти своего пушистого друга.

Бот "Asha" может:

1) Рассказать о приюте для животных в Астане и его обитателях.
2) Объяснить, как вести себя с животными.
3) Объяснить, как посещать животных и как заботиться о них.
4) Выдать правила знакомства с собакой, прежде чем забрать ее из приюта.
5) Выдать список документов, необходимых для усыновления собаки или кошки из приюта.
6) Выдать список рекомендаций для транспортировки животного.
7) Дать список рекомендаций по улучшению дома для щенка.
8) Дать список рекомендаций по улучшению дома для взрослого животного.
10) Выдать список рекомендаций по улучшению дома для животного с ограниченными возможностями (зрения, передвижения).
11) Дать советы кинологу по начальному общению с животным.
12) Выдать рекомендации по проверенным собачьим хендлерам для дальнейшей ссылки на них.
13) Принимать и записывать контактную информацию для связи.

## ER-Диаграмма базы данных:

![](https://lh3.googleusercontent.com/3iapXhuikmW1fflp4IrizFwWrbrfmtfOo1KVOUWQPR32KfPYKYSOwP5-E_wd8ORY7q_KJP73nJU-5b5lD7QArgDrYFHkBYp9AUGTGWVkD2bfdaMZ2LojIQ66iq7cuoajcmtYUw9iSJLTsK3mpPbSEkm8-1VsGgYaGZsQg_vcXuB5OuFaUep-DtHR7b4ASyIuBuELrzknIADVnh5cBxB7X33gDJn8jJw3B5bXhaXi1PkYcjLSXrqX3EWx7AM6WECM0SPzxXXR7L_a-NYzHrMAE8plSUtfHBsLexZAJKD-yQ6cJUKfRenpBNSuJJYmLOyN_ap9XNaFsuVr7E_BhORmqIL-PCmnzRF1ay4Y5xjCaseXMi-Sn-MDEHQcoboBI1RFHw_LYIcHeE4X0DCz-35ch6meMKAbzFKpQqyDgVuoMuBa-_9QkcmFaSr-XOdv7JmMNr0vm9yAqrpjjaOjhldqr06AoA-SJpbnQO_PNCLO6pRxYz7YZIJCu69_vRemb1CLq0uyCXLV938XX8kFF_WVDmhXRYFUWPzMidBR7cLNfSDhS6t8tyQ9wmma8-eU4XGEzvSi2SFbkguXx62dNA8izaJ4vn35cfWczxSeuDwM8kqYvmp454k7CVNBcBzj9bQkFYGwECa7-Pp4aqHZY8azENpPMbOG2Oksb3MM-Qy5Dq7-5VPRi9ezvRZ1VmtucfLReh0ing6OZMZ53nSYko5lVtJ28VyKCCrYgyda7RmNkbYuHuVILuMGoW9b_oLK6Gye-G2sJqIj9c5IS_05QEtxTHf6oHflm-oBMS0TSZBC6eepQkvgJvtdR9jBWx5GK7h8eKIFnoeQ9ObmU3lXV0e9KyW1zyJc5lAg-5d2icU3HkvKBfZxWOWyUkjH0OTj1a4r5VAWWNeoM5A2TPzMBVfhw42fyRCxA0l3X4ZqxU2HWWKOvPTXfhP26NQ3eeCITaM01Q9Yba52Q0lT1-POkNiHU4qZl9jq9YsHhOlxyFfVrZ0ebfsfTo40wBg53VhqWlHQ1zqcrqZ6Xrf8POzSqtxOmHlyB92Q=w1211-h764-no?authuser=0)

## Классы

В проекте используются следующие классы:

- [ShelterAnimalsRun.java](https://github.com/roma17111/AnimalShelterAstana/blob/dev/src/main/java/animal/shelter/animalsshelter/ShelterAnimalsRun.java): класс, который запускает приложение.
- [model](https://github.com/roma17111/AnimalShelterAstana/tree/dev/src/main/java/animal/shelter/animalsshelter/model): классы, которые реализует сущности Базы данных.
- [controllers](https://github.com/roma17111/AnimalShelterAstana/tree/dev/src/main/java/animal/shelter/animalsshelter/controllers): классы, которые относиться к логике взаимодействия.
- [service](https://github.com/roma17111/AnimalShelterAstana/tree/dev/src/main/java/animal/shelter/animalsshelter/service) - классы для работы с репозиториями и базой данных

## Java Doc

Для каждого класса в проекте были созданы комментарии Java Doc, чтобы упростить понимание и использование кода. Комментарии содержат информацию о назначении класса, его методов и переменных, а также примеры использования.
Запуск проекта

## Для запуска проекта необходимо:


1) Установить JDK 11 или выше.
2) Склонировать репозиторий можно с помощью команды git clone. Например, чтобы склонировать репозиторий с названием my-repo, нужно выполнить следующие шаги:

    1) Открыть терминал или командную строку.
    2) Перейти в директорию, где вы хотите склонировать репозиторий.
    3) Выполнить команду:
    ```
    git clone https://github.com/<username>/<my-repo>.git, 
    где <username> - ваше имя пользователя на GitHub, 
    а <my-repo> - название репозитория.
    ```

3) После выполнения этой команды будет создана новая директория с названием my-repo, в которой будут содержаться все файлы из репозитория. Теперь вы можете работать с файлами локально на своем компьютере и загружать изменения в репозиторий на GitHub с помощью команд git add, git commit и git push.
