# Food Delivery App — Requirements Analysis

A software requirements specification (SRS) for a multi-category food delivery platform inspired by services like Talabat. This document defines the functional and non-functional requirements for a web and mobile delivery experience covering food, groceries, flowers, medicine, donations, and mart shopping.

---

## Table of Contents

- [Overview](#overview)
- [Functional Requirements](#functional-requirements)
  - [User Authentication & Access](#11-user-authentication--access)
  - [Main Page](#12-main-page)
  - [Location Detection & Delivery Availability](#13-location-detection--delivery-availability)
  - [Delivery from Local Restaurants Near Me](#14-delivery-from-local-restaurants-near-me-page)
  - [Restaurant Details](#15-restaurant-details)
  - [Menu & Item Selection](#16-menu--item-selection)
  - [Cart Management](#17-cart-management)
  - [Checkout Process](#18-checkout-process)
  - [Payment Processing](#19-payment-processing)
  - [Order Tracking](#110-order-tracking)
  - [User Profile](#111-user-profile)
  - [Saved Addresses](#112-saved-addresses)
  - [Settings & Preferences](#113-settings--preferences)
  - [Customer Support](#114-customer-support)
  - [Rewards & Promo Codes](#115-rewards--promo-codes)
- [Non-Functional Requirements](#non-functional-requirements)
- [Place Order Process — UML Diagrams](#place-order-process--uml-diagrams)
- [Project Status](#project-status)

---

## Overview

This project captures the complete requirements for a food delivery application that allows users to browse nearby restaurants and stores, place orders, track deliveries, and manage their account. The platform supports multiple ordering categories, location-based discovery, secure payments, and a full post-order experience including tracking and customer support.

---

## Functional Requirements

### 1.1 User Authentication & Access

- Users can log in to the application.
- The app detects the user's country automatically and provides an option to change it if needed.

### 1.2 Main Page

The main page provides entry points for the following ordering categories:

| Category      | Description                    |
|---------------|--------------------------------|
| Food          | Restaurant meal delivery       |
| Groceries     | Grocery store delivery         |
| Flowers       | Flower shop delivery           |
| Medicine      | Pharmacy delivery              |
| Donations     | Charitable giving              |
| Talabat Mart  | In-house mart shopping         |

The main page also includes a section promoting download of the Talabat mobile app.

### 1.3 Location Detection & Delivery Availability

- Users can choose a delivery location using GPS.
- The website automatically displays nearby available options (mart, restaurants, groceries).
- If the user is outside delivery areas, the app notifies them.
- When a location is entered or a saved location is selected, nearby options appear on the **Delivery from Local Restaurants Near Me** page.

### 1.4 Delivery from Local Restaurants Near Me Page

This page lists nearby restaurants. Each restaurant entry displays:

- Small description
- Rating
- Delivery time
- Availability status (available / busy)
- Minimum order cost
- Delivery fee

#### Filters

Users can filter restaurants by:

- Rating 4.0+
- Free delivery
- Under 30 mins
- Offers
- Newly added
- Pickup
- Exceptional

#### Sorting Options

Users can sort by:

- Recommended
- Alphabetic
- Delivery Charges
- Delivery Time
- Minimum Order Amount
- Rating

#### Additional Features

- Search bar for finding restaurants
- Cuisine search and filtering

### 1.5 Restaurant Details

Selecting a restaurant opens a detail view containing:

- Restaurant menu
- Reviews
- Payment options
- Restaurant information (branch location, official name, and other relevant details)

### 1.6 Menu & Item Selection

Each menu item includes:

| Field              | Required |
|--------------------|----------|
| Item name          | Yes      |
| Price              | Yes      |
| Image              | Preferred |
| Short description  | Preferred |

Users can:

- Select items
- Choose extra/custom options
- Set quantity
- Add notes

Selected items are added to the cart.

### 1.7 Cart Management

Users can:

- View the cart
- Add items
- Edit items
- Remove items

If a user selects a different restaurant while an incomplete cart from another restaurant exists, the system prompts whether to discard the existing cart.

### 1.8 Checkout Process

The cart includes a **Continue / Submit** button.

#### Validation Step

Before checkout, the system:

1. Checks inventory
2. Verifies items are still available
3. Confirms prices have not changed

If all checks pass, the user proceeds to the order information page. Otherwise, the user is prompted with updated information.

#### Order Information Page

This page displays:

- Delivery location with an option to change address/location
- Payment options:
  - Cash on delivery
  - Payment card
  - Apple Pay
  - E-wallet (if available in the user's country)

### 1.9 Payment Processing

After confirming order information:

- The user proceeds with payment.
- **On success:** the order tracking page is displayed.
- **On failure:** an error message appears and the cart remains unchanged.

### 1.10 Order Tracking

The tracking page includes:

- Delivery associate location on a map
- Order number / ID
- Order status:
  - Set
  - Prepared
  - On the way
  - Delivered
- Expected delivery time
- Delivery associate information

### 1.11 User Profile

Users can manage their profile:

- Edit name
- Edit email
- Change password
- Edit phone number
- Edit date of birth
- Edit gender
- Delete account

### 1.12 Saved Addresses

- Users can save multiple addresses with location details.
- Saved addresses enable faster checkout without re-entering frequently used locations.

### 1.13 Settings & Preferences

Users can:

- Enable/disable notifications
- Change language
- Change country
- View subscription plan
- View past orders
- Rate past orders

### 1.14 Customer Support

- A support section is available under user orders for reporting issues.
- Users can contact customer care regarding order-related problems.

### 1.15 Rewards & Promo Codes

- The system includes a rewards and promo code program.
- Users earn points based on purchased items.
- Rewards and coupons are granted based on accumulated points.

---

## Non-Functional Requirements

### Security

- Authentication must be secure.
- User card information and online payments must be protected.

### Performance

- The system must be fast and responsive.
- The system must operate without downtime, including during rush hours.

### Scalability

- The system must scale to support a large number of concurrent users.

### Reliability

- Transactions must be reliable.
- Orders must not be lost.
- The system must not accept orders for:
  - Out-of-stock items
  - Unavailable restaurants

### Compatibility

- The application must be available on all platforms.

### Usability

- The system must be easy to use.
- The user experience must be excellent for both non-technical and elderly users.

---

## Place Order Process — UML Diagrams

This section documents the **Place Order** workflow using three UML diagrams. Together they show what the customer can do (use cases), the step-by-step decision flow (flowchart), and how system components interact over time (sequence diagram).

### Use Case Diagram

Shows the customer-facing actions within the **Place order** system boundary: checking out, editing or canceling an order, adding a promo code, managing the delivery address, and choosing a payment method. The `<<include>>` relationship between **Add address** and **Change Address** indicates that changing an address is part of the address management flow.

![Place Order Use Case Diagram](Diagrams/usecase.png)

### Flowchart

Maps the end-to-end order placement flow from adding items to the cart through checkout. The diagram includes validation checkpoints for delivery area coverage, promo code validity, and payment details, with error loops that return the user to the relevant step when validation fails.

![Place Order Flowchart](Diagrams/flowchart.png)

### Sequence Diagram

Illustrates the runtime interactions between the **Customer**, **Order system**, **Inventory**, and **Payment system (third party)**. The flow covers product availability checks, address and delivery-area confirmation, payment validation, optional promo code application, stock updates after successful payment, and final order confirmation.

![Place Order Sequence Diagram](Diagrams/sequence.png)

---

## Project Status

This repository currently contains the **requirements analysis** and **UML modeling** phase of the food delivery application. Implementation of the features described above is planned as a subsequent phase.
