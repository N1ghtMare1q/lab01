# Лабораторна робота 1. Робота з СУБД PostgreSQL та основи SQL

## Загальна інформація

**Здобувач освіти:** Мельник Станіслав Павлович

**Група:** ІПЗ-33

**Обраний рівень складності:** 1

## Виконання завдань

Запити виконано в SQL Editor у Supabase на навчальній базі «ТехноМарт».

### 1. Основні SELECT-запити

#### 01. Отримати всі записи з таблиці `customers`

```sql
SELECT * FROM customers;
```

![Результат запиту 01](screenshots/01.png)

#### 02. Вивести тільки назви товарів і їхні ціни

```sql
SELECT product_name, unit_price FROM products;
```

![Результат запиту 02](screenshots/02.png)

#### 03. Показати контактні дані всіх співробітників

```sql
SELECT first_name, last_name, phone, email FROM employees;
```

![Результат запиту 03](screenshots/03.png)

### 2. Прості умови WHERE

#### 04. Знайти всіх клієнтів з міста Київ

```sql
SELECT * FROM customers WHERE city = 'Київ';
```

![Результат запиту 04](screenshots/04.png)

#### 05. Вивести товари, які коштують більше 25 000 грн

```sql
SELECT * FROM products WHERE unit_price > 25000;
```

![Результат запиту 05](screenshots/05.png)

#### 06. Показати всі замовлення зі статусом `delivered`

```sql
SELECT * FROM orders WHERE order_status = 'delivered';
```

![Результат запиту 06](screenshots/06.png)

#### 07. Знайти співробітників, у назві посади яких є «продаж»

```sql
SELECT * FROM employees WHERE title ILIKE '%продаж%';
```

![Результат запиту 07](screenshots/07.png)

### 3. Базове сортування ORDER BY

#### 08. Відсортувати товари за зростанням ціни

```sql
SELECT * FROM products ORDER BY unit_price ASC;
```

![Результат запиту 08](screenshots/08.png)

#### 09. Показати клієнтів за алфавітом за іменем контактної особи

```sql
SELECT * FROM customers ORDER BY contact_name ASC;
```

![Результат запиту 09](screenshots/09.png)

#### 10. Вивести замовлення від найновіших до найстаріших

```sql
SELECT * FROM orders ORDER BY order_date DESC;
```

![Результат запиту 10](screenshots/10.png)

### 4. Обмеження результатів LIMIT

#### 11. Показати 10 найдорожчих товарів

```sql
SELECT * FROM products ORDER BY unit_price DESC LIMIT 10;
```

![Результат запиту 11](screenshots/11.png)

#### 12. Вивести 5 останніх замовлень за датою

```sql
SELECT * FROM orders ORDER BY order_date DESC LIMIT 5;
```

![Результат запиту 12](screenshots/12.png)

#### 13. Отримати перших 8 клієнтів в алфавітному порядку

```sql
SELECT * FROM customers ORDER BY contact_name ASC LIMIT 8;
```

![Результат запиту 13](screenshots/13.png)

## Висновки

Під час лабораторної роботи я виконав 13 запитів до навчальної бази «ТехноМарт» у Supabase. Я навчився вибирати потрібні стовпці за допомогою `SELECT`, відбирати рядки через `WHERE`, сортувати результати за допомогою `ORDER BY` та обмежувати їх кількість через `LIMIT`.

