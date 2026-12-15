# Домашнее задание к занятию «Базы данных»

**Автор:** Соснин Александр

## Задание 1

### Анализ исходных данных

Исходный файл — отчёт Excel по 29 сотрудникам (8 столбцов). Перед проектированием выявлены особенности, которые определили структуру БД:

- столбец «Проект на который назначен» содержит список проектов в одной ячейке (`{Ростелеком. Гончарная,ВТБ Башня PM}`) — нарушение атомарности; сотрудник может быть назначен на несколько проектов, а проект включает нескольких сотрудников → связь **многие-ко-многим**;
- адрес филиала — это адрес рабочего места **сотрудника**: одно и то же подразделение («Центр разработки продуктов для digital-маркетинга», «Группа сервисной поддержки») встречается в разных городах, поэтому адрес нельзя привязывать к подразделению;
- дата найма хранится числом в формате ДДММГГ с потерянным ведущим нулём (`31217` = 03.12.2017); при загрузке приводится к типу `date`: `to_date(lpad(значение::text, 6, '0'), 'DDMMYY')`;
- повторяющиеся значения (должности, подразделения, типы подразделений, адреса) вынесены в таблицы-справочники.

### Описание таблиц

**1. regions — регионы**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор региона |
| name | varchar(100) | NOT NULL, UNIQUE | название («Краснодарский край») |

**2. cities — города**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор города |
| name | varchar(100) | NOT NULL | название («Ростов-на-Дону») |
| region_id | integer | NOT NULL, FK → regions(id) | ссылка на регион |

UNIQUE (name, region_id) — одинаковые названия городов в разных регионах.

**3. branches — филиалы (адреса)**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор филиала |
| city_id | integer | NOT NULL, FK → cities(id) | город |
| street | varchar(150) | NOT NULL | улица («ул 2-я Краснодарская») |
| building | varchar(10) | NOT NULL | дом («135/2» — строка, т.к. есть корпуса) |

UNIQUE (city_id, street, building).

**4. department_types — типы подразделений**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор типа |
| name | varchar(50) | NOT NULL, UNIQUE | «Департамент», «Отдел», «Группа» |

**5. departments — структурные подразделения**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор подразделения |
| name | varchar(150) | NOT NULL, UNIQUE | название («Группа CRM 2») |
| type_id | integer | NOT NULL, FK → department_types(id) | тип подразделения |

**6. positions — должности**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор должности |
| name | varchar(100) | NOT NULL, UNIQUE | название («ведущий разработчик») |

**7. employees — сотрудники**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | табельный номер |
| last_name | varchar(60) | NOT NULL | фамилия |
| first_name | varchar(60) | NOT NULL | имя |
| middle_name | varchar(60) | NULL | отчество (может отсутствовать) |
| hire_date | date | NOT NULL | дата найма |
| salary | numeric(10,2) | NOT NULL, CHECK (salary > 0) | оклад; numeric, т.к. деньги не хранят во float |
| position_id | integer | NOT NULL, FK → positions(id) | должность |
| department_id | integer | NOT NULL, FK → departments(id) | подразделение |
| branch_id | integer | NOT NULL, FK → branches(id) | филиал (место работы) |

**8. projects — проекты**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор проекта |
| name | varchar(150) | NOT NULL, UNIQUE | название («Сколково») |

**9. employee_projects — назначения сотрудников на проекты**

| Столбец | Тип | Ограничения | Описание |
|---|---|---|---|
| id | serial | PRIMARY KEY | идентификатор назначения |
| employee_id | integer | NOT NULL, FK → employees(id) | сотрудник |
| project_id | integer | NOT NULL, FK → projects(id) | проект |

UNIQUE (employee_id, project_id) — защита от дублей назначений. Промежуточная таблица реализует связь М:М.

### Типы связей

| Родитель | Потомок | Тип |
|---|---|---|
| regions | cities | 1:М |
| cities | branches | 1:М |
| department_types | departments | 1:М |
| departments | employees | 1:М |
| positions | employees | 1:М |
| branches | employees | 1:М |
| employees | employee_projects | 1:М |
| projects | employee_projects | 1:М |
| employees ↔ projects | через employee_projects | М:М |

### Схема базы данных

![Схема БД](img/schema.png)

## Задание 2*

СУБД PostgreSQL 16 развёрнута на виртуальной машине (Ubuntu 24.04): `sudo apt install postgresql`, сервис active.
Создана база данных `databases_hw`, в ней выполнен скрипт создания модели данных.

- Скрипт схемы: [schema.sql](schema.sql)
- Диаграмма модели: ![Схема БД](img/schema.png)
- Проверка: `\dt` в psql показывает 9 созданных таблиц, `\d employees` — первичный ключ, CHECK и внешние ключи на месте.
