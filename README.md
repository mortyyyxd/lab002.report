# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація

- **Здобувач освіти:** Пахольчук Максим
- **Група:** ІПЗ-33
- **Обраний рівень складності:** 2

Усі запити виконано в SQL Editor Supabase на навчальній базі «ТехноМарт».

---

# Рівень 1

## 1. З'єднання таблиць

### Завдання 1.1. INNER JOIN: товари з категоріями та постачальниками

```sql
-- Список товарів разом із назвою категорії та постачальника
SELECT
    p.product_name,
    c.category_name,
    s.company_name AS supplier_name,
    p.unit_price
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
INNER JOIN suppliers  s ON p.supplier_id = s.supplier_id
ORDER BY c.category_name, p.product_name;
```


**Пояснення:** таблицю `products` з'єднано з довідниками `categories` і `suppliers` за зовнішніми ключами. `INNER JOIN` залишає лише ті товари, для яких знайшлося відповідне значення в обох довідниках. Товар без категорії або без постачальника у вибірку не потрапить.

### Завдання 1.2. LEFT JOIN: клієнти з кількістю замовлень

```sql
-- Скільки замовлень зробив кожен клієнт (включно з тими, хто не замовляв)
SELECT
    c.contact_name,
    c.customer_type,
    r.region_name,
    COUNT(o.order_id) AS order_count
FROM customers c
LEFT JOIN orders  o ON c.customer_id = o.customer_id
LEFT JOIN regions r ON c.region_id   = r.region_id
GROUP BY c.customer_id, c.contact_name, c.customer_type, r.region_name
ORDER BY order_count DESC;
```

**Пояснення:** `LEFT JOIN` зберігає всі рядки лівої таблиці `customers`, навіть якщо в `orders` немає відповідних записів: тоді поля правої таблиці дорівнюють `NULL`. `COUNT(o.order_id)` рахує лише не-NULL значення, тому для клієнта без замовлень дає 0. `INNER JOIN` взагалі прибрав би таких клієнтів зі звіту.

### Завдання 1.3. Множинне з'єднання: деталі замовлень

```sql
-- Рядки замовлень: клієнт, товар, категорія, кількість і сума з урахуванням знижки
SELECT
    o.order_id,
    o.order_date,
    cu.contact_name AS customer_name,
    p.product_name,
    cat.category_name,
    oi.quantity,
    oi.unit_price,
    ROUND(oi.quantity * oi.unit_price * (1 - oi.discount), 2) AS line_total
FROM orders o
JOIN customers   cu  ON o.customer_id = cu.customer_id
JOIN order_items oi  ON o.order_id    = oi.order_id
JOIN products    p   ON oi.product_id = p.product_id
JOIN categories  cat ON p.category_id = cat.category_id
ORDER BY o.order_date DESC, o.order_id;
```
**Аналіз складності:** запит з'єднує п'ять таблиць ланцюжком: замовлення → клієнт, замовлення → позиції замовлення → товар → категорія. Ключова таблиця тут `order_items`: вона зв'язує замовлення з товарами (зв'язок «багато до багатьох»). Сума рядка рахується як `кількість × ціна × (1 − знижка)`.

## 2. Агрегатні функції

### Завдання 2.1. Статистика товарів за категоріями

```sql
-- Кількість товарів, середня, мінімальна та максимальна ціна в кожній категорії
SELECT
    c.category_name,
    COUNT(p.product_id)        AS product_count,
    ROUND(AVG(p.unit_price), 2) AS avg_price,
    MIN(p.unit_price)          AS min_price,
    MAX(p.unit_price)          AS max_price
FROM categories c
LEFT JOIN products p ON c.category_id = p.category_id
GROUP BY c.category_id, c.category_name
ORDER BY product_count DESC;
```

**Пояснення:** дані згруповано за категоріями, для кожної обчислено 4 агрегати. `LEFT JOIN` потрібен, щоб порожні категорії теж були у звіті (з нулем товарів).

### Завдання 2.2. Продажі за регіонами з HAVING

```sql
-- Регіони, де виручка від доставлених замовлень перевищила 50 000 грн
SELECT
    r.region_name,
    COUNT(DISTINCT o.order_id) AS delivered_orders_count,
    ROUND(SUM(oi.quantity * oi.unit_price * (1 - oi.discount)), 2) AS total_revenue
FROM orders o
JOIN order_items oi ON o.order_id      = oi.order_id
JOIN regions     r  ON o.ship_region_id = r.region_id
WHERE o.order_status = 'delivered'          -- фільтр рядків до групування
GROUP BY r.region_id, r.region_name
HAVING SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) > 50000  -- фільтр груп
ORDER BY total_revenue DESC;
```

