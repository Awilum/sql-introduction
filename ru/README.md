# SQL Введение — русская версия книги

Это русская версия бесплатной учебной книги **«SQL Введение»**, посвящённой основам языка SQL и реляционным базам данных.

Книга предназначена для начинающих и последовательно знакомит читателя с основными конструкциями SQL, написанием запросов, фильтрацией, сортировкой и группировкой данных.

## Читать и скачать книгу

- [Читать полную версию книги онлайн](https://sql.sergeyromanenko.com/books/sql-introduction/)
- [Скачать PDF](https://github.com/Awilum/sql-introduction/releases/latest/download/sql-introduction.pdf)
- [Скачать EPUB](https://github.com/Awilum/sql-introduction/releases/latest/download/sql-introduction.epub)
- [Перейти к бесплатному интерактивному курсу SQL](https://sql.sergeyromanenko.com/courses/sql-introduction/)
- [Официальный сайт проекта SQL](https://sql.sergeyromanenko.com/)

## Содержание каталога

В этом каталоге находятся исходные материалы русскоязычного издания:

- `book/chapters/` — главы книги в формате Markdown.
- `book/images/` — обложка и изображения, используемые в книге.
- `book/metadata.yaml` — название, автор, описание и параметры публикации.
- `book/template.typ` — шаблон оформления книги на Typst.

## Сборка книги

Сборка выполняется из корня репозитория.

Необходимые инструменты:

- Pandoc
- Typst
- Bash (macOS / Linux)

Выполните:

```bash
./scripts/build.sh
```

После сборки PDF и EPUB будут находиться в:

```text
output/ru/
├── sql-introduction.pdf
└── sql-introduction.epub
```

Файлы генерируются автоматически и не должны редактироваться или коммититься вручную.

Для подробной информации о проекте и сборке смотрите [корневой README](../README.md).

## Об издании

Автор: Сергей Романенко.

Язык: русский.

Уровень: начинающий.

Форматы: онлайн, PDF, EPUB.

Лицензия: CC BY-NC 4.0.

Официальный сайт: https://sql.sergeyromanenko.com/