🛒 Multi-Vendor SaaS E-Commerce Database

A relational database design for a Multi-Vendor SaaS E-Commerce platform, built using SQL. This project covers database modelling, table relationships, data management, and analytical queries.

📌 About

This project demonstrates the design and implementation of a multi-vendor e-commerce database system where multiple vendors can manage products, customers can place orders, and vendors can subscribe to different subscription plans.

It includes an Entity-Relationship Diagram (ERD), SQL schema definitions, sample data, data manipulation operations, and analytical queries.

🛠️ Technologies Used

- **Database:** SQL
- **Database Design:** Entity-Relationship Diagram (ERD)
- **Visualization:** HTML
- **Documentation:** Markdown
- **Version Control:** Git & GitHuh

📁 Project Structure

```text
Multi_Vendor_Ecommerce/
│
├── ecommerce_saas.sql
├── erd_diagram.html
└── README.md
```

| File | Description |
|---|---|
| `ecommerce_saas.sql` | Complete SQL script containing DDL, DML, and DQL operations |
| `erd_diagram.html` | Interactive ERD visualizer showing tables, keys, relationships, and cardinalities |
| `README.md` | Project documentation and SQL assignment solutions |

🗄️ Database Design

The database is designed around the following entities:

- Subscription Plan
- Vendor
- Product
- Category
- Product Category
- Customer
- Orders
- Order Item
- Payment

🔗 Entity Relationships

| Relationship | Cardinality |
|---|---|
| Subscription Plan → Vendor | One-to-Many |
| Vendor → Product | One-to-Many |
| Product ↔ Category | Many-to-Many |
| Customer → Orders | One-to-Many |
| Orders → Order Item | One-to-Many |
| Product → Order Item | One-to-Many |
| Orders → Payment | One-to-One |

The many-to-many relationship between products and categories is implemented using the `product_category` junction table.

📊 ERD Diagram

The project includes an interactive ERD visualizer.

📄 File: `erd_diagram.html`

Open the HTML file in any modern web browser to explore the database tables, fields, primary keys, foreign keys, and relationships.

⚙️ SQL Implementation

The project is divided into four main parts:

Part A: ERD & Database Design
- Identify database entities and attributes.
- Define primary and foreign keys.
- Establish relationships and cardinalities.
- Design a relational database structure.

Part B: DDL – Data Definition Language
Create database tables and define constraints.

Examples:
- `CREATE TABLE`
- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `NOT NULL`
- `ON UPDATE CASCADE`
- `ON DELETE CASCADE`

Part C: DML – Data Manipulation Language
Insert, update, and delete records.

Examples:
- Insert a vendor under the Basic subscription plan.
- Add products and assign categories.
- Update product stock quantities.
- Delete customers using their email addresses.

Part D: DQL – Data Query Language
Retrieve and analyse database information using SQL queries.

Examples:
- Retrieve vendors with their subscription plans.
- Find products under a specific category.
- Retrieve customer orders.
- View payment details.
- Identify the top five best-selling products.

🔄 Development Process

1. **Requirement Analysis** – Understand the multi-vendor e-commerce business requirements.
2. **Database Modelling** – Identify entities, attributes, and relationships.
3. **ERD Design** – Define cardinalities, primary keys, and foreign keys.
4. **Schema Development** – Create database tables using SQL DDL.
5. **Data Management** – Insert, update, and delete sample records using DML.
6. **Query Development** – Write SQL queries to retrieve and analyse data.
7. **Documentation** – Organise SQL solutions and create an interactive ERD visualizer.

🚀 Getting Started

### Prerequisites
- MySQL or a compatible SQL environment
- MySQL Workbench or another SQL client
- A modern web browser

Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/saimamostofa345-tech/Multi_Vendor_Ecommerce.git
```

**2. Navigate to the project folder**

```bash
cd Multi_Vendor_Ecommerce
```

**3. Execute the SQL script**

Open `ecommerce_saas.sql` in your SQL client and execute the script in the appropriate database environment.

**4. Explore the ERD**

Open `erd_diagram.html` in your browser to view the interactive database diagram.

📚 What I Learned

Through this project, I strengthened my understanding of:

- Relational database design and ERD modelling.
- Primary keys, foreign keys, and database constraints.
- One-to-many and many-to-many relationships.
- SQL DDL, DML, and DQL operations.
- JOIN operations and aggregate functions.
- Database queries using `GROUP BY`, `ORDER BY`, and `LIMIT`.
- Organising database documentation and visualising relationships.

🔮 Future Improvements

- Add database indexes to improve query performance.
- Implement transaction management and rollback handling.
- Add more data validation and integrity constraints.
- Introduce advanced analytical queries and reporting.
- Expand the database with vendor-specific order management.
- Add automated database testing and sample datasets.
