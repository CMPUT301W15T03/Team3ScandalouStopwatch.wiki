###ClaimListActivity.java:
    Was setting the screen for approver/user mode in both onCreate and onResume, so these lines
    of code were extracted into its own method - setScreenMode();
    
    Also extracted code from onCreate into two more methods: setApplicationUser() for setting
    the user when coming into this activity and setButtons() for setting all the onClicks for
    view elements.
    
    Suggested that tagsList and tagsBooleanArray should be extracted but tagsBooleanArray is
    used in just this activity so the refactoring was not performed. 
    
###ExpenseListActivity.java:
    Long Method smell for when the activity updated the totals textview at the bottom of the 
    screen. This method was not broken up, but instead extracted into the Claim class as it makes
    sense that the Claim itself calculates its own total string rather than the activity.
    
###UserSelectActivity.java:
    UserSelectActivity had a God Class smell since it create and set all the information in the
    UserInformationDialog. Extracted this into a DialogCreator class that the activity now talks
    to to get the UserInformationDialog.
    
###EditClaimActivity.java:
    Activiy had a God class smell since it was checking all of the current claim's conditions.
    Refactored these methods (canClaimBeSent and checkIncompleteExpenses) into the Claim class.
    
    Pulled out the display elements being set from onCreate into their own methods so onCreate
    is easier to read what's going on. 
    
    Pulled out getTagsString and getTagsList from the activity and put it into the Claim class
    since it makes more sense to let the claim deal with converting its tagsList to a String and
    back into an ArrayList.
    
###EditExpenseActivity.java:

    The activity was taking care of creating the path for taking a reciept and details for taking
    the picture (God Class) so a separate Photo class was created for the activity to call and
    get the picture back. 
    
###NewClaimActivity.java:

    Setting the destinations views after saving was performed in the NewClaimActivity class. This
    was moved to the Claim class as the claim itself is better suited to update its own views
    than the activity.
    
    Suggested to extract the startDate and endDate onClickListeners but we will not extract it
    as the method it is in is for setting up all the onClickListeners.
    
###NewExpenseActivity.java:

    onCreate had a long method smell so the setting up of the listeners was relocated to the
    setUpListeners() method, making onCreate much easier to read and work with.

###Claim.java:

    Most of the God class suggestions for this class suggested to extract out
    things such as the description, currency, and tags. If any of these 
    variables held more information then just text, the refactoring suggestions
    may have been taken. For the purposes of this application, we did not take
    the suggestions. The long method also related to the currency. 
    
    The feature envy fix suggested moving the calculation between the User's
    home distance and the Claim into the User class. This seem better suited
    as all the Claims are being compared to the User.

###Expense.java:

    Similarily to the Claim class, the God class suggested the Expense class
    should remove most of it's variables. The suggestions are not taken for
    the same reason as the Claim class. 