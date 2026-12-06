🌱 AgriEdge – Salesforce Order Management System (OMS)

<p align="center"> 
  **A Salesforce-Based Order, Inventory & Shipment Management Solution**
</p><p align="center">
  <img src="https://img.shields.io/badge/Platform-Salesforce-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-Apex-1798C1?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Automation-Salesforce%20Flow-2E844A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Project-Order%20Management-orange?style=for-the-badge" />
</p>---

Documentation
[Revolutionizing Agriculture documentation by K.Suneetha.pdf](https://github.com/user-attachments/files/35623613/Revolutionizing.Agriculture.documentation.by.K.Suneetha.pdf)

Demo video Link
https://drive.google.com/file/d/1FTm6u5nUphcau9SMe6o3Hl61y3-FloVs/view?usp=drivesdk

📌 Project Overview

AgriEdge is a Salesforce-based Order Management System developed for an agriculture and food production company dealing with seeds, fertilizers, agricultural products, and processed food items.

The application centralizes customer order management, product information, inventory tracking, shipment processing, and payment status management within Salesforce.

It uses Apex Classes, Triggers, and Salesforce Flow to automate business operations, reduce manual work, and improve data accuracy.

🎯 Business Problem

Traditional order management processes can create several challenges:

- Manual order processing and data entry errors.
- Difficulty maintaining accurate inventory records.
- Lack of centralized shipment information.
- Delays in order status updates.
- Limited visibility into business performance.

Solution: AgriEdge provides a centralized Salesforce platform that simplifies order processing, improves inventory visibility, and supports efficient shipment management.

🚀 Project Objectives

- Centralize customer and order information.
- Automate order total calculations.
- Maintain product stock information.
- Monitor order and shipment statuses.
- Implement secure, role-based access.
- Generate reports and dashboards for business analysis.

🛠️ Technology Stack

Technology| Usage
Salesforce Developer Edition| CRM platform
Apex| Business logic
Apex Triggers| Record-based automation
SOQL| Data retrieval
Salesforce Flow| Process automation
Custom Objects & Fields| Data management
Reports & Dashboards| Business analytics
Lightning App Builder| Application interface

🏗️ System Architecture

             AGriedge OMS
                  |
          Salesforce Lightning
                  |
       -------------------------
       |           |           |
    Orders     Inventory   Shipments
       |           |           |
   Order Items   Products   Tracking
       |
  Apex Classes & Triggers
       |
  Salesforce Flow
       |
  Reports & Dashboards

📂 Salesforce Data Model

The application uses standard and custom Salesforce objects.

Standard Objects

Object| Purpose
Account| Customer information
Product2| Product details

Custom Objects

Custom Object| Purpose
"AgriEdge_Order__c"| Stores customer order details
"AgriEdge_OrderItem__c"| Stores products and quantities in each order
"AgriEdge_Inventory__c"| Maintains stock and warehouse details
"AgriEdge_Shipment__c"| Stores shipment and tracking information

Object Relationships

- Account → AgriEdge Order
- AgriEdge Order → AgriEdge Order Item
- Product → AgriEdge Order Item
- Product → AgriEdge Inventory
- AgriEdge Order → AgriEdge Shipment

Lookup relationships connect the records and support centralized data management.

⚙️ Key Features

1. Order Management

- Create and manage customer orders.
- Maintain order and payment statuses.
- Calculate order amounts.

2. Order Item Management

- Add products to customer orders.
- Maintain quantity and unit price.
- Calculate item totals automatically.

3. Inventory Management

- Track product stock quantities.
- Maintain reorder levels.
- Identify low-stock products using formula fields.

4. Shipment Management

- Store shipment tracking numbers.
- Maintain carrier information.
- Monitor shipment and delivery statuses.

5. Business Automation

- Apex-based order calculations.
- Trigger-based record processing.
- Automatic follow-up task creation using Salesforce Flow.
- Order-related email notification functionality.

6. Reports & Dashboards

- Total order monitoring.
- Orders by status.
- Inventory status analysis.
- Shipment status monitoring.

💻 Apex Development

Apex classes and triggers are used to implement reusable business logic.

Apex Component| Responsibility
"OrderTaskCreator"| Creates follow-up tasks
"OrderStatusUpdater"| Handles order status updates
"OrderTotalUpdater"| Calculates order totals
"OrderEmailSender"| Handles order email notifications
"AgriEdgeOrderShipmentHelper"| Shipment-related business logic
"AgriEdgeOrderTriggerHelper"| Reusable trigger logic
"OrderItemTrigger"| Handles order item operations
"AgriEdgeOrderTrigger"| Handles order operations
"OrderPaymentStatusTriggers"| Handles payment status operations

🔄 Application Workflow

Customer Registration
        ↓
Product Selection
        ↓
Order Creation
        ↓
Add Order Items
        ↓
Calculate Order Total
        ↓
Inventory Management
        ↓
Shipment Processing
        ↓
Delivery Status Update
        ↓
Reports & Dashboards

🔐 Security Implementation

The application uses Salesforce security features to control access to business information.

- Role Hierarchy
- Profiles and Permission Sets
- Object-Level Security
- Field-Level Security
- Record-Level Access

Financial information is restricted to authorized users according to their responsibilities.

🧪 Testing & Validation

The application functionality is verified through Apex test classes and sample records.

Testing includes:

- Order and order item creation.
- Order total calculations.
- Trigger execution.
- Inventory status verification.
- Shipment status updates.
- Flow task creation.

📸 Application Screenshots

Add your actual Salesforce screenshots in this section.

Suggested screenshots:

1. AgriEdge Lightning Application Home
2. Custom Objects and Fields
3. Order Record Page
4. Order Item Records
5. Inventory Management Page
6. Shipment Management Page
7. Apex Classes and Triggers
8. Salesforce Flow
9. Reports and Dashboards

📁 Repository Structure

AgriEdge-OMS/
│
├── force-app/
│   └── main/
│       └── default/
│           ├── applications/
│           ├── classes/
│           ├── triggers/
│           ├── objects/
│           ├── flows/
│           ├── layouts/
│           └── tabs/
│
├── screenshots/
│
├── documentation/
│
├── manifest/
│
├── sfdx-project.json
├── .gitignore
└── README.md

This is a suggested Salesforce DX structure. Include only files and folders available in your repository.

🔮 Future Enhancements

- Integration with external payment gateways.
- Real-time shipment tracking.
- Automated customer notifications.
- Advanced inventory forecasting.
- Integration with external logistics systems.

📚 Learning Outcomes

Through this project, I gained practical experience in:

- Salesforce data modelling and relationships.
- Apex programming and trigger development.
- SOQL queries and business logic implementation.
- Salesforce Flow automation.
- Salesforce security and access management.
- Reports, dashboards, and application configuration.

👩‍💻 Author

 Kuchi Suneetha

B.Tech – Computer Science and Engineering

Salesforce Platform Developer I Certified

Areas of Interest: Salesforce Development | Apex | Lightning Web Components | Integration

---

⭐ Project Highlights

AgriEdge demonstrates the practical application of Salesforce development concepts to solve real-world business challenges through structured data management, automation, security, and reporting.

If you find this project useful, feel free to explore the repository.

