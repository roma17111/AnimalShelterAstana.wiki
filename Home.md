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

![](https://lh3.googleusercontent.com/9UxhUPXli5mFCju-djCiUtBIyUjIl-5rYEkaQAzllgP6oO0myYGbq9UUjsJJSMCCHxXtDswRgrTXI3415YpZX3hVutOoJHZN-E-LJWSOxP0JreAPwfPAzBTkrDMNVL-a2zTq-BRLy_WyoaWrhsy3fs_iidVXGorgwsEpLYriU2VpCDwwVdqpxQJEgbcCyL51oHu4KzrqYcliakHIXBO-PVwZz0C-igp1rRz0fsIqalcyFe3CVM8LxhEXqOu8WU5no6D3-z5wSagizKLWQE1lqzEMmf5lkS1TKTYVSArGHB3D6hAZAth-gBx6Aitny2Hz_ILv_K81vyMvJcfX5liUNLtAt_lu8QirLohqrDneIFefLSAsKWgVUp2Cx0egnwymYtY6Z3cQztDCq-LPytRvKJ9eTlyuBEYURDPg4cI5mSBX76Xy5UqKebJyEMeglA5nI3eaXFSkHOp6CsHD5897t2fi9V7B1mxm5K-i6bJRNcqY8OjpHhQ8D2GDYl33HsmfRJT3hpJAc7wINS4Tgox_tChQWIVoJnkxacIcCZMNqvdtlrwiWka9tZHQBE2lMe5bbFVc5WPOx5Uv4XL_2CJkBl5f94kO7lsnICaRFCpsTz0gbxpKvJVU3iBSjW2EUn2lOWxT_PQTwJzBPt-4-r9tsGoGGrQ3M-NpZqN8jmaxeFeabrMngTp_eXVI5pV_wKxPGjY2uygI6M5fKbVtO7Qex8tVgvD8d3Bk4wKusGrKDQx-37XkXd88mXdRiizoVG2xJMxre7kN-rmoT3a_ztHNi3uKNzpqpB00N0W1xOrV9g0hS94aGdU8WIjIzuJ3WSsizrurdoFVTd62K8Tdi-ZF0AyxmrBC0_c5F9t5EyE3QKr8Q5Xtw1Ug6_9RqpHN3DFE5-G_frYDQcHxZ04KLDZ4nd5k6za98LvVG3TbWD4XbXTRsohPj4TyjRjPywRTrQV1x8mh4xRhZIkQhvp4kCCTogJQ2qlZW8Wen9yi1qZPuQze8d1NT588NQeNdkjQqmt_SF5wLjl36FinMDXoZMlnJcqW=w1211-h764-no?authuser=0)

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
