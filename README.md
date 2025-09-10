# Square API Requirements Analysis for Food Ordering App

## Overview
This document outlines the Square APIs needed for a food ordering application with the following requirements:
- List food items with dish names, prices, and photos
- Display items only during specified availability times
- Square payment processing for pickup orders
- Rewards system (10 points per $10 spent, 10 points = $1 off)
- Multi-location support with location switching
- Dynamic news feed per location
- Rewards tracking system
- Dedicated catering section with 48-hour advance notice
- Cart system for food item selection and checkout

## Core APIs Required

### 1. Catalog API
**Purpose:** Food items, prices, photos, availability scheduling

**Key Endpoints:**
- `POST /v2/catalog/batch-upsert` - Create/update food items with dish names, prices, and photos
- `POST /v2/catalog/images` - Upload food item photos
- `GET /v2/catalog/list` - Retrieve all food items for display
- `POST /v2/catalog/search` - Search for specific food items
- `GET /v2/catalog/object/{object_id}` - Retrieve individual catalog items

**Key Objects:**
- `CatalogAvailabilityPeriod` - Define when items are available (days/times)
- `CatalogCategory` - Organize items into categories (regular menu vs catering)

**Covers Requirements:**
- ✅ List food items for sale with dish name, price, and photo
- ✅ Display items only at specified days and times
- ✅ Separate catering section organization

### 2. Payments API
**Purpose:** Customer checkout and payment processing

**Key Endpoints:**
- `POST /v2/payments` - Process customer payments for pickup orders
- `GET /v2/payments/{payment_id}` - Retrieve payment details
- `POST /v2/payments/{payment_id}/complete` - Complete payment capture
- `POST /v2/payments/{payment_id}/cancel` - Cancel payments if needed

**Covers Requirements:**
- ✅ Square API payment processing for pickup orders

### 3. Loyalty API
**Purpose:** Rewards system implementation

**Key Endpoints:**
- `POST /v2/loyalty/accounts` - Create customer loyalty accounts
- `GET /v2/loyalty/accounts/{account_id}` - Retrieve customer points balance
- `POST /v2/loyalty/accounts/{account_id}/accumulate` - Add points after purchase
- `POST /v2/loyalty/rewards` - Create reward redemptions
- `POST /v2/loyalty/rewards/{reward_id}/redeem` - Apply point discounts to orders
- `GET /v2/loyalty/programs/{program_id}` - Configure loyalty program rules
- `POST /v2/loyalty/programs/{program_id}/calculate` - Calculate points earned from purchase

**Covers Requirements:**
- ✅ Rewards system (every $10 spent earns 1 point, every 10 points worth $1 off)
- ✅ Rewards tracking system displaying total accrued points

### 4. Locations API
**Purpose:** Multi-location support and management

**Key Endpoints:**
- `GET /v2/locations` - List all business locations
- `GET /v2/locations/{location_id}` - Get specific location details
- `POST /v2/locations` - Create new locations if needed
- `PUT /v2/locations/{location_id}` - Update location information

**Key Objects:**
- `BusinessHours` - Define operating hours per location

**Covers Requirements:**
- ✅ Different settings for different physical locations
- ✅ Ability to switch between locations in web/mobile app

### 5. Orders API
**Purpose:** Cart system and order management

**Key Endpoints:**
- `POST /v2/orders` - Create orders from cart items
- `POST /v2/orders/calculate` - Calculate order totals with discounts
- `POST /v2/orders/{order_id}/pay` - Process payment for completed order
- `GET /v2/orders/{order_id}` - Retrieve order details
- `POST /v2/orders/search` - Search past orders
- `POST /v2/orders/batch-retrieve` - Retrieve multiple orders

**Covers Requirements:**
- ✅ Cart system for selecting and checking out food items
- ✅ Order management and processing

### 6. Customers API
**Purpose:** User account management

