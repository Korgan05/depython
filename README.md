# Лабораторные работы по Django

Учебные проекты, разработанные в рамках курса по веб-разработке на Python / Django.

Проекты выполнены на основе книги «Django 4 в примерах» (Антонио Меле) и лекционных материалов.

---

## Структура веток проекта

Каждая лабораторная работа выделена в отдельную ветку Git:

* **`lab1`** — Базовое приложение блога (`mysite`):
  - Модель `Post` с менеджером опубликованных записей `PublishedManager`.
  - Панель администратора `PostAdmin` с фильтрами, поиском и предзаполнением слага.
  - Представления списка постов (`post_list`) и детальной страницы (`post_detail`).
  - Базовый шаблон с наследованием и стилями.

* **`lab2`** — Продвинутый функционал блога (`mysite`):
  - Канонические SEO-URL с датой (`unique_for_date`).
  - Постраничная разбивка (пагинация) через `Paginator`.
  - Классовое представление `PostListView`.
  - Форма отправки статьи по email (`EmailPostForm`) с консольным бэкендом.
  - Система комментариев к статьям (модель `Comment`, форма `CommentForm`, модерация).

* **`lab3`** — Расширение приложения блога (`mysite`):
  - Тегирование постов с помощью библиотеки `django-taggit`.
  - Рекомендация похожих постов по общим тегам через агрегацию `Count('tags')`.
  - Кастомные шаблонные теги (`total_posts`, `show_latest_posts`, `get_most_commented_posts`) и фильтр `markdown`.
  - Карта сайта `sitemap.xml` на базе `django.contrib.sitemaps`.
  - Новостная RSS-лента `feed/` через `django.contrib.syndication`.
  - Полнотекстовый поиск по триграммному сходству на базе PostgreSQL (`pg_trgm`).

* **`lab4`** — Разработка социального веб-сайта (`bookmarks`):
  - Приложение `account` с системой аутентификации (`django.contrib.auth`).
  - Вход, выход, смена и сброс пароля по одноразовому токену через email.
  - Регистрация пользователей (`UserRegistrationForm`) с хешированием паролей через `set_password()`.
  - Расширение модели пользователя профилем `Profile` (`OneToOneField`, дата рождения, загрузка фото через `Pillow` и `MEDIA_ROOT`).
  - Редактирование профиля (`UserEditForm`, `ProfileEditForm`) и уведомления через `django.contrib.messages`.
  - Кастомный бэкенд аутентификации по email (`EmailAuthBackend`) и валидация уникальности электронной почты.

* **`lab5`** — Отслеживание действий пользователя (`bookmarks`):
  - Система подписок между пользователями с промежуточной моделью `Contact` (`ManyToManyField` с `through=Contact`, `symmetrical=False`) и асинхронными действиями Follow/Unfollow через Fetch API.
  - Приложение потока активности `actions` с обобщёнными отношениями (`ContentType` и `GenericForeignKey`) и защитой от дублей действий за последнюю минуту.
  - Оптимизация запросов ленты активности на дашборде с помощью `select_related()` и `prefetch_related()`.
  - Приложение `images` с миниатюрами `easy-thumbnails`, денормализацией поля `total_likes` через сигнал `m2m_changed` (`images/signals.py` + `ImagesConfig.ready()`).
  - Панель отладки `Django Debug Toolbar` (просмотр SQL-запросов, шаблонов, сигналов и команда `debugsqlshell`).
  - Подсчёт просмотров изображений (`INCR`) и рейтинг самых просматриваемых изображений (`ZINCRBY` / `ZRANGE`) на базе `Redis`.

---

## Установка и запуск

1. Клонировать репозиторий и перейти в папку проекта:
```bash
git clone https://github.com/Korgan05/depython.git
cd depython
```

2. Установить зависимости:
```bash
pip install -r requirements.txt
```

3. Запуск проекта блога (Лаб 1–3):
```bash
cd mysite
python manage.py migrate
python manage.py runserver
```

4. Запуск социального сайта (Лаб 4–5):
```bash
cd bookmarks
python manage.py migrate
python manage.py runserver
```

Основные адреса для Лаб 4–5:
- Личный кабинет и поток активности: `http://127.0.0.1:8000/account/`
- Вход: `http://127.0.0.1:8000/account/login/`
- Регистрация: `http://127.0.0.1:8000/account/register/`
- Редактирование профиля: `http://127.0.0.1:8000/account/edit/`
- Пользователи и подписки: `http://127.0.0.1:8000/account/users/`
- Закладки изображений: `http://127.0.0.1:8000/images/`
- Рейтинг просмотров (Redis): `http://127.0.0.1:8000/images/ranking/`
- Админка: `http://127.0.0.1:8000/admin/`
