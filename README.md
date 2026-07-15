# Mon_30057_junior_online-electronics-store-db.
-- ============================================
-- Online Electronics Store Order & Inventory Management System
-- ============================================

-- 1. CUSTOMERS
CREATE TABLE CUSTOMERS (
    customer_id     NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name      VARCHAR2(50) NOT NULL,
    last_name       VARCHAR2(50) NOT NULL,
    email           VARCHAR2(100) NOT NULL UNIQUE,
    phone           VARCHAR2(20),
    address         VARCHAR2(200),
    created_at      DATE DEFAULT SYSDATE NOT NULL
);

-- 2. CATEGORIES
CREATE TABLE CATEGORIES (
    category_id     NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    category_name   VARCHAR2(50) NOT NULL UNIQUE
);

-- 3. PRODUCTS
CREATE TABLE PRODUCTS (
    product_id      NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    category_id     NUMBER NOT NULL,
    product_name    VARCHAR2(100) NOT NULL,
    brand           VARCHAR2(50),
    price           NUMBER(10,2) NOT NULL CHECK (price > 0),
    description     VARCHAR2(500),
    created_at      DATE DEFAULT SYSDATE NOT NULL,
    CONSTRAINT fk_products_category
        FOREIGN KEY (category_id) REFERENCES CATEGORIES(category_id)
);

-- 4. STOCK
CREATE TABLE STOCK (
    stock_id        NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id      NUMBER NOT NULL UNIQUE,
    quantity        NUMBER NOT NULL CHECK (quantity >= 0),
    reorder_level   NUMBER DEFAULT 10 NOT NULL CHECK (reorder_level >= 0),
    last_updated    DATE DEFAULT SYSDATE NOT NULL,
    CONSTRAINT fk_stock_product
        FOREIGN KEY (product_id) REFERENCES PRODUCTS(product_id)
);

-- 5. ORDERS
CREATE TABLE ORDERS (
    order_id        NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id     NUMBER NOT NULL,
    order_date      DATE DEFAULT SYSDATE NOT NULL,
    status          VARCHAR2(20) DEFAULT 'PENDING' NOT NULL
                        CHECK (status IN ('PENDING','SHIPPED','DELIVERED','CANCELLED')),
    shipping_address VARCHAR2(200),
    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id) REFERENCES CUSTOMERS(customer_id)
);

-- 6. ORDER_ITEMS
CREATE TABLE ORDER_ITEMS (
    order_item_id   NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id        NUMBER NOT NULL,
    product_id      NUMBER NOT NULL,
    quantity        NUMBER NOT NULL CHECK (quantity > 0),
    unit_price      NUMBER(10,2) NOT NULL CHECK (unit_price > 0),
    CONSTRAINT fk_orderitems_order
        FOREIGN KEY (order_id) REFERENCES ORDERS(order_id),
    CONSTRAINT fk_orderitems_product
        FOREIGN KEY (product_id) REFERENCES PRODUCTS(product_id)
);

-- 7. PAYMENTS
CREATE TABLE PAYMENTS (
    payment_id      NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id        NUMBER NOT NULL,
    payment_date    DATE DEFAULT SYSDATE NOT NULL,
    amount          NUMBER(10,2) NOT NULL CHECK (amount > 0),
    payment_method  VARCHAR2(20) NOT NULL
                        CHECK (payment_method IN ('CARD','MOBILE_MONEY','CASH','BANK_TRANSFER')),
    payment_status  VARCHAR2(20) DEFAULT 'COMPLETED' NOT NULL
                        CHECK (payment_status IN ('COMPLETED','FAILED','REFUNDED')),
    CONSTRAINT fk_payments_order
        FOREIGN KEY (order_id) REFERENCES ORDERS(order_id)
);

-- 8. PUBLIC_HOLIDAYS + TRIGGER (mandatory business rule)
CREATE TABLE PUBLIC_HOLIDAYS (
    holiday_date    DATE PRIMARY KEY,
    description     VARCHAR2(100)
);

INSERT INTO PUBLIC_HOLIDAYS (holiday_date, description) VALUES (DATE '2026-01-01', 'New Year');
INSERT INTO