**Key Endpoints:**
- `POST /v2/customers` - Create customer accounts
- `GET /v2/customers/{customer_id}` - Retrieve customer information
- `POST /v2/customers/search` - Find customers by phone/email
- `PUT /v2/customers/{customer_id}` - Update customer profiles
- `POST /v2/customers/bulk-create` - Create multiple customer profiles

**Covers Requirements:**
- ✅ Customer account management for rewards tracking
- ✅ Customer information for catering communication

### 7. Events API
**Purpose:** Dynamic news feed functionality

**Key Endpoints:**
- `POST /v2/events` - Search for business events/announcements
- `GET /v2/events/types` - Get available event types for news feed

**Covers Requirements:**
- ✅ Dynamic news feed functionality
- ✅ Potentially different news feeds for each physical location

## Additional APIs for Advanced Features

### 8. Custom Attributes APIs
**Purpose:** Location-specific settings and extended data storage

**Location Custom Attributes API:**
- Store location-specific news feed content
- Location-specific menu variations
- Location-specific operating parameters

**Customer Custom Attributes API:**
- Store customer preferences per location
- Catering contact preferences
- Dietary restrictions or preferences

### 9. Webhook Subscriptions API
**Purpose:** Real-time updates and notifications

**Use Cases:**
- Order status changes
- Payment confirmations
- Loyalty point updates
- New customer registrations

## Implementation Strategy by Feature

### Food Item Display with Availability
1. Use **Catalog API** with `CatalogAvailabilityPeriod` to show items only during specified days/times
2. Store and retrieve photos via `POST /v2/catalog/images`
3. Organize items using `CatalogCategory` for regular menu vs catering

### Rewards System Implementation
1. **Loyalty API** handles the 10 points per $10 spent rule automatically
2. **Orders API** calculates discounts when 10+ points are redeemed
3. **Payments API** processes final payment with applied discounts

### Multi-Location Support
1. **Locations API** provides location switching functionality
2. **Location Custom Attributes** for location-specific news feeds and settings
3. **BusinessHours** for location-specific operating hours
4. **Catalog API** can filter items by location availability

### Catering Section
1. Use **Catalog API** categories to separate catering items from regular menu
2. **Orders API** with custom attributes to flag 48-hour advance orders
3. **Customers API** to store customer contact info for catering communication
4. Implement business logic to prevent catering orders less than 48 hours in advance

### Cart and Checkout Flow
1. **Orders API** manages cart items and order creation
2. **Orders API** calculates order totals including loyalty discounts
3. **Payments API** processes the final payment
4. **Loyalty API** applies point redemptions during checkout
5. **Loyalty API** accumulates new points after successful purchase

### News Feed System
1. **Events API** for business announcements and updates
2. **Location Custom Attributes** for location-specific content
3. **Webhook Subscriptions** for real-time news feed updates

## API Integration Flow

### Customer Order Flow:
1. **Locations API** → Customer selects location
2. **Catalog API** → Display available food items for selected location/time
3. **Orders API** → Add items to cart and calculate totals
4. **Loyalty API** → Apply available point redemptions
5. **Payments API** → Process payment
6. **Loyalty API** → Accumulate points from purchase
7. **Customers API** → Update customer profile with purchase history

### Catering Order Flow:
1. **Catalog API** → Display catering-specific items
2. **Orders API** → Create catering order with 48-hour advance flag
3. **Customers API** → Store customer contact for communication
4. **Custom Attributes** → Flag order for manual processing
5. **Webhook Subscriptions** → Notify business owner of catering order

## Summary

This comprehensive API setup provides all necessary functionality for the food ordering app requirements. The Square APIs are well-integrated and designed to work together seamlessly, providing a robust foundation for:

- ✅ Food item management with photos and availability
- ✅ Payment processing for pickup orders
- ✅ Complete rewards system implementation
- ✅ Multi-location support with switching
- ✅ Dynamic news feeds per location
- ✅ Rewards tracking and display
- ✅ Catering section with advance notice requirements
- ✅ Full cart and checkout functionality

All requirements can be met using Square's native APIs without the need for additional third-party services.
