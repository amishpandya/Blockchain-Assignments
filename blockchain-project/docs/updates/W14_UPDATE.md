# TraceLite — Blockchain Supply Chain Management  
W14 — Dry Run (Frontend Build)

This repository contains the Week 14 progress for the Blockchain Supply Chain project. The work completed this week focused on building the **frontend dashboards** for all actors in the supply chain.

The current implementation supports the **full user interface flow**, including government registration, manufacturer product creation, and product movement through distributor, retailer, and customer views.

All screenshots attached in the repository demonstrate the implemented UI.

---

## 1. Work Completed in Week 14

### 1.1 Frontend Dashboards Implemented

#### Government Dashboard
- Displays connected wallet address
- Role: Government
- Register New User form
  - Wallet address input
  - User/Organization name input
  - Role assignment dropdown
  - Register User button

#### Manufacturer Dashboard
- Displays connected wallet address
- Role: Manufacturer
- Create New Product form
  - Product name input
  - Description input
  - Optional metadata (IPFS hash or JSON)
  - Create Product button
- My Products placeholder section

#### Distributor Dashboard
- Displays connected wallet address
- Role: Distributor
- Two main actions:
  - Receive from Manufacturer
    - Product ID input
    - Receive Product button
  - Ship to Retailer
    - Product ID input
    - Retailer address input
    - Ship to Retailer button

#### Retailer Dashboard
- Displays connected wallet address
- Role: Retailer
- Two main actions:
  - Receive from Distributor
    - Product ID input
    - Receive Product button
  - Sell to Customer
    - Product ID input
    - Customer address input
    - Sell to Customer button

#### Customer Dashboard
- Displays connected wallet address
- Role: Customer
- Confirm Product Delivery form
  - Product ID input
  - Confirm Delivery button

#### Product Tracker
- Product search input by ID
- Access control note shown
- Placeholder for product status and details

Each dashboard is driven by the connected MetaMask wallet address and its assigned role.

---

## 2. Core Flow Represented in UI

The implemented UI demonstrates the intended supply chain sequence:

1. Government registers new users and assigns roles.
2. Manufacturer creates a product with a name, description, and optional metadata.
3. Distributor receives the product from the manufacturer and ships it to a retailer.
4. Retailer receives the product and sells it to a customer.
5. Customer confirms delivery using the product ID.

These steps are shown through separate role-based dashboards.

---

## 3. On-Chain Integration Status

At this stage, on-chain functionality is not demonstrated in the dry run.  
MetaMask and network availability issues prevented on-chain transactions during testing.

The dashboards are implemented and prepared for smart contract integration with:
- wallet connection
- role-based rendering
- product ID input
- address input fields

Contract interaction hooks will be added next.

---

## 4. Supporting Evidence

Screenshots included in the repository show:
- Government Dashboard
- Manufacturer Product Creation
- Distributor Receive and Ship views
- Retailer Receive and Sell views
- Customer Confirm Delivery view
- Product Tracker section

These screenshots show UI integration for all supply chain roles and added in screenshots folder.

---

## 5. Planned Work (Week 15 onward)

Next steps include:
- Integrate smart contract functions into frontend actions
- Register users on-chain
- Create product on-chain
- Track product state transitions
- Display product history in Product Tracker
- Add IPFS upload for metadata
- Record demo video end-to-end
- Prepare poster content with architecture overview and value proposition

---

## Submission

This repository link on GitHub is submitted for the Week 14 Dry Run as requested in Canvas.

Group submission for the Blockchain Project  
Fall 2025  
University of Missouri – Kansas City

---
