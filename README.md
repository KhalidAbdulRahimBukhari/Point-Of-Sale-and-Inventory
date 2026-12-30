# Fawasel | Point of sale and inventory

I built this full-stack application for Fawasel, a retail store. Cashiers can find products by barcode, apply discounts and record payments. Staff can receive stock and look up previous invoices.

[Open the sign-in page](https://point-of-sale-and-inventory.vercel.app/) · [Read the checkout code](POSsystem.Api/Controllers/SalesController.cs) · [View the database schema](Database/schema)

The hosted application requires an account. You can follow a checkout below without signing in.

## What works today

- [Checkout](POSsystem.Web/my-app/src/pages/Cahier/Cashier.tsx) submits the cart to the sales API and displays the returned invoice number.
- [Stock management](POSsystem.Api/Controllers/StockController.cs) supports product variants and stock receipts.
- [Invoice history](POSsystem.Web/my-app/src/pages/Invoice/useListInvoices.ts) loads invoices from the API.

**Current limitations.** The [revenue chart](POSsystem.Web/my-app/src/pages/Dashbaord/RevenueChart.tsx) and [recent sales table](POSsystem.Web/my-app/src/pages/Dashbaord/RecentSalesTable.tsx) display sample data. The [returns screen](POSsystem.Web/my-app/src/pages/Returns/Returns.tsx) is a placeholder.

## What happens at checkout

When a cashier submits a cart, the API recalculates the total using prices from the database. The submitted total has to agree with the server calculation to within 0.01.

For example, consider a sale of two items priced at 50 each with a 10% discount. This example follows the calculation in [CreateSale](POSsystem.Api/Controllers/SalesController.cs).

| Step | Calculation | Amount |
| --- | --- | ---: |
| Subtotal | 2 × 50 | 100.00 |
| Tax | 15% of the subtotal | +15.00 |
| Discount | 10% of the subtotal | −10.00 |
| **Amount due** | **100 + 15 − 10** | **105.00** |

The API checks stock and payment before issuing an invoice number. It records the sale, line items, stock movements, inventory quantities and payment in one database transaction. If a write fails, the transaction rolls back.

## Implementation

| Component | Technology | Where to start |
| --- | --- | --- |
| Web client | React, TypeScript, Vite | [Frontend application](POSsystem.Web/my-app) |
| HTTP API | C#, ASP.NET Core on .NET 8 | [API startup](POSsystem.Api/Program.cs) and [controllers](POSsystem.Api/Controllers) |
| Data access | Entity Framework Core, Npgsql, PostgreSQL | [Models](POSsystem.Api/Models), [schema](Database/schema) and [seed scripts](Database/seed) |
| Access control | JWT authentication with Admin and Cashier roles | [Authentication controller](POSsystem.Api/Controllers/AuthController.cs) |

<details>
<summary>Database design</summary>

![Database design linking sales, line items, stock movements and payments](Database/seed/ERD_Schema.jpg)

</details>

## Checkout scenarios to verify locally

Use an isolated test database with sample products. Each case below starts with five units of a product priced at 50. Use the same 10% discount as in the example.

| Scenario | Expected result |
| --- | --- |
| Sell two units and collect 105 | The API returns a sale ID and invoice number. Three units remain. |
| Request six units in one line | The API rejects the sale. Five units remain. |
| Submit a total of 100 for two units | The API rejects the mismatched total. No sale is recorded. |
| Submit the correct total but pay only 100 | The API rejects the underpayment. No stock movement is recorded. |

## Contact

[Khalid Abdul Rahim on LinkedIn](https://www.linkedin.com/in/khalid-abdul-rahim-451943254/)
