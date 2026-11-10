# SQL & Database Design - Practical Examples
## Real-World Scenarios, Working Queries & Complete Projects

---

## Table of Contents
1. [E-Commerce Database](#e-commerce-database)
2. [Social Media Database](#social-media-database)
3. [Hospital Management System](#hospital-management-system)
4. [Reporting & Analytics Queries](#reporting--analytics-queries)
5. [Complex Query Scenarios](#complex-query-scenarios)
6. [Performance Optimization Cases](#performance-optimization-cases)
7. [Data Migration & ETL](#data-migration--etl)
8. [Real-World SQL Problems](#real-world-sql-problems)

---

# E-Commerce Database

## Complete Schema Design

```sql
-- Categories table
CREATE TABLE categories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    parent_category_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (parent_category_id) REFERENCES categories(id)
);

-- Products table
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category_id INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price > 0),
    cost DECIMAL(10, 2) CHECK (cost > 0),
    stock_quantity INT DEFAULT 0 CHECK (stock_quantity >= 0),
    sku VARCHAR(50) UNIQUE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(id),
    INDEX idx_category (category_id),
    INDEX idx_sku (sku),
    INDEX idx_active (is_active)
);

-- Users table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    phone VARCHAR(20),
    status ENUM('active', 'inactive', 'suspended', 'banned') DEFAULT 'active',
    user_type ENUM('customer', 'vendor', 'admin') DEFAULT 'customer',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP NULL,
    INDEX idx_email (email),
    INDEX idx_status (status),
    INDEX idx_user_type (user_type)
);

-- Addresses table
CREATE TABLE addresses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    address_line1 VARCHAR(255) NOT NULL,
    address_line2 VARCHAR(255),
    city VARCHAR(100) NOT NULL,
    state_province VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100) NOT NULL,
    address_type ENUM('billing', 'shipping', 'home', 'work') DEFAULT 'shipping',
    is_default BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    INDEX idx_user_id (user_id),
    INDEX idx_address_type (address_type)
);

-- Orders table
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_number VARCHAR(50) UNIQUE NOT NULL,
    status ENUM('pending', 'confirmed', 'shipped', 'delivered', 'cancelled', 'refunded') DEFAULT 'pending',
    subtotal DECIMAL(12, 2) NOT NULL,
    tax_amount DECIMAL(10, 2) DEFAULT 0,
    shipping_cost DECIMAL(10, 2) DEFAULT 0,
    discount_amount DECIMAL(10, 2) DEFAULT 0,
    total_amount DECIMAL(12, 2) NOT NULL,
    billing_address_id INT,
    shipping_address_id INT,
    payment_method VARCHAR(50),
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    shipped_at TIMESTAMP NULL,
    delivered_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (billing_address_id) REFERENCES addresses(id),
    FOREIGN KEY (shipping_address_id) REFERENCES addresses(id),
    INDEX idx_user_id (user_id),
    INDEX idx_order_number (order_number),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at)
);

-- Order items table
CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL,
    discount_percent DECIMAL(5, 2) DEFAULT 0,
    line_total DECIMAL(12, 2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id),
    INDEX idx_order_id (order_id),
    INDEX idx_product_id (product_id)
);

-- Reviews table
CREATE TABLE reviews (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    product_id INT NOT NULL,
    order_id INT,
    rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title VARCHAR(200),
    review_text TEXT,
    is_verified BOOLEAN DEFAULT FALSE,
    helpful_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    UNIQUE KEY unique_review (user_id, product_id),
    INDEX idx_product_id (product_id),
    INDEX idx_rating (rating)
);

-- Cart table
CREATE TABLE shopping_carts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Cart items
CREATE TABLE cart_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    cart_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (cart_id) REFERENCES shopping_carts(id) ON DELETE CASCADE,
    FOREIGN KEY (product_id) REFERENCES products(id),
    UNIQUE KEY unique_cart_product (cart_id, product_id),
    INDEX idx_cart_id (cart_id)
);

-- Payments table
CREATE TABLE payments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    amount DECIMAL(12, 2) NOT NULL,
    payment_method VARCHAR(50) NOT NULL,
    transaction_id VARCHAR(100),
    status ENUM('pending', 'completed', 'failed', 'refunded') DEFAULT 'pending',
    refund_amount DECIMAL(12, 2) DEFAULT 0,
    refund_reason VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processed_at TIMESTAMP NULL,
    FOREIGN KEY (order_id) REFERENCES orders(id),
    INDEX idx_order_id (order_id),
    INDEX idx_status (status),
    INDEX idx_transaction_id (transaction_id)
);

-- Inventory log (for tracking stock changes)
CREATE TABLE inventory_logs (
    id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    quantity_change INT NOT NULL,
    reason ENUM('purchase', 'return', 'restock', 'adjustment', 'damage') NOT NULL,
    reference_order_id INT,
    note TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id),
    FOREIGN KEY (reference_order_id) REFERENCES orders(id),
    INDEX idx_product_id (product_id),
    INDEX idx_created_at (created_at)
);
```

## Common E-Commerce Queries

### 1. Product Listings & Search

```sql
-- Get all active products with category, sorted by popularity
SELECT 
    p.id,
    p.name,
    p.price,
    c.name AS category,
    p.stock_quantity,
    ROUND(AVG(r.rating), 2) AS avg_rating,
    COUNT(r.id) AS review_count,
    (p.price - COALESCE(p.cost, 0)) / NULLIF(p.price, 0) * 100 AS margin_percent
FROM products p
LEFT JOIN categories c ON p.category_id = c.id
LEFT JOIN reviews r ON p.id = r.product_id
WHERE p.is_active = TRUE AND c.name IS NOT NULL
GROUP BY p.id
HAVING review_count > 0
ORDER BY review_count DESC, avg_rating DESC
LIMIT 50;

-- Search products with filters
SELECT 
    p.id,
    p.name,
    p.price,
    p.description,
    COUNT(DISTINCT r.id) AS review_count,
    ROUND(AVG(r.rating), 2) AS avg_rating
FROM products p
LEFT JOIN reviews r ON p.id = r.product_id
LEFT JOIN categories c ON p.category_id = c.id
WHERE 
    p.is_active = TRUE
    AND p.price BETWEEN 10 AND 500
    AND (p.name LIKE '%laptop%' OR p.description LIKE '%laptop%')
    AND c.name IN ('Electronics', 'Computers')
GROUP BY p.id
HAVING ROUND(AVG(r.rating), 2) >= 4.0
ORDER BY p.price ASC, avg_rating DESC;

-- Get best sellers in last 30 days
SELECT 
    p.id,
    p.name,
    SUM(oi.quantity) AS units_sold,
    SUM(oi.line_total) AS total_revenue,
    ROUND(AVG(r.rating), 2) AS avg_rating
FROM products p
INNER JOIN order_items oi ON p.id = oi.product_id
INNER JOIN orders o ON oi.order_id = o.id
LEFT JOIN reviews r ON p.id = r.product_id
WHERE 
    o.status IN ('delivered', 'shipped')
    AND o.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY p.id
ORDER BY units_sold DESC
LIMIT 20;
```

### 2. Order Processing

```sql
-- Get recent orders with customer details and items
SELECT 
    o.id,
    o.order_number,
    o.created_at,
    o.status,
    u.username,
    u.email,
    o.total_amount,
    COUNT(oi.id) AS item_count,
    GROUP_CONCAT(p.name SEPARATOR ', ') AS items
FROM orders o
INNER JOIN users u ON o.user_id = u.id
LEFT JOIN order_items oi ON o.id = oi.order_id
LEFT JOIN products p ON oi.product_id = p.id
WHERE o.created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY o.id
ORDER BY o.created_at DESC;

-- Place new order (transaction)
START TRANSACTION;

-- Create order
INSERT INTO orders (user_id, order_number, subtotal, tax_amount, shipping_cost, total_amount, status)
VALUES (1, 'ORD-2024-001', 299.99, 24.00, 10.00, 333.99, 'pending');

SET @order_id = LAST_INSERT_ID();

-- Add order items
INSERT INTO order_items (order_id, product_id, quantity, unit_price, line_total)
VALUES 
    (@order_id, 5, 1, 199.99, 199.99),
    (@order_id, 12, 2, 50.00, 100.00);

-- Update stock
UPDATE products SET stock_quantity = stock_quantity - 1 WHERE id = 5;
UPDATE products SET stock_quantity = stock_quantity - 2 WHERE id = 12;

-- Log inventory changes
INSERT INTO inventory_logs (product_id, quantity_change, reason, reference_order_id)
VALUES 
    (5, -1, 'purchase', @order_id),
    (12, -2, 'purchase', @order_id);

-- Clear cart
DELETE FROM cart_items WHERE cart_id = (SELECT id FROM shopping_carts WHERE user_id = 1);

COMMIT;
```

### 3. Customer Analytics

```sql
-- Get customer lifetime value and purchase patterns
SELECT 
    u.id,
    u.username,
    u.email,
    COUNT(DISTINCT o.id) AS total_orders,
    SUM(o.total_amount) AS lifetime_value,
    ROUND(AVG(o.total_amount), 2) AS avg_order_value,
    MIN(o.created_at) AS first_order_date,
    MAX(o.created_at) AS last_order_date,
    DATEDIFF(MAX(o.created_at), MIN(o.created_at)) AS days_active,
    CASE 
        WHEN SUM(o.total_amount) > 5000 THEN 'VIP'
        WHEN SUM(o.total_amount) > 1000 THEN 'Premium'
        WHEN SUM(o.total_amount) > 500 THEN 'Regular'
        ELSE 'New'
    END AS customer_tier
FROM users u
LEFT JOIN orders o ON u.id = o.user_id AND o.status != 'cancelled'
WHERE u.user_type = 'customer'
GROUP BY u.id
HAVING total_orders > 0
ORDER BY lifetime_value DESC;

-- Identify at-risk customers (not purchased in 90 days)
SELECT 
    u.id,
    u.username,
    u.email,
    MAX(o.created_at) AS last_purchase,
    DATEDIFF(NOW(), MAX(o.created_at)) AS days_since_purchase,
    COUNT(o.id) AS total_orders,
    SUM(o.total_amount) AS lifetime_value
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.user_type = 'customer' AND u.status = 'active'
GROUP BY u.id
HAVING MAX(o.created_at) < DATE_SUB(NOW(), INTERVAL 90 DAY)
ORDER BY days_since_purchase DESC;
```

### 4. Reports & Dashboards

```sql
-- Daily sales report
SELECT 
    DATE(o.created_at) AS order_date,
    COUNT(DISTINCT o.id) AS order_count,
    COUNT(DISTINCT o.user_id) AS unique_customers,
    SUM(o.total_amount) AS total_revenue,
    ROUND(AVG(o.total_amount), 2) AS avg_order_value,
    SUM(p.quantity * (p.unit_price - (SELECT COALESCE(cost, 0) FROM products WHERE id = p.product_id))) AS gross_profit
FROM orders o
LEFT JOIN order_items p ON o.id = p.order_id
WHERE o.status != 'cancelled'
GROUP BY DATE(o.created_at)
ORDER BY order_date DESC;

-- Category performance
SELECT 
    c.name AS category,
    COUNT(DISTINCT o.id) AS order_count,
    SUM(oi.quantity) AS units_sold,
    SUM(oi.line_total) AS category_revenue,
    ROUND(SUM(oi.line_total) / SUM(SUM(oi.line_total)) OVER (), 4) * 100 AS revenue_percentage,
    ROUND(AVG(r.rating), 2) AS avg_rating,
    COUNT(DISTINCT r.id) AS review_count
FROM categories c
LEFT JOIN products p ON c.id = p.category_id
LEFT JOIN order_items oi ON p.id = oi.product_id
LEFT JOIN orders o ON oi.order_id = o.id
LEFT JOIN reviews r ON p.id = r.product_id
WHERE o.status IN ('delivered', 'shipped')
GROUP BY c.id
ORDER BY category_revenue DESC;

-- Top customers by spend (last quarter)
WITH customer_spending AS (
    SELECT 
        u.id,
        u.username,
        u.email,
        SUM(o.total_amount) AS total_spent,
        COUNT(o.id) AS order_count,
        ROUND(AVG(o.total_amount), 2) AS avg_spent,
        ROW_NUMBER() OVER (ORDER BY SUM(o.total_amount) DESC) AS spend_rank
    FROM users u
    INNER JOIN orders o ON u.id = o.user_id
    WHERE 
        o.created_at >= DATE_SUB(CURDATE(), INTERVAL 3 MONTH)
        AND o.status != 'cancelled'
    GROUP BY u.id
)
SELECT 
    spend_rank,
    username,
    email,
    total_spent,
    order_count,
    avg_spent
FROM customer_spending
WHERE spend_rank <= 100
ORDER BY spend_rank;
```

---

# Social Media Database

## Complete Schema

```sql
-- Users table
CREATE TABLE social_users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    display_name VARCHAR(100),
    bio TEXT,
    profile_image_url VARCHAR(500),
    cover_image_url VARCHAR(500),
    location VARCHAR(100),
    website_url VARCHAR(500),
    birth_date DATE,
    is_verified BOOLEAN DEFAULT FALSE,
    is_private BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    last_login TIMESTAMP NULL,
    INDEX idx_username (username),
    INDEX idx_created_at (created_at)
);

-- Followers/Following relationships
CREATE TABLE follows (
    id INT PRIMARY KEY AUTO_INCREMENT,
    follower_id INT NOT NULL,
    following_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (follower_id) REFERENCES social_users(id) ON DELETE CASCADE,
    FOREIGN KEY (following_id) REFERENCES social_users(id) ON DELETE CASCADE,
    UNIQUE KEY unique_follow (follower_id, following_id),
    CHECK (follower_id != following_id),
    INDEX idx_follower_id (follower_id),
    INDEX idx_following_id (following_id)
);

-- Posts
CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    content TEXT NOT NULL,
    post_type ENUM('text', 'image', 'video', 'poll', 'repost') DEFAULT 'text',
    parent_post_id INT,
    is_published BOOLEAN DEFAULT TRUE,
    like_count INT DEFAULT 0,
    comment_count INT DEFAULT 0,
    repost_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES social_users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_post_id) REFERENCES posts(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at),
    INDEX idx_is_published (is_published)
);

-- Post media (images/videos)
CREATE TABLE post_media (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    media_url VARCHAR(500) NOT NULL,
    media_type ENUM('image', 'video') NOT NULL,
    display_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    INDEX idx_post_id (post_id)
);

-- Likes
CREATE TABLE likes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    post_id INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES social_users(id) ON DELETE CASCADE,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    UNIQUE KEY unique_like (user_id, post_id),
    INDEX idx_post_id (post_id)
);

-- Comments
CREATE TABLE comments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    parent_comment_id INT,
    content TEXT NOT NULL,
    like_count INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP NULL,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES social_users(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_comment_id) REFERENCES comments(id) ON DELETE CASCADE,
    INDEX idx_post_id (post_id),
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at)
);

-- Hashtags
CREATE TABLE hashtags (
    id INT PRIMARY KEY AUTO_INCREMENT,
    tag_name VARCHAR(100) NOT NULL UNIQUE,
    post_count INT DEFAULT 0,
    last_used TIMESTAMP,
    INDEX idx_tag_name (tag_name)
);

-- Post-hashtag mapping
CREATE TABLE post_hashtags (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    hashtag_id INT NOT NULL,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    FOREIGN KEY (hashtag_id) REFERENCES hashtags(id),
    UNIQUE KEY unique_post_hashtag (post_id, hashtag_id)
);

-- Messages (DM)
CREATE TABLE messages (
    id INT PRIMARY KEY AUTO_INCREMENT,
    sender_id INT NOT NULL,
    recipient_id INT NOT NULL,
    content TEXT NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    read_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (sender_id) REFERENCES social_users(id) ON DELETE CASCADE,
    FOREIGN KEY (recipient_id) REFERENCES social_users(id) ON DELETE CASCADE,
    INDEX idx_sender_id (sender_id),
    INDEX idx_recipient_id (recipient_id),
    INDEX idx_created_at (created_at)
);

-- Notifications
CREATE TABLE notifications (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    from_user_id INT,
    notification_type ENUM('like', 'comment', 'follow', 'mention', 'repost') NOT NULL,
    post_id INT,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES social_users(id) ON DELETE CASCADE,
    FOREIGN KEY (from_user_id) REFERENCES social_users(id) ON DELETE SET NULL,
    FOREIGN KEY (post_id) REFERENCES posts(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_is_read (is_read),
    INDEX idx_created_at (created_at)
);

-- Blocks
CREATE TABLE blocks (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    blocked_user_id INT NOT NULL,
    reason VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES social_users(id) ON DELETE CASCADE,
    FOREIGN KEY (blocked_user_id) REFERENCES social_users(id) ON DELETE CASCADE,
    UNIQUE KEY unique_block (user_id, blocked_user_id),
    CHECK (user_id != blocked_user_id),
    INDEX idx_user_id (user_id)
);
```

## Social Media Queries

### Feed Generation

```sql
-- Get user's feed (posts from followed users)
SELECT 
    p.id,
    p.content,
    u.username,
    u.display_name,
    u.profile_image_url,
    p.like_count,
    p.comment_count,
    p.repost_count,
    p.created_at,
    EXISTS (SELECT 1 FROM likes WHERE post_id = p.id AND user_id = 1) AS user_liked,
    (SELECT COUNT(*) FROM comments WHERE post_id = p.id) AS actual_comment_count
FROM posts p
INNER JOIN social_users u ON p.user_id = u.id
WHERE 
    p.user_id IN (
        SELECT following_id FROM follows WHERE follower_id = 1
    )
    AND p.is_published = TRUE
    AND p.deleted_at IS NULL
    AND NOT EXISTS (SELECT 1 FROM blocks WHERE (user_id = 1 AND blocked_user_id = p.user_id) OR (user_id = p.user_id AND blocked_user_id = 1))
ORDER BY p.created_at DESC
LIMIT 50;

-- Get trending posts
SELECT 
    p.id,
    p.content,
    u.username,
    p.like_count,
    p.comment_count,
    p.repost_count,
    (p.like_count * 2 + p.comment_count * 3 + p.repost_count * 5) AS engagement_score,
    DATEDIFF(NOW(), p.created_at) AS days_old
FROM posts p
INNER JOIN social_users u ON p.user_id = u.id
WHERE 
    p.is_published = TRUE
    AND p.deleted_at IS NULL
    AND p.created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY)
ORDER BY engagement_score DESC
LIMIT 100;
```

### User Analytics

```sql
-- User profile stats
SELECT 
    u.id,
    u.username,
    u.display_name,
    u.bio,
    (SELECT COUNT(*) FROM follows WHERE following_id = u.id) AS follower_count,
    (SELECT COUNT(*) FROM follows WHERE follower_id = u.id) AS following_count,
    COUNT(DISTINCT p.id) AS post_count,
    SUM(p.like_count) AS total_likes_received,
    AVG(p.like_count) AS avg_likes_per_post,
    COUNT(DISTINCT l.user_id) AS unique_liked_by
FROM social_users u
LEFT JOIN posts p ON u.id = p.user_id
LEFT JOIN likes l ON p.id = l.post_id
WHERE u.id = 1
GROUP BY u.id;

-- Most engaged followers
SELECT 
    f.follower_id,
    u.username,
    u.display_name,
    COUNT(DISTINCT l.id) AS likes_on_my_posts,
    COUNT(DISTINCT c.id) AS comments_on_my_posts,
    ROW_NUMBER() OVER (ORDER BY COUNT(DISTINCT l.id) + COUNT(DISTINCT c.id) DESC) AS engagement_rank
FROM follows f
INNER JOIN social_users u ON f.follower_id = u.id
LEFT JOIN posts p ON p.user_id = 1
LEFT JOIN likes l ON p.id = l.post_id AND l.user_id = f.follower_id
LEFT JOIN comments c ON p.id = c.post_id AND c.user_id = f.follower_id
WHERE f.following_id = 1
GROUP BY f.follower_id
ORDER BY engagement_rank
LIMIT 20;

-- Trending hashtags
SELECT 
    h.tag_name,
    h.post_count,
    h.last_used,
    RANK() OVER (ORDER BY h.post_count DESC) AS rank,
    COUNT(DISTINCT ph.post_id) AS recent_posts_count
FROM hashtags h
LEFT JOIN post_hashtags ph ON h.id = ph.hashtag_id
WHERE h.last_used >= DATE_SUB(NOW(), INTERVAL 7 DAY)
GROUP BY h.id
ORDER BY post_count DESC
LIMIT 50;
```

---

# Hospital Management System

## Complete Schema

```sql
-- Departments
CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    floor INT,
    bed_count INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Doctors
CREATE TABLE doctors (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20),
    license_number VARCHAR(50) UNIQUE NOT NULL,
    specialization VARCHAR(100),
    department_id INT NOT NULL,
    is_available BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

-- Patients
CREATE TABLE patients (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    date_of_birth DATE NOT NULL,
    gender ENUM('M', 'F', 'O'),
    blood_type VARCHAR(5),
    email VARCHAR(100),
    phone VARCHAR(20),
    address TEXT,
    emergency_contact_name VARCHAR(100),
    emergency_contact_phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Appointments
CREATE TABLE appointments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    appointment_date DATETIME NOT NULL,
    status ENUM('scheduled', 'completed', 'cancelled', 'no-show') DEFAULT 'scheduled',
    reason TEXT,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id),
    INDEX idx_appointment_date (appointment_date),
    INDEX idx_status (status)
);

-- Medical records
CREATE TABLE medical_records (
    id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    appointment_id INT,
    diagnosis TEXT NOT NULL,
    treatment TEXT,
    medications TEXT,
    notes TEXT,
    record_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id),
    FOREIGN KEY (appointment_id) REFERENCES appointments(id)
);

-- Prescriptions
CREATE TABLE prescriptions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT NOT NULL,
    doctor_id INT NOT NULL,
    medication_name VARCHAR(200) NOT NULL,
    dosage VARCHAR(100),
    frequency VARCHAR(100),
    duration_days INT,
    quantity INT,
    notes TEXT,
    prescribed_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id)
);

-- Hospital beds
CREATE TABLE beds (
    id INT PRIMARY KEY AUTO_INCREMENT,
    department_id INT NOT NULL,
    bed_number VARCHAR(20) NOT NULL,
    status ENUM('available', 'occupied', 'maintenance') DEFAULT 'available',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (department_id) REFERENCES departments(id),
    UNIQUE KEY unique_bed (department_id, bed_number)
);

-- Admissions
CREATE TABLE admissions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT NOT NULL,
    bed_id INT,
    admission_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    discharge_date TIMESTAMP NULL,
    primary_doctor_id INT NOT NULL,
    reason_for_admission TEXT,
    status ENUM('admitted', 'discharged', 'transferred') DEFAULT 'admitted',
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (bed_id) REFERENCES beds(id),
    FOREIGN KEY (primary_doctor_id) REFERENCES doctors(id)
);

-- Billing
CREATE TABLE bills (
    id INT PRIMARY KEY AUTO_INCREMENT,
    admission_id INT NOT NULL,
    service_type VARCHAR(100),
    amount DECIMAL(10, 2),
    billing_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    paid_date TIMESTAMP NULL,
    status ENUM('pending', 'paid', 'partially_paid') DEFAULT 'pending',
    FOREIGN KEY (admission_id) REFERENCES admissions(id)
);
```

## Hospital Queries

```sql
-- Doctor's daily schedule
SELECT 
    a.id,
    p.first_name,
    p.last_name,
    p.phone,
    a.appointment_date,
    a.status,
    a.reason
FROM appointments a
INNER JOIN patients p ON a.patient_id = p.id
WHERE 
    a.doctor_id = 1
    AND DATE(a.appointment_date) = CURDATE()
    AND a.status != 'cancelled'
ORDER BY a.appointment_date;

-- Patient admission history
SELECT 
    a.id,
    a.admission_date,
    a.discharge_date,
    DATEDIFF(a.discharge_date, a.admission_date) AS length_of_stay,
    d.name AS department,
    doc.first_name,
    doc.last_name,
    a.reason_for_admission,
    a.status
FROM admissions a
INNER JOIN departments d ON a.bed_id IN (SELECT id FROM beds WHERE department_id = d.id)
INNER JOIN doctors doc ON a.primary_doctor_id = doc.id
WHERE a.patient_id = 1
ORDER BY a.admission_date DESC;

-- Department occupancy
SELECT 
    d.name AS department,
    d.bed_count,
    COUNT(CASE WHEN b.status = 'occupied' THEN 1 END) AS occupied_beds,
    COUNT(CASE WHEN b.status = 'available' THEN 1 END) AS available_beds,
    ROUND(COUNT(CASE WHEN b.status = 'occupied' THEN 1 END) / d.bed_count * 100, 2) AS occupancy_percentage
FROM departments d
LEFT JOIN beds b ON d.id = b.department_id
GROUP BY d.id
ORDER BY occupancy_percentage DESC;

-- Outstanding patient bills
SELECT 
    p.first_name,
    p.last_name,
    SUM(b.amount) AS total_bill,
    SUM(CASE WHEN b.status = 'paid' THEN b.amount ELSE 0 END) AS paid_amount,
    SUM(CASE WHEN b.status IN ('pending', 'partially_paid') THEN b.amount ELSE 0 END) AS outstanding_amount,
    a.admission_date,
    a.discharge_date
FROM bills b
INNER JOIN admissions a ON b.admission_id = a.id
INNER JOIN patients p ON a.patient_id = p.id
WHERE b.status IN ('pending', 'partially_paid')
GROUP BY p.id
ORDER BY outstanding_amount DESC;
```

---

# Reporting & Analytics Queries

## 1. Advanced Aggregation

```sql
-- Sales by time period with growth comparison
WITH monthly_sales AS (
    SELECT 
        DATE_TRUNC(o.created_at, MONTH) AS month,
        SUM(o.total_amount) AS revenue,
        COUNT(DISTINCT o.user_id) AS unique_customers,
        COUNT(o.id) AS order_count,
        LAG(SUM(o.total_amount)) OVER (ORDER BY DATE_TRUNC(o.created_at, MONTH)) AS prev_month_revenue
    FROM orders o
    WHERE o.status != 'cancelled'
    GROUP BY DATE_TRUNC(o.created_at, MONTH)
)
SELECT 
    month,
    revenue,
    prev_month_revenue,
    ROUND(((revenue - prev_month_revenue) / prev_month_revenue * 100), 2) AS growth_percentage,
    unique_customers,
    order_count,
    ROUND(revenue / order_count, 2) AS avg_order_value
FROM monthly_sales
ORDER BY month DESC;

-- Customer cohort analysis
WITH user_first_purchase AS (
    SELECT 
        user_id,
        MIN(DATE(created_at)) AS first_purchase_date,
        DATE_TRUNC(MIN(created_at), MONTH) AS cohort_month
    FROM orders
    WHERE status != 'cancelled'
    GROUP BY user_id
)
SELECT 
    ufp.cohort_month,
    COUNT(DISTINCT ufp.user_id) AS cohort_size,
    ROUND(AVG(o.total_amount), 2) AS avg_order_value,
    COUNT(DISTINCT o.id) AS total_orders,
    SUM(o.total_amount) AS total_revenue
FROM user_first_purchase ufp
LEFT JOIN orders o ON ufp.user_id = o.user_id
WHERE o.status != 'cancelled'
GROUP BY ufp.cohort_month
ORDER BY ufp.cohort_month DESC;
```

## 2. Ranking & Window Functions

```sql
-- Product ranking within categories
SELECT 
    c.name AS category,
    p.name AS product,
    p.price,
    SUM(oi.quantity) AS units_sold,
    SUM(oi.line_total) AS revenue,
    RANK() OVER (PARTITION BY c.id ORDER BY SUM(oi.line_total) DESC) AS revenue_rank,
    ROW_NUMBER() OVER (PARTITION BY c.id ORDER BY SUM(oi.quantity) DESC) AS quantity_rank,
    PERCENT_RANK() OVER (PARTITION BY c.id ORDER BY SUM(oi.line_total) DESC) AS revenue_percentile
FROM products p
INNER JOIN categories c ON p.category_id = c.id
INNER JOIN order_items oi ON p.id = oi.product_id
GROUP BY p.id, c.id
HAVING revenue_rank <= 10;

-- Customer lifetime value percentile
SELECT 
    u.username,
    SUM(o.total_amount) AS lifetime_value,
    PERCENT_RANK() OVER (ORDER BY SUM(o.total_amount)) * 100 AS ltv_percentile,
    NTILE(4) OVER (ORDER BY SUM(o.total_amount)) AS ltv_quartile
FROM users u
INNER JOIN orders o ON u.id = o.user_id
WHERE o.status != 'cancelled'
GROUP BY u.id
ORDER BY lifetime_value DESC;
```

---

# Complex Query Scenarios

## 1. Finding Duplicate Data

```sql
-- Find duplicate email addresses
SELECT 
    email,
    COUNT(*) AS count,
    GROUP_CONCAT(id) AS user_ids
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Find products with same SKU in different categories
SELECT 
    sku,
    GROUP_CONCAT(DISTINCT category_id) AS categories,
    COUNT(DISTINCT category_id) AS category_count,
    GROUP_CONCAT(id) AS product_ids
FROM products
WHERE sku IS NOT NULL
GROUP BY sku
HAVING COUNT(DISTINCT category_id) > 1;
```

## 2. Data Quality Checks

```sql
-- Check for orphaned records
SELECT 
    oi.id,
    oi.order_id,
    oi.product_id
FROM order_items oi
LEFT JOIN orders o ON oi.order_id = o.id
LEFT JOIN products p ON oi.product_id = p.id
WHERE o.id IS NULL OR p.id IS NULL;

-- Check for data consistency issues
SELECT 
    id,
    username,
    email,
    CASE 
        WHEN email NOT REGEXP '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$' THEN 'Invalid email'
        WHEN username LIKE '% %' THEN 'Username has spaces'
        WHEN CHAR_LENGTH(username) < 3 THEN 'Username too short'
        ELSE 'Valid'
    END AS validation_status
FROM users;
```

---

# Performance Optimization Cases

## 1. Query Optimization Before & After

```sql
-- ❌ SLOW (N+1 query problem would happen in application)
SELECT 
    o.id,
    o.order_number,
    o.total_amount,
    u.username
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.created_at >= '2024-01-01';

-- ✅ OPTIMIZED with indexes
-- Ensure indexes exist:
CREATE INDEX idx_orders_created_at ON orders(created_at);
CREATE INDEX idx_orders_user_id ON orders(user_id);

SELECT 
    o.id,
    o.order_number,
    o.total_amount,
    u.username
FROM orders o
JOIN users u ON o.user_id = u.id
WHERE o.created_at >= '2024-01-01'
ORDER BY o.created_at DESC;

-- Add index for frequent where conditions
ANALYZE TABLE orders;
EXPLAIN SELECT * FROM orders WHERE created_at >= '2024-01-01' AND status = 'pending';
```

## 2. Materialized Views for Performance

```sql
-- Create summary table for daily sales
CREATE TABLE daily_sales_summary (
    summary_date DATE,
    total_orders INT,
    total_revenue DECIMAL(12, 2),
    unique_customers INT,
    avg_order_value DECIMAL(10, 2),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (summary_date)
);

-- Populate with data
INSERT INTO daily_sales_summary (summary_date, total_orders, total_revenue, unique_customers, avg_order_value)
SELECT 
    DATE(o.created_at),
    COUNT(o.id),
    SUM(o.total_amount),
    COUNT(DISTINCT o.user_id),
    ROUND(AVG(o.total_amount), 2)
FROM orders o
WHERE o.status != 'cancelled'
GROUP BY DATE(o.created_at);

-- Query is now instant
SELECT * FROM daily_sales_summary WHERE summary_date >= '2024-01-01';

-- Refresh daily
-- Add to cron job:
-- TRUNCATE TABLE daily_sales_summary;
-- INSERT INTO daily_sales_summary ... (populate fresh data)
```

---

# Data Migration & ETL

## 1. Migrating Data Between Tables

```sql
-- Archive old orders to history table
INSERT INTO orders_archive
SELECT * FROM orders
WHERE created_at < DATE_SUB(NOW(), INTERVAL 2 YEAR)
AND status IN ('delivered', 'refunded', 'cancelled');

-- Delete after archiving
DELETE FROM orders
WHERE created_at < DATE_SUB(NOW(), INTERVAL 2 YEAR)
AND status IN ('delivered', 'refunded', 'cancelled');

-- Verify archive
SELECT 
    'orders_archive' AS table_name,
    COUNT(*) AS record_count,
    MIN(created_at) AS oldest,
    MAX(created_at) AS newest
FROM orders_archive
UNION ALL
SELECT 
    'orders',
    COUNT(*),
    MIN(created_at),
    MAX(created_at)
FROM orders;
```

## 2. Data Transformation

```sql
-- Normalize inconsistent data
UPDATE users 
SET email = LOWER(TRIM(email))
WHERE email != LOWER(TRIM(email));

-- Fix data type mismatches
ALTER TABLE products MODIFY COLUMN price DECIMAL(10, 2);

-- Update bulk data with calculation
UPDATE order_items
SET line_total = quantity * unit_price * (1 - (discount_percent / 100))
WHERE line_total IS NULL OR line_total = 0;
```

---

# Real-World SQL Problems

## Problem 1: SQL Injection Prevention

```sql
-- ❌ VULNERABLE
$query = "SELECT * FROM users WHERE username = '" . $_GET['username'] . "'";

-- ✅ SAFE - Parameterized query (in application code)
// PHP with prepared statement
$stmt = $conn->prepare("SELECT * FROM users WHERE username = ?");
$stmt->bind_param("s", $_GET['username']);
$stmt->execute();
$result = $stmt->get_result();

// JavaScript/Node.js
const query = "SELECT * FROM users WHERE username = ?";
conn.query(query, [username], (error, results) => {
    // Handle results
});
```

## Problem 2: Handling NULL Values

```sql
-- NULL comparison
SELECT * FROM users WHERE phone IS NULL;  -- Correct
SELECT * FROM users WHERE phone = NULL;   -- WRONG (always false)

-- NULL in aggregation
SELECT 
    COUNT(*) AS total_rows,
    COUNT(phone) AS non_null_phones,
    COUNT(DISTINCT phone) AS unique_phones,
    COALESCE(AVG(age), 0) AS avg_age
FROM users;

-- NULL coalescing
SELECT 
    username,
    COALESCE(phone, 'No phone') AS phone_number,
    IFNULL(bio, 'No bio provided') AS biography
FROM users;
```

## Problem 3: Handling Large Result Sets

```sql
-- ❌ SLOW - Loads all 1 million rows into memory
SELECT * FROM large_table;

-- ✅ FAST - Use pagination
SELECT * FROM large_table LIMIT 1000 OFFSET 0;  -- Page 1
SELECT * FROM large_table LIMIT 1000 OFFSET 1000;  -- Page 2

-- ✅ FAST - Stream in application with cursor
-- Batch processing in application
FOR page = 1 TO total_pages
    query = SELECT * FROM large_table LIMIT 10000 OFFSET (page-1)*10000
    process_batch(results)
END FOR

-- ✅ FAST - Use indexing for filtering
SELECT * FROM large_table 
WHERE created_at >= '2024-01-01'  -- Indexed column
LIMIT 1000;
```

## Problem 4: Complex Multi-Table Join with Aggregation

```sql
-- Find users who purchased products in multiple categories in last 30 days
WITH user_category_purchases AS (
    SELECT 
        o.user_id,
        COUNT(DISTINCT c.id) AS distinct_categories,
        GROUP_CONCAT(DISTINCT c.name) AS categories
    FROM orders o
    INNER JOIN order_items oi ON o.id = oi.order_id
    INNER JOIN products p ON oi.product_id = p.id
    INNER JOIN categories c ON p.category_id = c.id
    WHERE o.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
    GROUP BY o.user_id
    HAVING COUNT(DISTINCT c.id) >= 3
)
SELECT 
    u.username,
    u.email,
    ucp.distinct_categories,
    ucp.categories,
    COUNT(DISTINCT o.id) AS order_count,
    SUM(o.total_amount) AS total_spent
FROM user_category_purchases ucp
INNER JOIN users u ON ucp.user_id = u.id
LEFT JOIN orders o ON u.id = o.user_id AND o.created_at >= DATE_SUB(NOW(), INTERVAL 30 DAY)
GROUP BY u.id
ORDER BY total_spent DESC;
```

---

## SQL Cheatsheet - Common Patterns

### String Manipulation
```sql
CONCAT(first_name, ' ', last_name)     -- Concatenate strings
UPPER(email)                           -- Uppercase
LOWER(username)                        -- Lowercase
SUBSTRING(name, 1, 3)                  -- Extract substring
LENGTH(description)                    -- String length
REPLACE(text, 'old', 'new')           -- Replace text
TRIM(column_name)                      -- Remove whitespace
```

### Date Functions
```sql
NOW()                                  -- Current date and time
CURDATE()                              -- Current date
DATE(created_at)                       -- Extract date
DATE_ADD(date, INTERVAL 1 DAY)        -- Add/subtract days
DATEDIFF(date1, date2)                -- Days between dates
YEAR(created_at)                       -- Extract year
MONTH(created_at)                      -- Extract month
DATE_TRUNC(created_at, MONTH)         -- Truncate to month
```

### Conditional Logic
```sql
CASE WHEN condition THEN value ELSE value END
IF(condition, true_value, false_value)
COALESCE(col1, col2, col3, default)   -- First non-NULL
NULLIF(col1, col2)                    -- NULL if equal
```

### Aggregation
```sql
COUNT(*)                               -- Row count
COUNT(DISTINCT column)                 -- Unique values
SUM(amount)                            -- Total
AVG(value)                             -- Average
MIN(value), MAX(value)                 -- Min/Max
GROUP_CONCAT(name, ',')               -- Join values
STRING_AGG(name, ', ')                -- PostgreSQL version
```

---

These practical examples cover real-world database scenarios across e-commerce, social media, healthcare, and analytics. They demonstrate proper schema design, optimization techniques, and complex query patterns! 🚀
