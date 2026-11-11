# Политика конфиденциальности — Спидометр

Этот репозиторий содержит единственную страницу: политику конфиденциальности
приложения **Спидометр** (`com.frail.speedometer`) на русском и английском языках.

Контакт: frailainionas@gmail.com

## Как опубликовать (5 минут, без командной строки)

1. GitHub → **New repository**. Имя: `speedometer-privacy`. Видимость: **Public**
   (на приватном GitHub Pages тоже работает, но только на платных тарифах).
   Не добавляйте README — он уже здесь.
2. На странице репозитория → **Add file → Upload files** → перетащите `index.html`
   и `.nojekyll` (файл `.nojekyll` может не отображаться в проводнике Windows —
   включите «Показать расширения» и «Скрытые элементы»). → **Commit changes**.
3. **Settings → Pages**. Source: **Deploy from a branch**, Branch: **main**,
   папка **/ (root)** → **Save**.
4. Через 1–2 минуты страница откроется по адресу
   `https://<ваш-логин>.github.io/speedometer-privacy/`.
5. Эту ссылку вставьте в Play Console → **App content → Privacy policy**
   и в поле «Сайт» листинга (по желанию).

## Проверка перед вставкой в Play

- [ ] Ссылка открывается в режиме инкогнито, без авторизации.
- [ ] Адрес начинается с `https://`.
- [ ] На странице видны и русский, и английский тексты (переключатель сверху).

## Обновление текста политики

Отредактируйте `index.html` прямо на GitHub (иконка карандаша) или загрузите новый
файл. GitHub Pages пересобирает сайт автоматически за пару минут.
При изменении даты вступления в силу обновите её в первой строке под заголовком.

## Командная строка (если удобнее)

```powershell
cd speedometer\docs\play\gh-pages
git init
git add index.html .nojekyll
git commit -m "Add privacy policy"
git branch -M main
git remote add origin https://github.com/<ваш-логин>/speedometer-privacy.git
git push -u origin main
```
