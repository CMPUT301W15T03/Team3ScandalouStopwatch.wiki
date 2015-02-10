# Questions to ask Karan

## Question K1

US 08.01 states:

> As an approver, I want to view a list of all the expense claims that were submitted for approval, which have their claim status as submitted, showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.

US 08.02 states:

> As an approver, I want the list of submitted expense claims to be sorted by starting date of travel, in order from oldest to most recent, so that older claims are considered first.

I don't see where the interaction between the user and the system comes into play in 08.02 - that is, I don't see how I could write a use case for 08.02, because there's no "use" aspect. Isn't it just an extension of 08.01, describing how the list should be displayed? Wouldn't the use case that covers 08.01 be able to easily cover 08.02 by simply stating that the displayed list is sorted by travel start date?

## Answer

Yes, its an extension of 08.01. In 08.01 you can sort the list by any way, say by amount of claim, or by claimant name while in 8.02 covers 8.01 by simply sorting it with starting date of travel.

## Question K2

I noticed that all the user stories are numbered ending in .01 (e.g US 08.01.01, 08.02.01, 08.03.01, etc.). Is there a reason for this, or is it just a mistake? Should they not simply be 08.01, 08.02, 08.03, etc.?

## Answer

No, its not a mistake. Its just so as when you may have two parts to a US. 

## Question K3

Can we upload our use cases as .xlsx (Excel) files?

## Answer

I'd strongly suggest you not to do this. Instead you can you project wiki to put excel like tables. Anyways, you will be using project wiki to put all your project part 2 stuff. So you can make pages for individual parts(Release planning, Requirement Specifications, UI Mockup, and Glossary). Then under the RS head, you can say add the individual test cases as tables. That makes it easier for you and as well as me to reference RS whenever we want.