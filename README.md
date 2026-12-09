[lab1_apteka.md](https://github.com/user-attachments/files/36113265/lab1_apteka.md)
# lab1-Sudb.
Лабораторная №1. ER-модель и реляционная модель
# Лабораторная работа №1
Предметная область: учёт лекарств в аптеке

## 1. ER-диаграмма
![ER-диаграмма](ER-Apteka.svg)

## 2. Описание сущностей

### 2.1. Производитель (`manufacturer`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| название | VARCHAR(100) | нет | нет | уникально |
| страна | VARCHAR(60) | нет | да | |

### 2.2. Лекарство (`medicine`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| название | VARCHAR(100) | нет | нет | |
| аннотация | TEXT | нет | нет | |
| действующее вещество | VARCHAR(150) | нет | нет | основное действующее вещество |
| цена | NUMERIC(10,2) | нет | нет | `цена >= 0`, цена за единицу |
| количество | INTEGER | нет | нет | `количество >= 0`, по умолчанию 0; остаток в аптеке |

### 2.3. Раздел (`section`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| название | VARCHAR(100) | нет | нет | уникально |

### 2.4. Болезнь (`disease`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| название | VARCHAR(100) | нет | нет | уникально |

### 2.5. Поставщик (`supplier`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| ФИО | VARCHAR(150) | нет | нет | |

### 2.6. Сотрудник (`employee`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| ФИО | VARCHAR(150) | нет | нет | |

### 2.7. Закупка (`purchase`)

Закупка включает одну или несколько партий. Количество каждого лекарства хранится в партии, а в закупке указано общее число единиц.

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| дата | DATE | нет | нет | |
| сумма | NUMERIC(12,2) | нет | нет | `сумма >= 0` |
| количество единиц | INTEGER | нет | нет | `количество единиц > 0`; общее число единиц во всех партиях закупки |

### 2.8. Продажа (`sale`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| дата | DATE | нет | нет | |
| сумма | NUMERIC(12,2) | нет | нет | `сумма >= 0` |

### 2.9. Партия (`batch`)

| Атрибут | Тип | PK | NULL | Ограничения |
|---|---|:-:|:-:|---|
| id | INTEGER | да | нет | автоинкремент, уникален |
| количество | INTEGER | нет | нет | `количество > 0`; число единиц в партии |
| сумма | NUMERIC(12,2) | нет | нет | `сумма >= 0` |
| срок годности | DATE | нет | да | |

### 2.10. Атрибут связи «Продаётся» (Продажа — Партия)

Связь M:N имеет собственный атрибут:

| Атрибут | Тип | NULL | Ограничения |
|---|---|:-:|---|
| количество | INTEGER | нет | `количество > 0`; сколько единиц партии продано в этой продаже |

Партия может продаваться частями в разных продажах, а продажа может включать несколько партий.

---

## 3. ER-модель: связи между сущностями

| № | Связь | Сущности | Тип | Обязательность |
|:-:|---|---|:-:|---|
| 1 | Производит | Производитель — Лекарство | 1:M | Лекарство **обязательно** имеет производителя; производитель может не иметь лекарств |
| 2 | Содержит | Лекарство — Раздел | M:N | Лекарство входит **минимум в один** раздел; раздел может быть пустым |
| 3 | Лечит | Лекарство — Болезнь | M:N | Необязательна с обеих сторон |
| 4 | Включает | Лекарство — Партия | 1:M | Партия **обязательно** относится к лекарству; у лекарства может не быть партий |
| 5 | Поставляет | Поставщик — Партия | 1:M | Партия **обязательно** имеет поставщика; у поставщика может не быть партий |
| 6 | Поставка | Закупка — Партия | 1:M | Партия **обязательно** поступает в рамках закупки; закупка содержит минимум одну партию |
| 7 | Оформляет (закупки) | Сотрудник — Закупка | 1:M | Закупка **обязательно** оформлена сотрудником; сотрудник может не оформлять закупок |
| 8 | Оформляет (продажи) | Сотрудник — Продажа | 1:M | Продажа **обязательно** оформлена сотрудником; сотрудник может не оформлять продаж |
| 9 | Продаётся | Продажа — Партия | M:N | Продажа включает **минимум одну** партию; партия может быть ещё не продана (необязательно). Атрибут связи: количество |

---

## 4. Реляционная модель

Обозначения: **PK** — первичный ключ, **FK** — внешний ключ.

### manufacturer (Производитель)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| name | VARCHAR(100) | |
| country | VARCHAR(60) | |

### medicine (Лекарство)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| name | VARCHAR(100) | |
| annotation | TEXT | |
| active_substance | VARCHAR(150) | |
| price | NUMERIC(10,2) | |
| quantity | INTEGER | |
| manufacturer_id | INTEGER | FK → manufacturer(id) |

### section (Раздел)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| name | VARCHAR(100) | |

### disease (Болезнь)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| name | VARCHAR(100) | |

### medicine_section (Лекарство — Раздел)

| Атрибут | Тип | Ключ |
|---|---|---|
| medicine_id | INTEGER | PK, FK → medicine(id) |
| section_id | INTEGER | PK, FK → section(id) |

### medicine_disease (Лекарство — Болезнь)

| Атрибут | Тип | Ключ |
|---|---|---|
| medicine_id | INTEGER | PK, FK → medicine(id) |
| disease_id | INTEGER | PK, FK → disease(id) |

### supplier (Поставщик)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| full_name | VARCHAR(150) | |

### employee (Сотрудник)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| full_name | VARCHAR(150) | |

### purchase (Закупка)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| purchase_date | DATE | |
| total | NUMERIC(12,2) | |
| units_count | INTEGER | |
| employee_id | INTEGER | FK → employee(id) |

### sale (Продажа)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| sale_date | DATE | |
| total | NUMERIC(12,2) | |
| employee_id | INTEGER | FK → employee(id) |

### batch (Партия)

| Атрибут | Тип | Ключ |
|---|---|---|
| id | INTEGER | PK |
| quantity | INTEGER | |
| total | NUMERIC(12,2) | |
| expiry_date | DATE (может быть NULL) | |
| medicine_id | INTEGER | FK → medicine(id) |
| supplier_id | INTEGER | FK → supplier(id) |
| purchase_id | INTEGER | FK → purchase(id) |

### sale_batch (Продажа — Партия)

Таблица связи M:N «Продаётся».

| Атрибут | Тип | Ключ |
|---|---|---|
| sale_id | INTEGER | PK, FK → sale(id) |
| batch_id | INTEGER | PK, FK → batch(id) |
| quantity | INTEGER | |

---


-- Удаление таблиц (сначала зависимые)
DROP TABLE IF EXISTS sale_batch;
DROP TABLE IF EXISTS batch;
DROP TABLE IF EXISTS medicine_disease;
DROP TABLE IF EXISTS medicine_section;
DROP TABLE IF EXISTS sale;
DROP TABLE IF EXISTS purchase;
DROP TABLE IF EXISTS medicine;
DROP TABLE IF EXISTS manufacturer;
DROP TABLE IF EXISTS [section];
DROP TABLE IF EXISTS disease;
DROP TABLE IF EXISTS supplier;
DROP TABLE IF EXISTS employee;
GO

-- Справочники
CREATE TABLE manufacturer (
    id      INT IDENTITY(1,1) PRIMARY KEY,
    name    NVARCHAR(100) NOT NULL UNIQUE,
    country NVARCHAR(60)  NULL
);

CREATE TABLE [section] (
    id   INT IDENTITY(1,1) PRIMARY KEY,
    name NVARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE disease (
    id   INT IDENTITY(1,1) PRIMARY KEY,
    name NVARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE supplier (
    id        INT IDENTITY(1,1) PRIMARY KEY,
    full_name NVARCHAR(150) NOT NULL
);

CREATE TABLE employee (
    id        INT IDENTITY(1,1) PRIMARY KEY,
    full_name NVARCHAR(150) NOT NULL
);

-- Лекарство
CREATE TABLE medicine (
    id               INT IDENTITY(1,1) PRIMARY KEY,
    name             NVARCHAR(100)  NOT NULL,
    annotation       NVARCHAR(MAX)  NOT NULL,
    active_substance NVARCHAR(150)  NOT NULL,
    price            DECIMAL(10,2)  NOT NULL CHECK (price >= 0),
    quantity         INT            NOT NULL DEFAULT 0 CHECK (quantity >= 0),
    manufacturer_id  INT            NOT NULL,
    CONSTRAINT FK_medicine_manufacturer
        FOREIGN KEY (manufacturer_id) REFERENCES manufacturer(id)
);

-- Связи M:N
CREATE TABLE medicine_section (
    medicine_id INT NOT NULL,
    section_id  INT NOT NULL,
    CONSTRAINT PK_medicine_section PRIMARY KEY (medicine_id, section_id),
    CONSTRAINT FK_ms_medicine FOREIGN KEY (medicine_id) REFERENCES medicine(id) ON DELETE CASCADE,
    CONSTRAINT FK_ms_section  FOREIGN KEY (section_id)  REFERENCES [section](id) ON DELETE CASCADE
);

CREATE TABLE medicine_disease (
    medicine_id INT NOT NULL,
    disease_id  INT NOT NULL,
    CONSTRAINT PK_medicine_disease PRIMARY KEY (medicine_id, disease_id),
    CONSTRAINT FK_md_medicine FOREIGN KEY (medicine_id) REFERENCES medicine(id) ON DELETE CASCADE,
    CONSTRAINT FK_md_disease  FOREIGN KEY (disease_id)  REFERENCES disease(id) ON DELETE CASCADE
);

-- Закупка и продажа
CREATE TABLE purchase (
    id            INT IDENTITY(1,1) PRIMARY KEY,
    purchase_date DATE          NOT NULL,
    total         DECIMAL(12,2) NOT NULL CHECK (total >= 0),
    units_count   INT           NOT NULL CHECK (units_count > 0),
    employee_id   INT           NOT NULL,
    CONSTRAINT FK_purchase_employee FOREIGN KEY (employee_id) REFERENCES employee(id)
);

CREATE TABLE sale (
    id          INT IDENTITY(1,1) PRIMARY KEY,
    sale_date   DATE          NOT NULL,
    total       DECIMAL(12,2) NOT NULL CHECK (total >= 0),
    employee_id INT           NOT NULL,
    CONSTRAINT FK_sale_employee FOREIGN KEY (employee_id) REFERENCES employee(id)
);

-- Партия
CREATE TABLE batch (
    id          INT IDENTITY(1,1) PRIMARY KEY,
    quantity    INT           NOT NULL CHECK (quantity > 0),
    total       DECIMAL(12,2) NOT NULL CHECK (total >= 0),
    expiry_date DATE          NULL,
    medicine_id INT           NOT NULL,
    supplier_id INT           NOT NULL,
    purchase_id INT           NOT NULL,
    CONSTRAINT FK_batch_medicine FOREIGN KEY (medicine_id) REFERENCES medicine(id),
    CONSTRAINT FK_batch_supplier FOREIGN KEY (supplier_id) REFERENCES supplier(id),
    CONSTRAINT FK_batch_purchase FOREIGN KEY (purchase_id) REFERENCES purchase(id)
);

-- Продажа - Партия (M:N, атрибут связи: количество)
CREATE TABLE sale_batch (
    sale_id  INT NOT NULL,
    batch_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    CONSTRAINT PK_sale_batch PRIMARY KEY (sale_id, batch_id),
    CONSTRAINT FK_sb_sale  FOREIGN KEY (sale_id)  REFERENCES sale(id) ON DELETE CASCADE,
    CONSTRAINT FK_sb_batch FOREIGN KEY (batch_id) REFERENCES batch(id)
);
GO













INSERT INTO manufacturer (name, country) VALUES (N'Bayer', N'Германия');
INSERT INTO employee (full_name) VALUES (N'Иванов И.И.');
INSERT INTO supplier (full_name) VALUES (N'ООО Фармснаб');
INSERT INTO medicine (name, annotation, active_substance, price, quantity, manufacturer_id)
VALUES (N'Аспирин', N'Жаропонижающее', N'Ацетилсалициловая кислота', 150.00, 100, 1);
INSERT INTO purchase (purchase_date, total, units_count, employee_id)
VALUES ('2026-12-01', 10000, 100, 1);
INSERT INTO batch (quantity, total, expiry_date, medicine_id, supplier_id, purchase_id)
VALUES (100, 10000, '2028-12-01', 1, 1, 1);
INSERT INTO sale (sale_date, total, employee_id) VALUES ('2026-12-05', 450, 1);
INSERT INTO sale_batch (sale_id, batch_id, quantity) VALUES (1, 1, 3);

SELECT * FROM sale_batch;
