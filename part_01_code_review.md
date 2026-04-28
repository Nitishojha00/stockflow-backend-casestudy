## 🧠 My Approach

As a fresher, I analyzed the code using basic problem-solving skills. I focused on:

* What inputs can break the API
* What happens if something fails in between
* Whether the logic matches real-world requirements

---

# ❌ Issues Identified & Impact

## 1. No Input Validation

The code directly uses request data without checking required fields.

**Impact:**

* Missing fields (name, sku, price) can crash the API
* Invalid data may enter the database

---

## 2. No Error Handling

There is no try-catch block around database operations.

**Impact:**

* If database fails, API will crash
* User gets no proper error message

---

## 3. Multiple Commits (No Transaction Safety)

Product is saved first, then inventory separately.

**Impact:**

* If inventory creation fails, product is still saved
* Leads to inconsistent database state

---

## 4. SKU Uniqueness Not Checked

Requirement says SKU must be unique, but no check is implemented.

**Impact:**

* Duplicate SKUs can exist
* Causes confusion in inventory and tracking

---

## 5. Incorrect Business Logic (Warehouse Handling)

Product is directly linked to one warehouse.

**Impact:**

* Violates requirement: product can exist in multiple warehouses
* Not scalable

---

## 6. Price Not Validated

No validation for negative or invalid price.

**Impact:**

* Invalid values (negative or string) can be stored

---

## 7. Optional Fields Not Handled

initial_quantity and warehouse_id are directly accessed.

**Impact:**

* Missing values can crash the API

---

# ✅ Fixed Implementation (Node.js + Express)

```javascript
const express = require("express");
const router = express.Router();

// Assuming Sequelize ORM
const { Product, Inventory, sequelize } = require("../models");

router.post("/api/products", async (req, res) => {
  const data = req.body;

  const transaction = await sequelize.transaction();

  try {
    // ✅ Basic validation
    if (!data.name || !data.sku || !data.price) {
      return res.status(400).json({ error: "Missing required fields" });
    }

    // ✅ Price validation
    const price = parseFloat(data.price);
    if (isNaN(price) || price <= 0) {
      return res.status(400).json({ error: "Invalid price" });
    }

    // ✅ SKU uniqueness check
    const existing = await Product.findOne({ where: { sku: data.sku } });
    if (existing) {
      return res.status(400).json({ error: "SKU already exists" });
    }

    // ✅ Create product (not tied to warehouse directly)
    const product = await Product.create(
      {
        name: data.name,
        sku: data.sku,
        price: price,
      },
      { transaction }
    );

    // ✅ Optional inventory creation
    if (data.warehouse_id) {
      await Inventory.create(
        {
          product_id: product.id,
          warehouse_id: data.warehouse_id,
          quantity: data.initial_quantity || 0,
        },
        { transaction }
      );
    }

    await transaction.commit();

    return res.status(201).json({
      message: "Product created successfully",
      product_id: product.id,
    });
  } catch (error) {
    await transaction.rollback();

    return res.status(500).json({
      error: "Something went wrong",
    });
  }
});

module.exports = router;
```

---

# 🧾 Explanation of Fixes

* Added validation to prevent crashes from missing fields
* Used try-catch for handling runtime errors
* Used a database transaction to maintain consistency
* Checked SKU uniqueness before inserting
* Separated product from warehouse logic
* Allowed optional fields with default values

---

# 🧠 Assumptions

* SKU must be unique across the platform
* Product and inventory should be separate entities
* Initial quantity is optional
* Price must always be positive

---

# 🎯 Final Note

I focused on identifying logical and real-world issues in the code. My approach was to ensure data consistency, handle edge cases, and improve overall system reliability.