**Пояснення:** `WHERE` відбирає окремі рядки (лише доставлені замовлення) до групування, а `HAVING` відсіює вже готові групи за агрегатом. Умову на `SUM` у `WHERE` написати не можна, бо на цьому етапі суми ще немає. `COUNT(DISTINCT order_id)` потрібен, бо через з'єднання з `order_items` одне замовлення зустрічається кілька разів.

### Завдання 2.3. Постачальники з понад 2 товарами

```sql
-- Постачальники, які постачають більше двох товарів
SELECT
    s.company_name,
    s.city,
    COUNT(p.product_id) AS products_supplied
FROM suppliers s
JOIN products p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name, s.city
HAVING COUNT(p.product_id) > 2
ORDER BY products_supplied DESC;
```

**Пояснення:** після групування за постачальником `HAVING` залишає лише тих, у кого більше двох товарів.

## 3. Базові підзапити

### Завдання 3.1. Товари з ціною вище середньої по категорії

```sql
-- Корельований підзапит: середня ціна рахується для категорії кожного товару
SELECT
    p.product_name,
    p.unit_price,
    c.category_name
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
)
ORDER BY c.category_name, p.unit_price DESC;
```

**Пояснення:** підзапит корельований, тобто посилається на зовнішній рядок (`p.category_id`). Для кожного товару СУБД порівнює його ціну із середньою ціною саме його категорії.

### Завдання 3.2. Клієнти із замовленнями у 2024 році

```sql
-- Клієнти, які мали хоча б одне замовлення у 2024 році
SELECT customer_id, contact_name, city, customer_type
FROM customers
WHERE customer_id IN (
    SELECT customer_id
    FROM orders
    WHERE order_date >= '2024-01-01'
      AND order_date <  '2025-01-01'   -- верхня межа виключна: безпечно і для date, і для timestamp
)
ORDER BY contact_name;
```

**Пояснення:** підзапит повертає список ідентифікаторів клієнтів із замовленнями за 2024 рік, а зовнішній запит показує їхні дані. Діапазон записано через `>=` і `<`, щоб не втратити замовлення 31 грудня, якщо `order_date` має тип `timestamp`.

### Завдання 3.3. Товари із загальною кількістю продажів

```sql
-- Скільки одиниць кожного товару продано в доставлених замовленнях
SELECT
    p.product_id,
    p.product_name,
    p.unit_price,
    COALESCE((
        SELECT SUM(oi.quantity)
        FROM order_items oi
        JOIN orders o ON oi.order_id = o.order_id
        WHERE oi.product_id = p.product_id
          AND o.order_status = 'delivered'
    ), 0) AS total_units_sold
FROM products p
ORDER BY total_units_sold DESC;
```

**Пояснення:** підзапит у списку `SELECT` рахує продані одиниці для кожного товару. Якщо продажів не було, `SUM` повертає `NULL`, і `COALESCE` замінює його на 0.

---

# Рівень 2

## 4. Складні з'єднання

### Завдання 4.1. RIGHT JOIN: аналіз категорій і товарів

```sql
-- Усі категорії (права таблиця), навіть без товарів
SELECT
    c.category_name,
    COUNT(p.product_id) AS products_count,
    COALESCE(ROUND(AVG(p.unit_price), 2), 0) AS avg_price
FROM products p
RIGHT JOIN categories c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY products_count DESC;
```

**Пояснення:** `RIGHT JOIN` зберігає всі рядки правої таблиці `categories`. Для категорій без товарів `AVG` повертає `NULL`, який `COALESCE` замінює на 0. Результат такий самий, як у `LEFT JOIN` із поміняними місцями таблицями, тому на практиці частіше пишуть `LEFT JOIN`.

### Завдання 4.2. Self-join: співробітники та їхні керівники

```sql
-- Таблиця employees з'єднується сама із собою: reports_to вказує на employee_id керівника
SELECT
    e1.first_name || ' ' || e1.last_name AS employee,
    e1.title AS employee_title,
    COALESCE(e2.first_name || ' ' || e2.last_name, 'Немає (керівник компанії)') AS manager,
    COALESCE(e2.title, '—') AS manager_title
FROM employees e1
LEFT JOIN employees e2 ON e1.reports_to = e2.employee_id
ORDER BY e2.last_name NULLS FIRST, e1.last_name;
```

**Пояснення:** одна й та сама таблиця використовується двічі під різними псевдонімами: `e1` як працівник, `e2` як його керівник. `LEFT JOIN` потрібен, щоб не втратити співробітника без керівника (у нього `reports_to IS NULL`). `NULLS FIRST` виводить такого працівника першим.

## 5. Віконні функції

### Завдання 5.1. Ранжування товарів за ціною в межах категорій

```sql
-- Три способи нумерації товарів у категорії за спаданням ціни
SELECT
    c.category_name,
    p.product_name,
    p.unit_price,
    ROW_NUMBER() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS row_num,
    RANK()       OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_rank,
    DENSE_RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_dense_rank
FROM products p
JOIN categories c ON p.category_id = c.category_id
ORDER BY c.category_name, p.unit_price DESC;
```

