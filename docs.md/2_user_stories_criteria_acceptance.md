## User Stories and Acceptance Criteria

# User Story 1

As an aggregator, I want to register a farmer so that I can identify who supplied each order.

# Acceptance Criteria
	•	Farmer name is required
	•	Farmer appears in supplier list
	•	Supplier can be reused for multiple orders

# User Story 2

As an aggregator, I want to enter quantity and unit price so that the total is calculated automatically.

# Acceptance Criteria
	•	Total = quantity × unit price
	•	Total updates instantly on input
	•	Manual editing of total is not allowed

# User Story 3

As an aggregator, I want to generate a printable receipt so that both parties have proof of the transaction.

# Acceptance Criteria
	•	Receipt shows supplier, qty, price, total, date
	•	Receipt is printable on A4
	•	Receipt can be re-opened later

# User Story 4

As a farmer, I want a clear receipt so that I can trust the payment amount.

# Acceptance Criteria
	•	Values are clearly labeled
	•	No hidden calculations
	•	Simple language, no technical terms

# User Story 5

As an admin, I want to see today’s total orders and value so that I can monitor daily performance.

# Acceptance Criteria
	•	Dashboard shows today’s count
	•	Dashboard shows total monetary value
	•	Data updates from database

# User Story 6

As an admin, I want login protection so that unauthorized people cannot alter records.

# Acceptance Criteria
	•	Login required before dashboard access
	•	Invalid login shows error message
	•	Sessions prevent unauthorized access