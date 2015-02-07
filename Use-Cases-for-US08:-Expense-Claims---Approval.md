# Use Cases for US08.01

## UC08.01.01: ViewSubmittedClaims

### Participating Actors

Approver

### Goal

Approver sees all the claims, with their respective details, that have been submitted for approval.

### Trigger

Approver navigates to the claims list and chooses the "Submitted" filter.

### Precondition

N/A. (If no claims have been submitted to the Approver, they will see an empty list).

### Postcondition

A list of all claims that have been submitted for approval is displayed.

### Basic Flow

1. System displays a list of all claims that have been submitted for approval.

## UC08.03.01: ViewSubmittedClaim

### Participating Actors

Approver

### Goal

Approver sees all the details of a chosen claim that has been submitted for approval.

### Trigger

Approver chooses a claim from the submitted-filtered claims list.

### Precondition

At least one claim has been submitted for approval.

### Postcondition

A screen containing all the details of the chosen claim is displayed.

### Basic Flow

1. Approver chooses a claim fromthe submitted-filtered claims list.

2. System displays a screen containing all the details of the chosen claim.