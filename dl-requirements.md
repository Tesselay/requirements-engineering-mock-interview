# Requirements Engineering - Interview for Repair Platform
## Info
Project Name: RepairDesk

A WebApp to book repairs of parts, integrated with the existing PartStudio platform.

### Stakeholder
- Steve (PO)
- Workshop Lead
- Technicians
- Customer: Maintenance Engineer
- Aidivn IT Team

Steve reachable by E-Mail, will reply in a day. Otherwise Workshop Lead will reply.

### Business Goal
Half as many calls in the peak maintenance season.

### Company Data

- Customers are mostly Maintenance Engineers
- Customers are from EU, mostly Germany, Austria, Netherlands & Poland
- 3000 Repairs / Year - more per week from January to March than the remaining year - First Quarter spike
- Courier works Monday to Friday
- Roughly 20 Repairs / Day, less if less technicians are available
- Technician and Workshop Lead do repairs

### Current Workflow

1. Customer writes email or calls service hotline
2. Someone writes details into a spreadsheet
3. Customer ships part
4. Optional: Customer calls to query status
5. Parts are sent back

## Target
### Target Prototype

1. Customer logs in with PartStudio account
2. Customer books Refurbishment from a selection of options
3. Customer gets a confirmation email with link
4. Customer gets an SMS when part is shipped back

### Full Target

1. Customer logs in
2. Customer books Refurbishment from a selection of options
3. Customer inputs data
4. Customer gets a confirmation email with link
4a. Link shows status
4b. Link allows canceling
5. Item is inspected
5a. If additional damage is found, customer can confirm additional repair if above 300€
5aa. If extra repair is declined, only do what is booked
5ab. If extra repair is accepted, do repair and add cost
7. Customer gets an SMS when part is shipped back

### Examples

<img width="780" height="383" alt="image" src="https://github.com/user-attachments/assets/030bc158-ab77-4b6b-a207-5012ed93e2da" />

- Example A in its own color without rating
- Example B without account creation - login via PartStudio only
- Example C for workshop

### Acceptance Criteria
Half as many calls in peak maintenance season.
The *Workshop Lead* can book test parts on their phone and the process concludes all the way to the parts being shipped without a single phone call.

### Maintenance
IT department maintains the platform after launch.

### Questions
- What to do when a customer does not reply for additional repairs? Wait, and if so, for how long?
- PartStudio reachable from RepairDesk as well?
- Does "Keep it small" mean a small scope of functionality and simplicity or does it mean the compute requirements should stay low?
- Will the technicians wear gloves when typing in extra work after inspection?
- Does every technician have their own tablet or a single one for the whole floor?
- How big is the tablet?
- Should the website be publicly accessible or only by users authenticated with PartStudio?
- Should the booking page have no login button at all or is it about account creation specifically?
- How long does a call for refurbishment take on average?

## Tasks
### Requirements

#### Workshop Lead Settings
- (F) The *Workshop Lead* must be able to set a daily workload.
- (F) The *Workshop Lead* must be able to block days from booking.
- (F) The *Workshop Lead* must be able to adjust prices.
- (Q) Prices must be adjustable at least twice a year.

#### Booking
- (F) Customers must be able to book an available date.
- (F) The system must keep track of active bookings and disable days based on their capacity or configuration.
- (C) Only Monday to Friday should be bookable.
- (F) The customer should be able to book one of the following options:
  - Inspection for 149€
  - Standard Refurbishment for 490€
  - Express (48h) Refurbishment for 890€
  - Other should book an Inspection
- (F) The user must be able to input customer data during booking.
- (F) The customer data input must include: part number, problem description, return address, mobile number and booking day.
- (F) During booking the system should show a calendar view with visual hints on booking capability.
- (F) The customer must get a confirmation email with a link to a status display and cancel function.
- (F) The system must keep track of and display the status of an order.
- (F/C) For up to 48 hours before a planned workload, the customer must be able to cancel a workload.
- (C) Canceling a workload up to 48 hours before must be free.
- (C) The customer-side booking page should not have an account creation button.
- (F) The booking process must support mobile devices.
- (Q) The booking process should be faster than calling.

#### Repair
- (F) When the part is shipped back, the customer must get a information SMS.
- (F) *Technician's*/The *Workshop Lead* must be able to cancel workloads without time restriction.
- (F) *Technician's*/The *Workshop Lead* must be able to add a fee for cancellation.
- (F) *Technician's* must be able to inspect a daily workload list.
- (Q) The daily workload list must be inspectable by morning.
- (F/Q) *Technician's* must be able to change the status of a repair with a single button.
- (C) Any added repairs above 300€ should not be done without confirmation.
- (F) The status screen must support the following options: Received, In Inspection, In Repair, Waiting for Spare Parts, Shipped Back
- (F/Q) The status change buttons must be at least 5cm wide and 2,5cm high and have a font size of at least 32px. (With Gloves on)
- (Q) The UI must have a contrast above 1. (readable on dirty screens)
- (F) *Technician's* must be able to add issues to a customer workload.
- (C) Spare parts must be ordered with the old inventory system.
- (F) Each repair order should be displayed as a separate tile.

#### User 
- (C) The system must use accounts from PartStudio.
- (C) The system must not allow its own account management.
- (F) A customer should be able to follow their repair through the following stages:
  - Received
  - In Inspection
  - In Repair
  - Waiting for Spare Parts
  - Shipped Back

#### Payment
- (F) The system must support invoices for payment.
- (C) Invoices must be generated by the in-house ERP.
- (F) The order number must be on the invoice.

#### Other
- (Q) The Colors of the UI need to match PartStudio.
- (C) The system must not have a rating system.
- (C) The system must not read in or display customer reviews.
- (C) The system must have no chat.
- (Q) The system must available in German and English.
- (C) Customer PII is stored encrypted.
- (C) Customer PII stays in the EU.
- (F) Reachable from PartStudio with a button in their menu.
- (C) The domain must be part of the aidivn.de domain. (Provided by IT Department)
- (Q) The application should be simple to understand. ("Keep it small")
- (C) Photos on website never show customer logo. (Photos are provided by Steve)
- (F) The system should display a short guide on price adjustment for the *Workshop Lead*
- (C) Only fictional customer data should be used during testing.
- (Q) The system must handle 3000 booking processes per year.
- (Q) The system must handle a booking spike in the first quarter of the year.
- (C) The first release must include: Booking, Login, Full Days Blocked, Confirmation, Status, Shipped Back SMS, Daily Workload List, Lead Settings
- (C) The first release must be ready by February 2027.

#### Nice-to-have
- The *Workshop Lead* must have a weekly overview of bookings
- (F) The system must support card for payment.
- (Q) The system must available in French.
- (F/C) A customer must be able to optionally add up to 2 damage photos during booking.
- (C) A tracking link from the Courier should be provided to the customer.
- (F) If the repair cost for additional damage exceeds 300€, the customer must get a confirmation SMS that returns their choice.
- (F) The customer should be able to decline repairs for damage exceeding 300€.

### Use Case Diagram

<img width="1069" height="802" alt="image" src="https://github.com/user-attachments/assets/46ab695c-d5cb-4901-a7b7-aa0c802299df" />

### Component Diagram

<img width="1045" height="616" alt="image" src="https://github.com/user-attachments/assets/99c3bad9-a98d-4ab3-87de-00eba147edd1" />
