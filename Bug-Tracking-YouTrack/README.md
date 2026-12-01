# Bug Tracking — YouTrack

## 🇷🇺 Русская версия

### О проекте

Учебный проект по работе с системой управления задачами и отслеживания дефектов **YouTrack**.

Цель проекта — получить практический опыт создания и ведения задач, оформления баг-репортов, управления статусами и организации работы QA-команды с помощью Kanban-доски.

### Инструменты

- YouTrack
- Kanban board
- Issue tracking

### Выполненные задачи

#### 1. Создание проекта

Создан учебный проект **Online Store — QA Practice** с идентификатором `OSQA`.

#### 2. Работа с задачами

В рамках проекта созданы и настроены следующие задачи:

| ID | Название | Тип |
|---|---|---|
| OSQA-1 | Пользователь не может войти с корректными данными | Ошибка |
| OSQA-2 | Проверить отображение списка товаров | Задание |
| Подзадача OSQA-2 | Проверить отображение цен товаров | Подзадача |
| — | Проверка автоматического добавления на доску | Задание |

![YouTrack Bug Report — Part 1](youtrack-bug-report-1.jpg)
Для задачи с дефектом оформлены предварительные условия, шаги воспроизведения, фактический и ожидаемый результаты.

Также изучены приоритеты, комментарии, история изменений и связи между задачами.
![YouTrack Issue Links and Subtasks](youtrack-issue-links.jpg)

#### 3. Работа со статусами

На учебном примере смоделирован жизненный цикл дефекта:

- Открыта
- В обработке
- Исправлена
- Проверена

Статусы изменялись вручную для имитации процесса исправления дефекта и его повторной проверки.

#### 4. Kanban-доска

Создана доска **QA Practice — Online Store**.
![YouTrack Kanban Board](youtrack-kanban-board.jpg)

Выполнено:
- Настройка колонок по статусам задач.
- Настройка фильтра по проекту `OSQA`.
- Проверка отображения задач на доске.
- Перемещение карточек между колонками с изменением статусов.

### Полученные навыки

- Создание проектов и задач в YouTrack.
- Оформление баг-репортов.
- Описание шагов воспроизведения и результатов.
- Работа с типами задач и приоритетами.
- Управление статусами и просмотр истории изменений.
- Создание подзадач и связывание задач.
- Настройка Kanban-досок и фильтров.

### Примечание

Проект является учебной практикой. Задачи и сценарии созданы для демонстрации навыков работы с YouTrack и не представляют собой опыт ведения реального коммерческого проекта.

---

## 🇬🇧 English Version

### About the Project

A training project focused on using **YouTrack** for issue tracking and task management.

The goal was to gain hands-on experience in creating and managing tasks, writing bug reports, handling issue statuses, and organizing QA workflows using a Kanban board.

### Tools

- YouTrack
- Kanban board
- Issue tracking

### Tasks Completed

#### 1. Project Setup

Created a training project named **Online Store — QA Practice** with the project ID `OSQA`.
![YouTrack Kanban Board](youtrack-kanban-board.jpg)

#### 2. Issue Management

Created and configured the following issues:

| ID | Title | Type |
|---|---|---|
| OSQA-1 | User cannot log in with valid credentials | Bug |
| OSQA-2 | Verify product list display | Task |
| OSQA-2 subtask | Verify product price display | Subtask |
| — | Verify automatic issue creation on the board | Task |

![YouTrack Bug Report — Part 1](youtrack-bug-report-1.jpg)
The bug report includes preconditions, reproduction steps, actual results, and expected results.

Also explored issue priorities, comments, change history, and issue links.
![YouTrack Issue Links and Subtasks](youtrack-issue-links.jpg)

#### 3. Issue Workflow

Simulated a bug lifecycle using the following statuses:

- Open
- In Progress
- Fixed
- Verified

Statuses were changed manually to simulate the defect resolution and retesting process.

#### 4. Kanban Board

Created a board named **QA Practice — Online Store**.

Completed the following activities:
- Configured board columns based on issue statuses.
- Set up a filter for the `OSQA` project.
- Checked how issues are displayed on the board.
- Moved issue cards between columns and updated their statuses.

### Skills Practiced

- Creating projects and issues in YouTrack.
- Writing bug reports.
- Documenting reproduction steps and test results.
- Working with issue types and priorities.
- Managing issue statuses and reviewing change history.
- Creating subtasks and linking issues.
- Configuring Kanban boards and filters.

### Note

This is a training project. All issues and scenarios were created for practice and to demonstrate YouTrack skills. They do not represent experience working on a real commercial project.
