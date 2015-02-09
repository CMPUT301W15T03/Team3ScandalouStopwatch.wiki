# Glossary of Terms Used By Team3ScandalouStopwatch

### Claim Tracker
Claim Tracker is the working title of this app. It is an Android application made for CMPUT 301 that allows users to create, edit, view, delete, send, and approve expense claims. 

### User
A user of Claim Tracker is either a Claimant or an Approver (any user can be both, but not at the same time). A user may access any feature of Claim Tracker so long as they are on the appropriate setting (Claimant or Approver).

### Claimant
A Claimant is a user with access to the following features: creating new claims, editing viable claims, deleting viable claims, adding/deleting/editing expenses on viable claims, viewing all claims and expenses, sending claims for approval. A Claimant may not: edit/delete non-viable claims, add/delete/edit expenses on non-viable claims, approve claims.

### Approver
An Approver is a user with access to the following features: viewing all claims and expenses, marking claims as approved. An Approver may not create, edit, or delete claims. 

### Claim
A claim is a statement containing a name, location(s), starting and ending date(s), a description, a status, and a list of expenses, which includes a total of each currency spent.

### Viable Claim
A viable claim is a claim which is neither pending approval nor approved, ie. has not been submitted by the Claimant to the Approver.

### Expense
An expense is another kind of statement that belongs to a claim. It contains a name, category, date, description, monetary amount, and type of currency.

### Status
The status of a claim is one of three options: unsent, pending approval, or approved. Only Approvers have the power to approve a claim, and only Claimants have the power to send a claim to an Approver for approval.


