# Заметки на полях

Блог на Hugo с темой PaperMod. Нужен Hugo extended версии 0.120 или новее.

## Запуск

```sh
hugo server -D          # предпросмотр на http://localhost:1313, с черновиками
hugo --minify           # сборка в папку public/
```

## Новая запись

```sh
hugo new posts/nazvanie-zapisi.md
```

Откройте созданный файл, заполните текст и уберите `draft: true`.

## Что поменять первым делом

- `hugo.yaml`: `baseURL`, `title`, `author`, ссылки в `socialIcons`.
- `content/about.md`: рассказ о себе.
- `content/posts/`: примеры записей, замените своими.

Тема лежит в `themes/PaperMod` как обычная папка. Обновить её можно, скачав свежую версию с https://github.com/adityatelange/hugo-PaperMod.
