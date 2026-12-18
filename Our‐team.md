# Наша команда

[![Сайт](https://img.shields.io/badge/project-Parts%20Unlimited-6e40c9?style=flat-square&logo=github)](https://github.com/orgs/sterona-inc/projects/1)
[![Репозиторий](https://img.shields.io/badge/repo-docs-blue?style=flat-square&logo=github)](https://github.com/sterona-inc/docs)

> [!NOTE]
> Страница описывает состав команды, зоны ответственности и правила
> взаимодействия. Исходник страницы — файл [`Our-team.md`](Our-team.md).

## Состав

| Роль | Участник | Зона ответственности |
|---|---|---|
| Владелец продукта | Артём Паскевичян | приоритеты, приёмка, общение с заказчиком |
| Разработчик backend | Артём Паскевичян | Django/Poetry, API, база данных |
| Разработчик frontend | Артём Паскевичян | Vue 3, Vite, Storybook |
| DevOps | Артём Паскевичян | GitHub Actions, локальный раннер |

```mermaid
flowchart TD
    PO[Владелец продукта] --> BE[Backend]
    PO --> FE[Frontend]
    BE <--> FE
    DevOps[DevOps / CI] --> BE
    DevOps --> FE
```

## Правила работы

- [x] одна задача — один issue, шаблон — [Definition of Done](https://github.com/sterona-inc/parts-unlimited/blob/main/.github/ISSUE_TEMPLATE/definition-of-done.md);
- [x] изменения проходят через CI до попадания в `main`;
- [x] передача задачи другой команде фиксируется в комментарии и поле `Team`;
- [ ] ретроспектива каждую итерацию.

## Контакты

| Канал | Для чего |
|---|---|
| [Issues](https://github.com/sterona-inc/parts-unlimited/issues) | задачи и предложения |
| [Wikи проекта](https://github.com/sterona-inc/software-engineering/wiki) | документация |

<details>
<summary>Как предлагать изменения</summary>

1. Создайте ветку от `main`.
2. Внесите изменение и откройте pull request.
3. Дождитесь зелёных проверок CI.
4. После ревью — merge.

</details>

---

<sub>Последняя редакция: декабрь 2026</sub>
