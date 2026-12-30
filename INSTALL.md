# Обновление GitHub-профиля fujiharuu

Скачай ZIP в папку Downloads. В терминале macOS:

```bash
cd ~/Documents/Github/fujiharuu
git status
unzip -o ~/Downloads/fujiharuu-retro.zip -d .
git add README.md INSTALL.md assets/banner.png assets/teto.gif .github/workflows/snake.yml
git diff --cached --stat
git commit -m "docs: refresh anime profile"
git push origin main
```

Команда unzip -o перезаписывает совпадающие файлы. Если есть незакоммиченные изменения, сначала сохрани их. После push можно перезапустить Contribution Snake в Actions, чтобы обновить цвета змейки; также она обновится по расписанию.

В README уже подключены баннер и GIF. Для замены GIF скопируй другой вариант как assets/teto.gif и закоммить его. Никаких новых футеров в оформлении нет.
