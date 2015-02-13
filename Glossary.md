# Glossary of Terms Used By Team3ScandalouStopwatch

### Scandalou Travel Tracker
Scandalou Travel Tracker is the working title of this app. It is an Android application made for CMPUT 301 that allows users to create, edit, view, delete, send, and approve expense claims. 

### User
A user of Scandalou Travel Tracker is either a Claimant or an Approver (any user can be both, but not at the same time). A user may access any feature of Scandalou Travel Tracker so long as they are on the appropriate setting (Claimant or Approver).

### Claimant
A Claimant is a user with access to the following features: creating new claims, editing viable claims, deleting viable claims, adding/deleting/editing expenses on viable claims, viewing all claims and expenses, and sending claims for approval. A Claimant may not: edit/delete non-viable claims, add/delete/edit expenses on non-viable claims, approve/return claims.

### Approver
An Approver is a user with access to the following features: viewing all claims and expenses, marking claims as approved or returned that are not his own, and adding comments to claims that are not his own. An Approver may not create, edit, or delete claims. 

### Claim
A claim is a statement containing a name, location(s), starting and ending date(s), a description, a status, and a list of expenses, which includes a total of each currency spent.

### Name (Claim)
A claim name is the name provided by the Claimant for a particular claim.

### Location(s)
A location is the geographical place where the Claimant is travelling to. 

### Starting and ending date(s)
A start and end date are two dates which determine the start and end of the trip and the length of said trip.

### Total (Currency)
A total currency is the total amount of a type of currency spent by the claimant. This is the result of the sum of every expense item in the claim.

### Viable Claim
A viable claim is a claim which is neither pending approval (submitted) nor approved, ie. has not been submitted by the Claimant to the Approver.

### Expense
An expense is another kind of statement that belongs to a claim. It contains a name, category, date, description, monetary amount, and type of currency.

### Name (Expense)
A name is the name provided by the Claimant for a particular expense.

### Category
A category is the type of activity in which the claimant expends a particular type of currency.

### Date (Expense)
A date is the date the expense was made.

### Description
A description is a short statement that explains the activity in which the claimant spent currency.

### Monetary Amount
A monetary amount is the quantity of a particular currency that is spent in the expense item.

### Type of Currency
A type of currency is the particular currency that is used in the location where the claimant made the expense.

### Status
The status of a claim is one of four options: in progress, pending approval (or equivalently, submitted), returned, or approved. Only Approvers have the power to approve or return a claim, and only Claimants have the power to send a claim to an Approver for approval.