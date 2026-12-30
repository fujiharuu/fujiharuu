# Установка оформления профиля fujiharuu

1. Скачай архив в папку Downloads. В терминале macOS выполни:

```bash
cd /Users/ffahrzeug/Documents/Github/fujiharuu
git status
unzip -o ~/Downloads/fujiharuu-final.zip -d .
git add README.md INSTALL.md assets/banner.png assets/teto.gif .github/workflows/snake.yml
git diff --cached --stat
git commit -m "Update GitHub profile"
git push
```

Команда unzip -o перезаписывает файлы с совпадающими именами. Если есть несохранённые изменения, сначала сохрани их или сделай отдельный коммит. Если Safari уже распаковал архив, используй исходный ZIP или скопируй содержимое распакованной папки (включая скрытую папку .github) в корень репозитория.

2. Открой https://github.com/fujiharuu/fujiharuu, затем вкладку Actions. Выбери Contribution Snake и нажми Run workflow. После первого успешного запуска появится ветка output с анимированными SVG. Если Actions отключены, сначала включи их.

3. Проверь профиль: https://github.com/fujiharuu. Для отображения README репозиторий fujiharuu/fujiharuu должен быть публичным, а README.md — в корне основной ветки.

Баннер уже подключён, ничего редактировать вручную не нужно. Статистика, счётчик, анимированный текст и значки используют сторонние сервисы; их доступность может меняться. Репозиторий-источник не был изменён при создании архива.