**Пояснення:** `PARTITION BY` ділить рядки на групи (категорії) без їх згортання, на відміну від `GROUP BY`. Різниця функцій видна на товарах з однаковою ціною: `ROW_NUMBER` дає унікальні номери, `RANK` дає однаковий ранг і пропускає наступні номери (1, 1, 3), `DENSE_RANK` теж дає однаковий ранг, але без пропусків (1, 1, 2).

### Завдання 5.2. Порівняння замовлень з попередніми датами

```sql
-- Для кожного клієнта: дата попереднього та наступного замовлення і пауза між ними
SELECT
    customer_id,
    order_id,
    order_date,
    freight,
    LAG(order_date)  OVER (PARTITION BY customer_id ORDER BY order_date) AS prev_order_date,
    LEAD(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS next_order_date,
    order_date - LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) AS days_since_last_order
FROM orders
ORDER BY customer_id, order_date;
```

**Пояснення:** `LAG` бере значення з попереднього рядка вікна, `LEAD` з наступного. Вікно задано окремо для кожного клієнта (`PARTITION BY customer_id`) і впорядковано за датою. Для першого замовлення клієнта попередньої дати немає, тому там `NULL`. Різниця дат показує, через скільки днів клієнт зробив повторне замовлення.

---

# Аналіз продуктивності

## Дослідження плану виконання

Для аналізу взято запит 3.1 (корельований підзапит):

```sql
EXPLAIN ANALYZE
SELECT p.product_name, p.unit_price, c.category_name
FROM products p
INNER JOIN categories c ON p.category_id = c.category_id
WHERE p.unit_price > (
    SELECT AVG(p2.unit_price)
    FROM products p2
    WHERE p2.category_id = p.category_id
);
```

## Створені індекси

**Індекс 1**
```sql
CREATE INDEX idx_products_cat_price ON products(category_id, unit_price);
```
**Обґрунтування:** запити часто фільтрують і групують товари за категорією та порівнюють ціни всередині неї (підзапит 3.1, статистика 2.1, віконні функції 5.1). Складений індекс за (`category_id`, `unit_price`) дозволяє знаходити товари категорії вже впорядкованими за ціною, а іноді обійтися лише індексом, не читаючи таблицю.

**Індекс 2**
```sql
CREATE INDEX idx_orders_customer_status ON orders(customer_id, order_status);
```
**Обґрунтування:** запити до замовлень зазвичай шукають замовлення конкретного клієнта, часто з фільтром за статусом (наприклад, `delivered`). Індекс прискорює пошук за `customer_id` і додатково звужує вибірку за статусом.

---

# Порівняльний аналіз

**Завдання:** знайти топ-5 найдорожчих товарів у кожній категорії (за різними значеннями ціни).

### Підхід 1. Віконна функція

```sql
EXPLAIN ANALYZE
WITH ranked_products AS (
    SELECT
        product_name,
        category_id,
        unit_price,
        DENSE_RANK() OVER (PARTITION BY category_id ORDER BY unit_price DESC) AS rnk
    FROM products
)
SELECT product_name, category_id, unit_price
FROM ranked_products
WHERE rnk <= 5;
```

### Підхід 2. Корельований підзапит

SELECT p1.product_name, p1.category_id, p1.unit_price FROM products p1 WHERE ( SELECT COUNT(DISTINCT p2.unit_price) FROM products p2 WHERE p2.category_id = p1.category_id AND p2.unit_price >= p1.unit_price ) <= 5 ORDER BY p1.category_id, p1.unit_price DESC;

Час виконання:

Віконні функції: ~0.660 ms
Корельований підзапит: ~0.395 ms

**Висновок:** 

Обидва запити повертають однаковий результат, але працюють по-різному. Віконна функція один раз сортує дані по групах і ранжує їх. Корельований підзапит для кожного товару виконує окремий підрахунок по всій його категорії, тому складність зростає приблизно квадратично від розміру категорії. На малій навчальній вибірці різниця в мілісекундах незначна і може бути навіть на користь підзапиту (накладні витрати на сортування вікна, похибка вимірювання), тому по одному запуску робити висновок не можна. На великих таблицях віконні функції масштабуються краще, а запис запиту виходить чіткішим і зручнішим для підтримки.

---

# Висновки

У ході роботи я виконав запити рівнів 1 і 2:
- опанував типи з'єднань: `INNER`, `LEFT`, `RIGHT` та self-join, і зрозумів, що вони по-різному поводяться з рядками без пари;
- використав агрегатні функції із `GROUP BY` і `HAVING` та розібрався, чим `WHERE` відрізняється від `HAVING`;
- написав звичайні та корельовані підзапити;
- застосував віконні функції `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`;
- переглянув план виконання через `EXPLAIN ANALYZE`, створив два індекси та порівняв два підходи до задачі «топ-N у групі».
