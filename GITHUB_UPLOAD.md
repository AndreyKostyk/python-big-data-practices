# Работа с GitHub

Репозиторий уже опубликован: https://github.com/AndreyKostyk/python-big-data-practices

Получить проект со всеми ветками:

```bash
git clone https://github.com/AndreyKostyk/python-big-data-practices.git
cd python-big-data-practices
git branch -a
```

Перейти к практике, например, модуля 1:

```bash
git switch module-1
```

Отправка собственных изменений в текущую ветку:

```bash
git add .
git commit -m "Update module notebook"
git push origin module-1
```

Замените `module-1` на номер нужного модуля. Не выполняйте `git push --force`, чтобы не перезаписывать историю.
