# Тестовый Семинар 1


## Как работать с репозиторием ?

Склонируйте свой `Fork`. Замените `username` на ваш в github

```bash
git clone https://github.com/username/sem_1_test.git
cd sem_1_test
```

Далее создайте новую ветку в формате `u_username/solution_sem_1`:

```bash
git switch -c u_username/solution_sem_1
```

Например, если ваш логин `golkity`:

```bash
git switch -c u_golkity/solution_sem_1
```

После решения задачи, отправте решение в репозиторий

```bash
git add problems_1/solution.py
git commit -m "Solve problem 1"
git push -u origin u_username/solution_sem_1
```

Перейдите в свой форк на GitHub и нажмите **Compare & pull request**.

Убедитесь, что выбраны правильные ветки

- **Base repository** — исходный репозиторий преподавателя
- **Base** — `master`.
- **Head repository** — ваш форк.
- **Compare** — `u_username/solution_sem_1`.

Название Pull Request должно соответствовать формату:

`[SEM_1] username`

После этого нажмите **Create pull request**.



## Задание 1. Карточка ученика

В [problems_1/solution.py](problems_1/solution.py) напишите функцию
`describe(name, age=14, city="Москва")`. Она должна **вернуть строку**.
Например, результат `describe("Аня", 15, "Казань")` — `Аня, 15 лет, Казань`.

Добавьте в файл три вызова функции.

1. Передайте только имя. Возраст и город должны остаться по умолчанию.
2. Передайте имя, возраст и город.
3. Передайте имя и именованный аргумент `city`, пропустив возраст.

Сохраните пробелы и запятые как в примере. Слово «лет» менять не нужно.
Чтобы увидеть результат, можно обернуть каждый вызов в `print(...)`.

## Как сдать

1. Создайте свой форк через **Fork** и в нём откройте новую ветку.
2. Измените только `problems_1/solution.py`. Для проверки запустите
   `python3 problems_1/solution.py` из корня проекта.
3. Откройте Pull Request в основную ветку исходного репозитория.
4. Дождитесь комментария с результатом. Для повторной проверки отправьте
   исправления в ту же ветку. Новый PR создавать не нужно
