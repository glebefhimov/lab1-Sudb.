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
Лабораторная работа №2
 Создание базы данных:
 
 -- Удаление таблиц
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

Заполнение таблиц:

-- Очистка 
DELETE FROM sale_batch;
DELETE FROM batch;
DELETE FROM medicine_disease;
DELETE FROM medicine_section;
DELETE FROM sale;
DELETE FROM purchase;
DELETE FROM medicine;
DELETE FROM manufacturer;
DELETE FROM [section];
DELETE FROM disease;
DELETE FROM supplier;
DELETE FROM employee;

-- Производители
SET IDENTITY_INSERT manufacturer ON;
INSERT INTO manufacturer (id, name, country) VALUES
(1,  N'Байер',          N'Германия'),
(2,  N'Санофи',         N'Франция'),
(3,  N'Пфайзер',        N'США'),
(4,  N'Гедеон Рихтер',  N'Венгрия'),
(5,  N'КРКА',           N'Словения'),
(6,  N'Тева',           N'Израиль'),
(7,  N'Фармстандарт',   N'Россия'),
(8,  N'Валента Фарм',   N'Россия'),
(9,  N'Нижфарм',        N'Россия'),
(10, N'Берлин-Хеми',    N'Германия');
SET IDENTITY_INSERT manufacturer OFF;

-- Разделы
SET IDENTITY_INSERT [section] ON;
INSERT INTO [section] (id, name) VALUES
(1,  N'Антибиотики'),
(2,  N'Антивирусные'),
(3,  N'Витамины'),
(4,  N'Обезболивающие'),
(5,  N'Жаропонижающие'),
(6,  N'Противоаллергические'),
(7,  N'Сердечно-сосудистые'),
(8,  N'Желудочно-кишечные'),
(9,  N'Противогрибковые'),
(10, N'Успокоительные');
SET IDENTITY_INSERT [section] OFF;

-- Болезни
SET IDENTITY_INSERT disease ON;
INSERT INTO disease (id, name) VALUES
(1,  N'Грипп'),
(2,  N'ОРВИ'),
(3,  N'Ангина'),
(4,  N'Бронхит'),
(5,  N'Аллергический ринит'),
(6,  N'Гастрит'),
(7,  N'Язвенная болезнь'),
(8,  N'Кандидоз'),
(9,  N'Герпес'),
(10, N'Ишемическая болезнь сердца'),
(11, N'Головная боль'),
(12, N'Авитаминоз');
SET IDENTITY_INSERT disease OFF;

-- Поставщики
SET IDENTITY_INSERT supplier ON;
INSERT INTO supplier (id, full_name) VALUES
(1,  N'Иванов Сергей Петрович'),
(2,  N'Петров Алексей Николаевич'),
(3,  N'Сидорова Мария Андреевна'),
(4,  N'Кузьмин Владимир Олегович'),
(5,  N'Орлова Екатерина Дмитриевна'),
(6,  N'Фёдоров Павел Иванович'),
(7,  N'Николаева Ирина Сергеевна'),
(8,  N'Захаров Михаил Юрьевич'),
(9,  N'Громова Светлана Викторовна'),
(10, N'Беляев Константин Андреевич');
SET IDENTITY_INSERT supplier OFF;

-- Сотрудники (1-5 оформляют закупки, 6-10 работают на кассе)
SET IDENTITY_INSERT employee ON;
INSERT INTO employee (id, full_name) VALUES
(1,  N'Смирнова Ольга Ивановна'),
(2,  N'Кузнецов Дмитрий Сергеевич'),
(3,  N'Попова Елена Викторовна'),
(4,  N'Васильев Андрей Николаевич'),
(5,  N'Новикова Марина Александровна'),
(6,  N'Морозов Игорь Павлович'),
(7,  N'Волкова Татьяна Михайловна'),
(8,  N'Соколов Артём Денисович'),
(9,  N'Лебедева Анна Сергеевна'),
(10, N'Козлова Наталья Петровна');
SET IDENTITY_INSERT employee OFF;

