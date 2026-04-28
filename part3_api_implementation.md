## 🧠 My Approach

I implemented this API using **Node.js + Express** and assumed a PostgreSQL database (via Sequelize ORM).

My approach:

* Fetch products + inventory + warehouse + supplier data
* Apply business rules (low stock + recent sales)
* Return structured response

---

# 📌 Assumptions

Since requirements are partially defined, I assumed:

* Each product has a **threshold** based on `product_type`
* “Recent sales” means **sales in last 30 days**
* Sales data exists in a `sales` table
* One product can have multiple suppliers → picking first for simplicity
* If no supplier → skip or return null
* Days until stockout = `current_stock / avg_daily_sales`

---

# 🚀 API Implementation (Node.js + Express)

```javascript
const express = require("express");
const router = express.Router();

// Assuming Sequelize models
const {
  Product,
  Inventory,
  Warehouse,
  Supplier,
  ProductSupplier,
  Sale
} = require("../models");

// helper: threshold based on product type
function getThreshold(productType) {
  if (productType === "bundle") return 30;
  return 20; // default
}

// helper: check recent sales (last 30 days)
async function hasRecentSales(productId) {
  const THIRTY_DAYS_AGO = new Date();
  THIRTY_DAYS_AGO.setDate(THIRTY_DAYS_AGO.getDate() - 30);

  const count = await Sale.count({
    where: {
      product_id: productId,
      created_at: { $gte: THIRTY_DAYS_AGO }
    }
  });

  return count > 0;
}

// helper: estimate days until stockout
async function estimateDays(productId, currentStock) {
  const THIRTY_DAYS_AGO = new Date();
  THIRTY_DAYS_AGO.setDate(THIRTY_DAYS_AGO.getDate() - 30);

  const sales = await Sale.findAll({
    where: {
      product_id: productId,
      created_at: { $gte: THIRTY_DAYS_AGO }
    }
  });

  if (sales.length === 0) return null;

  const totalSold = sales.reduce((sum, s) => sum + s.quantity, 0);
  const avgDaily = totalSold / 30;

  if (avgDaily === 0) return null;

  return Math.floor(currentStock / avgDaily);
}

// 🔥 MAIN API
router.get("/api/companies/:company_id/alerts/low-stock", async (req, res) => {
  const { company_id } = req.params;

  try {
    const alerts = [];

    // get all products of company
    const products = await Product.findAll({
      where: { company_id },
      include: [
        {
          model: Inventory,
          include: [Warehouse]
        },
        {
          model: Supplier,
          through: ProductSupplier
        }
      ]
    });

    for (const product of products) {
      const threshold = getThreshold(product.product_type);

      // check recent sales
      const recent = await hasRecentSales(product.id);
      if (!recent) continue;

      for (const inv of product.Inventories) {
        if (inv.quantity < threshold) {

          const days = await estimateDays(product.id, inv.quantity);

          const supplier = product.Suppliers[0] || null;

          alerts.push({
            product_id: product.id,
            product_name: product.name,
            sku: product.sku,
            warehouse_id: inv.warehouse_id,
            warehouse_name: inv.Warehouse.name,
            current_stock: inv.quantity,
            threshold: threshold,
            days_until_stockout: days,
            supplier: supplier
              ? {
                  id: supplier.id,
                  name: supplier.name,
                  contact_email: supplier.contact_email
                }
              : null
          });
        }
      }
    }

    return res.json({
      alerts,
      total_alerts: alerts.length
    });

  } catch (error) {
    return res.status(500).json({
      error: "Something went wrong"
    });
  }
});

module.exports = router;
```

---

# ⚠️ Edge Cases Handled

* No recent sales → product skipped
* No supplier → returns null
* Zero sales → no stockout calculation
* Multiple warehouses handled via loop
* Missing data → safely handled

---

# 🧾 Explanation (Simple)

* Loop through all products of a company
* Check if product had recent sales
* Compare inventory with threshold
* If low stock → add to alerts
* Include supplier info for reordering

---

# 🎯 Final Note

I focused on implementing a **working and logical solution**. I made reasonable assumptions and ensured that the API handles edge cases and follows business rules correctly.
