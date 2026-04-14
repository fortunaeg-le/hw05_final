# Yatube — социальная сеть для публикации постов

[![CI](https://github.com/yandex-praktikum/hw05_final/actions/workflows/python-app.yml/badge.svg?branch=master)](https://github.com/yandex-praktikum/hw05_final/actions/workflows/python-app.yml)

Учебный проект социальной сети на Django. Пользователи могут публиковать посты, подписываться друг на друга, оставлять комментарии и объединять записи в группы.

---

## Стек

| Слой | Технологии |
|---|---|
| Backend | Python 3, Django 2.2 |
| База данных | SQLite (dev) |
| Изображения | Pillow, sorl-thumbnail |
| Шаблоны | Django Templates, Bootstrap |
| Тесты | pytest, pytest-django, mixer, Faker |
| Кэш | LocMemCache (in-memory) |

---

## Функционал

- **Аутентификация**: регистрация, вход/выход, сброс пароля (Django auth + кастомная форма регистрации)
- **Посты**: создание, редактирование (только автор), загрузка изображений с автоматической генерацией превью
- **Группы**: объединение постов по тематике (slug-based URL)
- **Комментарии**: к каждому посту, только для авторизованных пользователей
- **Подписки**: лента из постов только от подписанных авторов (follow/unfollow)
- **Профили**: страница пользователя с его постами и счётчиком публикаций
- **Пагинация**: 10 постов на странице
- **Кэширование**: главная страница кэшируется на 20 секунд
- **Кастомные страницы ошибок**: 404, 403, 500

---

## Структура приложений

```
posts/    — посты, группы, комментарии, подписки (модели, вьюхи, формы)
users/    — регистрация и аутентификация
about/    — статичные страницы (CBV: TemplateView)
core/     — error handlers, custom template tag (addclass), context processor (year)
```

---

## Модели

| Модель | Ключевые поля |
|---|---|
| `Post` | text, pub_date, author (FK→User), group (FK→Group, null), image |
| `Group` | title, slug (unique), description |
| `Comment` | text, pub_date, post (FK→Post), author (FK→User) |
| `Follow` | user (FK→User), author (FK→User), unique_together (user, author) |

---

## Что стоит упомянуть на собеседовании

- **ForeignKey + CASCADE/SET_NULL** — `Post.group` использует `on_delete=SET_NULL`, `Post.author` — `CASCADE`. Разница: удаление группы не удаляет посты, удаление автора — удаляет
- **unique_together** на модели `Follow` — защита от дублирующихся подписок на уровне БД
- **@login_required** vs. **LoginRequiredMixin** — в проекте используется декоратор; знать отличие от CBV-миксина
- **Custom template tag** (`addclass`) — добавляет CSS-класс полям формы в шаблоне без изменения Python-кода
- **Context processor** (`year`) — внедряет данные в контекст всех шаблонов глобально
- **sorl-thumbnail** — генерация превью изображений на уровне шаблона через `{% thumbnail %}`
- **LocMemCache** — простейший in-memory кэш, подходит для одного процесса; в продакшне заменяется на Redis/Memcached
- **FileBasedEmailBackend** — тестирование email без реального SMTP
- **pytest-django** — тесты без наследования от `unittest.TestCase`, фикстуры через `@pytest.fixture`; `mixer` для генерации объектов модели

---

## Запуск проекта

```bash
cd yatube
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Запуск тестов

```bash
pytest
```
