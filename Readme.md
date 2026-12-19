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

> [!IMPORTANT]
> Создавать новый Pull Request для исправления ошибок не нужно.
> Все изменения отправляйте в ранее созданную ветку.



## Задача №1

В файле [problems_1/solution.py](problems_1/solution.py) реализуйте функцию
`describe(name, age=14, city="Москва")`, которая создает и возвращает строку с информацией об ученике

### Запрещается

- Изменять сигнатуру функции.
- Подставлять заранее заготовленные ответы вместо вычисления результата.