-- Лекарства 
SET IDENTITY_INSERT medicine ON;
INSERT INTO medicine (id, name, annotation, active_substance, price, quantity, manufacturer_id) VALUES
(1,  N'Аспирин',               N'Обезболивающее, жаропонижающее и противовоспалительное средство.', N'Ацетилсалициловая кислота', 180.00, 174, 1),
(2,  N'Но-шпа',                N'Спазмолитик, снимает спазмы гладкой мускулатуры.',                  N'Дротаверин',                260.00, 136, 2),
(3,  N'Дифлюкан',              N'Противогрибковое средство для лечения кандидоза.',                  N'Флуконазол',                520.00,  38, 3),
(4,  N'Цетиризин',             N'Антигистаминное средство при аллергических реакциях.',              N'Цетиризин',                 230.00,  67, 4),
(5,  N'Амоксициллин',          N'Антибиотик пенициллинового ряда широкого спектра действия.',        N'Амоксициллин',              310.00,  58, 5),
(6,  N'Омепразол',             N'Снижает кислотность желудочного сока.',                             N'Омепразол',                 150.00, 117, 6),
(7,  N'Арбидол',               N'Противовирусное средство при гриппе и ОРВИ.',                       N'Умифеновир',                640.00,  86, 7),
(8,  N'Ацикловир',             N'Противовирусное средство при герпетических инфекциях.',             N'Ацикловир',                 120.00,  89, 8),
(9,  N'Парацетамол',           N'Жаропонижающее и обезболивающее средство.',                         N'Парацетамол',                60.00, 336, 9),
(10, N'Мезим форте',           N'Ферментный препарат, улучшает пищеварение.',                        N'Панкреатин',                290.00,  59, 10),
(11, N'Аскорбиновая кислота',  N'Витамин C, повышает сопротивляемость организма.',                   N'Аскорбиновая кислота',       60.00, 298, 9),
(12, N'Плавикс',               N'Антиагрегант, предотвращает образование тромбов.',                  N'Клопидогрел',               780.00,  29, 2);
SET IDENTITY_INSERT medicine OFF;

-- Лекарство - Раздел
INSERT INTO medicine_section (medicine_id, section_id) VALUES
(1,4),(1,5),(2,4),(2,8),(3,9),(4,6),(5,1),(6,8),
(7,2),(8,2),(9,4),(9,5),(10,8),(11,3),(12,7);

-- Лекарство - Болезнь
INSERT INTO medicine_disease (medicine_id, disease_id) VALUES
(1,1),(1,2),(1,11),(2,6),(3,8),(4,5),(5,3),(5,4),(6,6),(6,7),
(7,1),(7,2),(8,9),(9,1),(9,2),(9,11),(10,6),(11,12),(11,2),(12,10);

-- Закупки 
SET IDENTITY_INSERT purchase ON;
INSERT INTO purchase (id, purchase_date, total, units_count, employee_id) VALUES
(1,  '2026-09-05', 19000.00, 300, 1),
(2,  '2026-09-12', 13600.00,  80, 2),
(3,  '2026-09-19', 12000.00,  60, 1),
(4,  '2026-09-26', 27800.00, 140, 3),
(5,  '2026-10-03', 14000.00,  40, 2),
(6,  '2026-10-10',  9800.00,  70, 4),
(7,  '2026-10-17', 10800.00, 120, 1),
(8,  '2026-10-24', 11400.00,  60, 3),
(9,  '2026-10-31', 10500.00, 300, 5),
(10, '2026-11-07', 15600.00,  30, 2),
(11, '2026-11-14', 14800.00, 230, 4),
(12, '2026-11-21', 27400.00, 100, 1);
SET IDENTITY_INSERT purchase OFF;

-- Партии 
SET IDENTITY_INSERT batch ON;
INSERT INTO batch (id, quantity, total, expiry_date, medicine_id, supplier_id, purchase_id) VALUES
(1,  100, 11000.00, '2028-06-30', 1,  1,  1),
(2,  200,  8000.00, '2028-03-31', 9,  1,  1),
(3,   80, 13600.00, '2028-09-30', 2,  2,  2),
(4,   60, 12000.00, '2027-12-31', 5,  3,  3),
(5,   50, 21500.00, '2028-05-31', 7,  4,  4),
(6,   90,  6300.00, '2028-02-28', 8,  4,  4),
(7,   40, 14000.00, '2029-01-31', 3,  5,  5),
(8,   70,  9800.00, '2028-08-31', 4,  6,  6),
(9,  120, 10800.00, '2028-04-30', 6,  7,  7),
(10,  60, 11400.00, '2028-10-31', 10, 8,  8),
(11, 300, 10500.00, '2027-11-30', 11, 9,  9),
(12,  30, 15600.00, '2028-12-31', 12, 10, 10),
(13,  80,  8800.00, '2028-11-30', 1,  2,  11),
(14, 150,  6000.00, '2027-10-31', 9,  3,  11),
(15,  40, 17200.00, '2028-07-31', 7,  5,  12),
(16,  60, 10200.00, '2028-06-30', 2,  6,  12);
SET IDENTITY_INSERT batch OFF;

