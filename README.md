# Практические работы по курсу «Интеллектуальный анализ больших данных»

Учебный проект содержит выполненные практические задания по Python в шести модулях. Каждый модуль размещён в отдельной Git-ветке, а в ветке `main` находится эта страница со ссылками на ноутбуки.

## Переход к модулям

| Модуль | Содержание | Практическая работа |
|---|---|---|
| 1 | Введение в Python, первые программы, синтаксис и алгоритм | [Открыть модуль 1](https://github.com/AndreyKostyk/python-big-data-practices/tree/module-1/module1) |
| 2 | Типы данных, операторы, строки, списки, множества и ввод | [Открыть модуль 2](https://github.com/AndreyKostyk/python-big-data-practices/tree/module-2/module2) |
| 3 | Логические операции, ветвления, циклы и сортировки | [Открыть модуль 3](https://github.com/AndreyKostyk/python-big-data-practices/tree/module-3/module3) |
| 4 | Функции, аргументы, `return`, рекурсия, `lambda`, list comprehension | [Открыть модуль 4](https://github.com/AndreyKostyk/python-big-data-practices/tree/module-4/module4) |
| 5 | Терминал, пакеты, TXT, CSV, JSON и SQLite | [Открыть модуль 5](https://github.com/AndreyKostyk/python-big-data-practices/tree/module-5/module5) |
| 6 | Анализ Titanic с NumPy, Pandas и Seaborn | [Открыть модуль 6](https://github.com/AndreyKostyk/python-big-data-practices/tree/module-6/module6) |

В каждом разделе находится свой Jupyter Notebook `Module_N.ipynb` и краткое описание заданий.

## Запуск в Anaconda

1. Установить Anaconda Distribution и открыть Anaconda Navigator.
2. Для работы с JupyterLab и Anaconda Assistant установить/запустить Anaconda Toolbox из Navigator. После запуска открыть ноутбук; доступность AI-помощника зависит от версии Toolbox и входа в Anaconda Cloud.
3. Открыть ноутбук нужного модуля в JupyterLab или Jupyter Notebook и выбрать ядро Python 3.
4. При необходимости создать окружение:

```bash
conda env create -f environment.yml
conda activate big-data-practices
```

Ноутбуки содержат кодовые ячейки и сохранённые результаты выполнения. Персональные значения в учебных примерах заменены демонстрационными и могут быть изменены перед запуском.

## Работа с ветками локально

Чтобы получить проект на компьютер вместе со всеми ветками:

```bash
git clone https://github.com/AndreyKostyk/python-big-data-practices.git
cd python-big-data-practices
git branch -a
```

Чтобы открыть нужную практику, переключитесь на её ветку и запустите JupyterLab из папки проекта:

```bash
git switch module-1
jupyter lab
```

Для остальных модулей замените `module-1` на `module-2`, `module-3`, `module-4`, `module-5` или `module-6`. После внесения своих изменений отправляйте коммиты в выбранную ветку командой `git push origin module-N`.

## Данные

- `data/titanic.csv.bz2` — сжатый исходный датасет Titanic. Pandas автоматически распознаёт формат BZIP2 по расширению.
- `data/test.csv.gz` — дополнительный CSV-файл курса в сжатом формате GZIP.

## Состав выполненных заданий

- Модуль 1: темы 1.4–1.7.
- Модуль 2: темы 2.1–2.7.
- Модуль 3: темы 3.2–3.7.
- Модуль 4: темы 4.1–4.8.
- Модуль 5: темы 5.1 и 5.3–5.7. Тема 5.2 в предоставленных материалах отсутствует.
- Модуль 6: темы 6.2–6.7. Тема 6.1 в предоставленных материалах отсутствует.

Отсутствующие темы не добавлялись и не подменялись заданиями от себя.

## Anaconda Assistant

Anaconda Assistant можно использовать в JupyterLab для объяснения ячеек, поиска ошибок и проверки понимания результатов. Например, попросите помощника объяснить текущую ячейку на русском языке и проверить, соответствует ли её результат условию практической работы.
