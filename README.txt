KRUMKACH WORKS — локальный макет сайта
======================================

Запуск:
1. Распакуйте архив в удобную папку.
2. Дважды щёлкните START_LOCAL.bat.
3. Откройте в браузере адрес http://localhost:8000

Если Python не запускается командой python, попробуйте py -3.

Структура:
- index.html          главная
- programs.html       каталог проектов
- about.html          о мастерской
- contacts.html       контакты (пока заглушка)
- apps/               страницы отдельных проектов
- css/style.css       оформление и обе темы
- js/main.js          переключение темы и мобильное меню
- assets/             локальная графика

Важно:
- Это первый рабочий макет, не финальная версия.
- Скачивание файлов пока демонстрационное: реальные установщики не подключены.
- Тексты, проекты и карточки можно менять.
- Google Fonts используются при наличии интернета; при его отсутствии включатся системные шрифты.
- Макет сделан на обычных HTML/CSS/JS и подходит для последующего размещения на GitHub Pages.
- Крумкач намеренно не является центральным героем главной страницы: его присутствие сведено к небольшим пасхальным деталям.


LANGUAGES
---------
The site supports English (ENG), Belarusian (BEL) and Russian (RU).
English is the default language for first-time visitors. A selected language is saved in the browser and retained while navigating the site.


LANGUAGE SYSTEM (v0.3)
---------------------
Translations are stored in separate files in /languages:
- eng.js — English (default)
- bel.js — Belarusian
- rus.js — Russian

HTML elements use stable language-independent keys, for example data-i18n="nav.projects".
To add a language: create another language file using the same keys, then add its code to js/main.js and add a button to the language switcher. The page structure does not need to change.
