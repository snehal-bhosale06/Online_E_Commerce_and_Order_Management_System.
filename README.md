# Project_Name
# Online_E_Commerce_and_Order_Management_System.
## Intoduction
The Online E Commerce and order Management System is a web based application where customer can search Product add item to their shopping cart make Payment and track their order.
## StakeHolders
1. Customer
2. Admin
3. Product_Owner
4. Management_team
5. Supplier
## User Story
| US-01 | As a Customer,I want to search and Filter the Products ,so that i can can find  the Products i need |
| US-02 | As a Customer, I want to add and remove items from my shopping cart, so that I can manage my order before checkout.|
| US-03 | As a Customer, I want to make secure online payments, so that I can complete my purchase safely.|
| US-04 | As a Customer, I want to track my orders, so that I can know the current delivery status.|
| US-05 | As a Store Admin, I want to add, edit, and delete product listings, so that I can manage the product catalog.|
| US-06 | As a Store Admin, I want to receive low-stock alerts, so that I can restock products on time.|
| US-07 | As a Customer, I want to give product ratings and reviews, so that I can share my shopping experience with others.|
| US-08 | As a Customer, I want to request returns and refunds within 7 days of delivery, so that I can get a refund for defective products.|

## Acceptance Criteria (Given-When-Then)
### US-01: Search and Filter Products
**Given:** A customer is on the homepage.
**When:** The customer enters a product name in the search box.
**Then:** The system displays matching products.

### US-02: Shopping Cart Management
**Given:** A customer is viewing an available product.
**When:** The customer clicks the Add to Cart button.
**Then:** The product is added to the shopping cart and the cart count is updated.

### US-03: Secure Online Payment
**Given:** A customer has added products to the cart.
**When:** The customer selects a payment method and completes the payment.
**Then:** The system confirms the order and generates an Order ID.

### US-04: Order Tracking
**Given:** A customer has successfully placed an order.
**When:** The customer opens the My Orders page.
**Then:** The system displays the current order status and expected delivery date.

### US-05: Manage Product Listings
**Given:** A Store Admin is logged into the Admin Dashboard.
**When:** The admin adds a new product with valid details.
**Then:** The product is saved and displayed in the product catalog.

### US-06: Low-Stock Alerts
**Given:** A product has a minimum stock limit of 5 units.
**When:** The product stock becomes less than 5 units.
**Then:** The system sends a low-stock notification to the Store Admin.

### US-07: Product Ratings and Reviews
**Given:** A customer has purchased and received a product.
**When:** The customer submits a rating and review.
**Then:** The system saves and displays the review.

### US-08: Return and Refund
**Given:** A customer has received a product within the last 7 days.
**When:** The customer submits a valid return request.
**Then:** The system registers the return request and displays its status.

## 6. Definition of Ready (DoR)

- Description is clear.
- Acceptance criteria are defined.
- Story is estimated.
- Dependencies are identified.
- Story is prioritized.

## 7. Definition of Done (DoD)
- Coding is completed.
- Code is reviewed.
- Unit testing is completed.
- Quality testing is passed.
- Documentation is updated.
- Feature is deployed to staging.