-- Продажи 
SET IDENTITY_INSERT sale ON;
INSERT INTO sale (id, sale_date, total, employee_id) VALUES
(1,  '2026-10-01',  570.00, 6),
(2,  '2026-10-02',  570.00, 7),
(3,  '2026-10-05',  310.00, 6),
(4,  '2026-10-08', 1400.00, 8),
(5,  '2026-10-12',  520.00, 7),
(6,  '2026-10-15',  740.00, 9),
(7,  '2026-10-20',  480.00, 6),
(8,  '2026-10-27',  810.00, 10),
(9,  '2026-11-03',  620.00, 8),
(10, '2026-11-11', 1940.00, 7),
(11, '2026-11-18',  680.00, 9),
(12, '2026-12-02', 1130.00, 6);
SET IDENTITY_INSERT sale OFF;

-- Продажа - Партия 
INSERT INTO sale_batch (sale_id, batch_id, quantity) VALUES
(1,1,2),(1,2,3),
(2,3,1),(2,4,1),
(3,4,1),
(4,5,2),(4,6,1),
(5,7,1),
(6,8,2),(6,2,4),
(7,9,2),(7,1,1),
(8,10,1),(8,7,1),
(9,2,5),(9,11,2),(9,9,1),
(10,5,1),(10,3,2),(10,12,1),
(11,13,3),(11,14,2),
(12,15,1),(12,16,1),(12,8,1);
GO


Лабораторная работа №3
3.1

USE Apteka;
GO
--1.1
-- Лекарства: сначала дорогие (по убыванию цены), при равной цене по названию (А-Я)
SELECT id, name, price, quantity
FROM medicine
ORDER BY price DESC, name ASC;

--1.2
-- а) дорогие лекарства, которых осталось мало
SELECT name, price, quantity
FROM medicine
WHERE price > 200 AND quantity < 100;
-- б) партии со сроком годности в первом полугодии 2028 года
SELECT id, medicine_id, quantity, expiry_date
FROM batch
WHERE expiry_date BETWEEN '2028-01-01' AND '2028-06-30';
-- в) производители из России или Германии
SELECT id, name, country
FROM manufacturer
WHERE country IN (N'Россия', N'Германия');

--1.3
--а) Без группировки: общая статистика по лекарствам
SELECT COUNT(*)   AS medicines_count,
       MIN(price) AS min_price,
       MAX(price) AS max_price,
       CAST(AVG(price) AS DECIMAL(10,2)) AS avg_price
FROM medicine;
--б) С группировкой: число и средняя цена лекарств по производителям
SELECT manufacturer_id,
       COUNT(*)   AS medicines_count,
       CAST(AVG(price) AS DECIMAL(10,2)) AS avg_price
FROM medicine
GROUP BY manufacturer_id
ORDER BY manufacturer_id;
--в) С группировкой и HAVING: кассиры, продавшие более чем на 1500
SELECT employee_id,
       COUNT(*)   AS sales_count,
       SUM(total) AS sales_sum
FROM sale
GROUP BY employee_id
HAVING SUM(total) > 1500;

--1.4
--а) ROLLUP по двум столбцам: количество единиц в партиях по поставщикам и лекарствам
-- (NULL в столбце = итоговая строка: по поставщику или общий итог)
SELECT supplier_id, medicine_id,
       SUM(quantity) AS units,
       SUM(total)    AS cost
FROM batch
GROUP BY ROLLUP (supplier_id, medicine_id);
--б) CUBE по двум столбцам: продажи по кассирам и месяцам (все комбинации итогов)
SELECT employee_id,
       MONTH(sale_date) AS sale_month,
       SUM(total)       AS sales_sum
FROM sale
GROUP BY CUBE (employee_id, MONTH(sale_date));
--в) GROUP BY ALL: в результате остаются и кассиры, у которых нет продаж > 1000 (сумма NULL)
-- ВНИМАНИЕ: ALL считается устаревшим, в новых версиях может выдать ошибку
SELECT employee_id, SUM(total) AS sales_sum
FROM sale
WHERE total > 1000
GROUP BY ALL employee_id;


--1.5
-- а) лекарства, в названии которых нет «ин»
SELECT id, name
FROM medicine
WHERE name NOT LIKE N'%ин%';

-- б) производители без «фарм» в названии
SELECT id, name
FROM manufacturer
WHERE name NOT LIKE N'%фарм%';
