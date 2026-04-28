🧠 My Approach

I chose PostgreSQL because:

It handles relationships well (company → warehouse → inventory)
It supports constraints (like unique SKU)
It ensures data consistency using transactions

I designed the schema based on given requirements and tried to keep it simple, scalable, and normalized.

🏗️ Database Schema (PostgreSQL)
1. Companies Table
CREATE TABLE companies (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
2. Warehouses Table
CREATE TABLE warehouses (
    id SERIAL PRIMARY KEY,
    company_id INT REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    location VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

👉 One company can have multiple warehouses

3. Products Table
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    company_id INT REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    product_type VARCHAR(50), -- normal or bundle
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

👉 SKU is unique across the platform
👉 product_type helps identify bundles

4. Inventory Table (IMPORTANT)
CREATE TABLE inventory (
    id SERIAL PRIMARY KEY,
    product_id INT REFERENCES products(id),
    warehouse_id INT REFERENCES warehouses(id),
    quantity INT DEFAULT 0,
    UNIQUE(product_id, warehouse_id)
);

👉 Same product can exist in multiple warehouses
👉 Composite unique constraint prevents duplicates

5. Inventory Logs (Tracking Changes)
CREATE TABLE inventory_logs (
    id SERIAL PRIMARY KEY,
    product_id INT,
    warehouse_id INT,
    change_quantity INT,
    reason VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

👉 Used to track stock updates (add/remove)

6. Suppliers Table
CREATE TABLE suppliers (
    id SERIAL PRIMARY KEY,
    company_id INT REFERENCES companies(id),
    name VARCHAR(255) NOT NULL,
    contact_email VARCHAR(255)
);
7. Product-Supplier Mapping
CREATE TABLE product_suppliers (
    product_id INT REFERENCES products(id),
    supplier_id INT REFERENCES suppliers(id),
    PRIMARY KEY (product_id, supplier_id)
);

👉 Many-to-many relationship

8. Product Bundles Table
CREATE TABLE product_bundles (
    bundle_id INT REFERENCES products(id),
    product_id INT REFERENCES products(id),
    quantity INT NOT NULL,
    PRIMARY KEY (bundle_id, product_id)
);

👉 A bundle contains multiple products

⚙️ Design Decisions & Justification
1. Normalized Schema
Separate tables for products, warehouses, inventory
Avoids data duplication
2. Unique Constraints
SKU is unique → prevents duplicate products
(product_id, warehouse_id) unique → prevents duplicate inventory rows
3. Indexing (Basic)
Index on product_id and warehouse_id for fast queries
SKU indexed for quick lookup
4. Inventory Table Design
Keeps stock per warehouse
Flexible for scaling
5. Inventory Logs
Helps in auditing and tracking changes
6. Many-to-Many Relationships
product_suppliers → flexible supplier mapping
product_bundles → supports bundle logic
🧠 Assumptions
Each product belongs to a company
SKU is globally unique
Inventory is maintained per warehouse
Bundles are predefined combinations of products
Price is stored as decimal for accuracy
🎯 Final Note

I focused on building a clear and scalable schema using basic database design principles. My goal was to maintain data consistency, support future growth, and handle real-world inventory use cases.