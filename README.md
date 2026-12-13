# GitHub Manager

**Управление репозиториями и публикация навыков с проверкой дублей, доступа и установки.**

Codex · 2026.12.13 · [English](README.en.md)

[Возможности](#features) · [Установка](#install) · [Команды](#commands) · [Вопросы](#faq)

<a name="features"></a>

## Что делает GitHub Manager

```text
$github-manager Проверь, какие из этих навыков уже есть в моих репозиториях. Только чтение.
```

Список совпадений и обнаруженных дублей.

## Зачем это нужно

Название репозитория не всегда совпадает с именем навыка. Например, summ-2 лежит внутри adaptive-summary-ng. Проверка вложенных папок помогает найти действующую копию, а сверка коммита после обрыва позволяет не отправлять изменения второй раз.

## Как это работает

1. Сверь аккаунт, репозиторий и ветку.
2. Сопоставь файлы и выбери только порученные изменения.
3. Проверь результат на GitHub.

<a name="install"></a>

## Установка

Скопируй в Codex:

```text
Установи из https://github.com/NGerasimoB/github-manager, ветка main:
. → $CODEX_HOME/skills/github-manager
Копируй папки целиком с ресурсами, без .git. Точка означает корень.
По умолчанию CODEX_HOME = ~/.codex. Сохрани мои правки.
Проверь зависимости и доступность навыков. Сообщи, чего не хватает.
Не запускай рабочие задачи при установке.
```

<details>
<summary><strong>Системные требования и зависимости</strong></summary>

Codex · Windows / macOS / Linux

Подключи GitHub в Codex или настрой Git и GitHub CLI (`gh auth login`). Сверь аккаунт через `gh api user --jq .login`. Права зависят от операции.

</details>

<details>
<summary><strong>Ручная установка и настройка</strong></summary>

1. Скачай и распакуй [ZIP](https://github.com/NGerasimoB/github-manager/archive/refs/heads/main.zip) или выполни `git clone --depth 1 https://github.com/NGerasimoB/github-manager.git`.
2. От корня скачанного проекта скопируй содержимое корня (`.`) без `.git` в указанную папку. По умолчанию `$CODEX_HOME` указывает на `~/.codex`, на Windows `%USERPROFILE%\.codex`.

| Источник | Путь после установки |
|---|---|
| [.](./SKILL.md) | `$CODEX_HOME/skills/github-manager/SKILL.md` |

</details>

<details>
<summary><strong>Проверка, обновление и удаление</strong></summary>

- В новом чате Codex набери `$` и выбери установленный навык, например `$github-manager`. Попроси описать входные данные без запуска задачи.
- Для обновления скачай свежую версию и замени только выбранную папку, сохранив свои правки.
- Для удаления убери только папку навыка из `skills` и открой новый чат.

</details>

<a name="commands"></a>

## Готовые команды

| Запрос | Результат |
| :--- | :--- |
| `$github-manager Обнови только README и описание, код не меняй` | Правка оформления без переноса локальной версии |
| `$github-manager Проверь, дошёл ли последний коммит после обрыва` | Сравнение локального и удалённого SHA |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Что означает 404 приватного проекта?</strong></summary>

Сначала проверь владельца и доступ через авторизованный клиент. Одного ответа недостаточно.

</details>

<details>
<summary><strong>Будет ли удалён найденный дубль?</strong></summary>

Нет. Обнаружение копии и удаление репозитория являются разными задачами.

</details>

<details>
<summary><strong>История изменений</strong></summary>

2026.12.13 · Первая публикация этой сборки для Codex. Подготовка: NGerasimoB.

</details>

<details>
<summary><strong>Техническая документация</strong></summary>

- [github-manager](./SKILL.md)

</details>

<details>
<summary><strong>Лицензия и источники</strong></summary>

Отдельная лицензия на этот комплект не указана.

</details>

---

Автор сборки: [NGerasimoB](https://github.com/NGerasimoB) · [Другие навыки автора](https://github.com/NGerasimoB?tab=repositories)
