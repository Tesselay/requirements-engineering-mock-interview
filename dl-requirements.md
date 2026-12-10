# Requirements Engineering - Interview for Repair Platform

## Current

1. Customer writes email or calls service hotline
2. Someone writes details into a spreadsheet
3. Customer ships part
4. Optional: Customer calls to query status
5. Parts are sent back

## Data

- Customers are mostly Maintenance Engineers
- Customers are from EU, mostly Germany, Austria, Netherlands & Poland
- 3000 Repairs / Year - more per week from January to March than the remaining year - First Quarter spike
- Courier works Monday to Friday
- Roughly 20 Repairs / Day, less if less technicians are available
- Technician and Workshop Lead do repairs

### Stakeholder

- Steve (PO)
- Workshop Lead
- Technicians
- Customer: Maintenance Engineer

Steve reachable by E-Mail, will reply in a day. Otherwise Workshop Lead will reply.

## Goal

Project Name: RepairDesk

A WebApp to book repairs of parts, integrated with the existing PartStudio platform.

### First Version

1. Customer logs in with PartStudio account
2. Customer books Refurbishment from a selection of options
3. Customer gets a confirmation email with link
4. Customer gets an SMS when part is shipped back

### Full Version

1. Customer logs in
2. Customer books Refurbishment from a selection of options
3. Customer inputs data
4. Customer gets a confirmation email with link
4a. Link shows status
4b. Link allows canceling
5. Item is inspected
5a. If additional damage is found, customer can confirm additional repair
6. Customer gets an SMS when part is shipped back

#### Booking Options
- Inspection: 149€
- Standard Refurbishment: 490€
- Express (48h) Refurbishment: 890€
- Other: Basically Inspection

#### Data Input Options
- Part Number
- Problem Description
- Optional: Photos (nice-to-have)
- Return address
- Mobile number
- Booking Day

#### Status Options
- Received
- In Inspection
- In Repair
- Waiting for Spare Parts
- Shipped Back

### Requirements

- Technician's set Status
- Workshop Lead sets daily workload
- Workshop Lead can block days (e.g. for holidays or inventory days
- Workshop Lead can adjust prices at least twice a year
- Workshop Lead can view a weekly overview of bookings (nice-to-have)
- When workload is filled, no further bookings possible
- Booking days only Monday to Friday
- Canceling free up to 48 hours before planned day
- Canceling with fee after that and only via call
- Technicians can inspect daily workload list in the morning
- Technicians can change status with tap of a button while having gloves on
- UI is still readable with a dirty screen
- Authentication with PartStudio account - no 2 accounts
- If additional damage and repair cost over 300€, customer gets a confirmation SMS
- UI needs to match PartStudio
- No Rating System
- No Customer Review
- No Chat
- No Account Creation, integrate with PartStudio account
- If extra repair is declined, only do what is booked
- Bookings mostly via phone
- Booking should be faster than calling
- Pay by invoice via in-house ERP
- Pay by card (nice-to-have, later)
- Order number is on invoice
- German and English supported
- French supported (nice-to-have)
- Names & Phone number stored securely
- Data needs to stay in EU
- Reachable from PartStudio with a button in their menu
- Domain under aidivn.de (provided by IT department)
- Spare Parts are ordered via the old inventory system
- "Keep it small"
- Photos on website never show customer logo (provided by Steve)
- Workshop lead requires a short guide for price adjustment

### Deadline
First product is ready be February 2027, including:
- Booking with Login
- Full days blocked
- Confirmation
- Status
- Shipped back SMS
- List for technicians
- Settings for workshop lead

Important but can come after:
- Extra Work Approval

Nice to have:
- Inspection Photos
- Card pay
- French
- Weekly Overview
- Tracking Link from courier

### Acceptance Criteria
Half as many calls in peak maintenance season.

### Feature Test
Successful when workshop lead can book test parts on their phone and the process concludes all the way to the part being shipped back without a single phone call.

### Maintenance
IT department maintains the platform after launch.

### Examples

<img width="780" height="383" alt="image" src="https://github.com/user-attachments/assets/030bc158-ab77-4b6b-a207-5012ed93e2da" />

- Example A in its own color without rating
- Example B without account creation - login via PartStudio only
- Example C for workshop

### Questions
- What to do when a customer does not reply for additional repairs? Wait, and if so, for how long?
- PartStudio reachable from RepairDesk as well?
- Does "Keep it small" mean a small scope of functionality and simplicity or does it mean the compute requirements should stay low?
- Will the technicians wear gloves when typing in extra work after inspection?
- Does every technician have their own tablet or a single one for the whole floor?
- How big is the tablet?
- Should the website be publicly accessible or only by users authenticated with PartStudio?
