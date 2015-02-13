# Contents
* [UC 04.01.01][04.01.01]
* [UC 04.02.01][04.02.01]
* [UC 04.02.02][04.02.02]
* [UC 04.03.01][04.03.01]
* [UC 04.03.02][04.03.02]
* [UC 04.04.01][04.04.01]
* [UC 04.05.01][04.05.01]
* [UC 04.05.02][04.05.02]
* [UC 04.06.01][04.06.01]
* [UC 04.07.01][04.07.01]
* [UC 04.08.01][04.08.01]

[home]: https://github.com/myproject/wiki/Home
[techdocs]: https://github.com/myproject/wiki/Technical-documentation
[usermanual]: https://github.com/myproject/wiki/User-manual

[04.01.01]: #04.01.01
[04.02.01]: #04.02.01
[04.02.02]: #04.02.02
[04.03.01]: #04.03.01
[04.03.02]: #04.03.02
[04.04.01]: #04.04.01
[04.05.01]: #04.05.01
[04.05.02]: #04.05.02
[04.06.01]: #04.06.01
[04.07.01]: #04.07.01
[04.08.01]: #04.08.01
<hr>

<!-- Use Case 04.01.01 -->
<a name="04.01.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.01.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Create an Expense item that have a date the expense was incurred, a category, a textual description, amount spent, and unit of currency.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant initiates expense addition to a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the expense date, category, a textual description, amount spent, and unit of currency.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">A New Expense with the specified date, category, a textual description, amount spent, and unit of currency is added to the preselected Claim's list of expenses and is displayed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Claimant to enter expense information.</li>
            <li>Claimant fills in the fields.</li>
            <li>Claimant initiates adding the expense to the claim's list.</li>
            <li>System displays expenses for the claim.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>3.0. Required fields are not filled or in wrong format.</dd>
            <dd>3.1. System prompts Claimant which fields need filling or editing.</dd>
            <dd>3.3. Return to step 2.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.02.01 -->
<a name="04.02.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.02.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">When creating an expense the options for the category of the expense are air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant goes to fill in category field of an expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the category of their added expense and other details.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense being added is updated in the claims list of expenses.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Claimant to enter expense information.</li>
            <li>Claimant fills in the fields including picking a specified category for the category.</li>
            <li>Claimant initiates adding the expense to the claim's list.</li>
            <li>System displays expenses for the claim.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>3.0. Required fields are not filled or in wrong format.</dd>
            <dd>3.1. System prompts Claimant which fields need filling or editing.</dd>
            <dd>3.3. Return to step 2.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.02.02 -->
<a name="04.02.02"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.02.02</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">When editting an expense the options for the category of the expense are air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant goes to edit the category field of an expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the category of their edited expense and other details they wish to edit.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense being edited is updated in the claims list of expenses.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Claimant to edit expense information.</li>
            <li>Claimant edits wanted fields including picking a specified category for the category.</li>
            <li>Claimant initiates editing the expense in the claim's list.</li>
            <li>System displays expenses for the claim.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>3.0. Required fields are not filled or in wrong format.</dd>
            <dd>3.1. System prompts Claimant which fields need filling or editing.</dd>
            <dd>3.3. Return to step 2.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.03.01 -->
<a name="04.03.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.03.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">When creating an expense the options for the currency type of the expense are CAD, USD, EUR, GBP, CHF, JPY, or CNY.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant initiates adding an expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the currency of their added expense</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense being added is updated in the claims list of expenses.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Claimant to enter expense information.</li>
            <li>Claimant fills in the fields including picking a specified currency.</li>
            <li>Claimant initiates adding the expense to the claim's list.</li>
            <li>System displays expenses for the claim.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>3.0. Required fields are not filled or in wrong format.</dd>
            <dd>3.1. System prompts Claimant which fields need filling or editing.</dd>
            <dd>3.3. Return to step 2.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.03.02 -->
<a name="04.03.02"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.03.02</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">When editing an expense the options for the currency type of the expense are CAD, USD, EUR, GBP, CHF, JPY, or CNY.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant initiates editing an expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the new currency of the expense they're editing.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense being edited is updated in the claims list of expenses.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Claimant to edit expense information.</li>
            <li>Claimant edits fields including picking a new specified currency.</li>
            <li>Claimant initiates editing the expense to the claim's list.</li>
            <li>System displays expenses for the claim.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>3.0. Required fields are not filled or in wrong format.</dd>
            <dd>3.1. System prompts Claimant which fields need filling or editing.</dd>
            <dd>3.3. Return to step 2.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.04.01 -->
<a name="04.04.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.04.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Can flag or un-flag any expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant long clicks the expense they want to flag from the expense list of a previously selected claim and presses the flag/unflag option from the alert dialog.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows which expense from which claim they want to flag or unflag.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense list has been updated to reflect the flag change.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows the Claimant their current list of expenses for the Claim they have previously selected.</li>
            <li>Claimant long presses the expense they wish to flag/unflag.</li>
            <li>System alert dialog pops up with the options to delete, edit or flag/unflag.</li>
            <li>Claimant presses the flag/unflag button.</li>
            <li>The expense is updated to be flagged or unflagged.</li>
            <li>The expense is updated in the list to display the change.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 04.05.01 -->
<a name="04.05.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.05.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Display all of the details of an expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant views expenses of a selected claim by swiping left or right on a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the claim and expense from that claim that they want to view the details for.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense details are shown to the user.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows the Claimant their current list of claims.</li>
            <li>The Claimant swipes left or right on the claim they wish to view expense details for.</li>
            <li>System displays the expense list for that claim.</li>
            <li>The Claimant can find the expense they want and see the details on the expense list for that claim itself.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 04.05.02 -->
<a name="04.05.02"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.05.02</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Display all of the details of an expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant views expense details for an expense by long clicking on an expense and selecting edit option.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the claim and expense from that claim that they want to view the details for.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense details are shown to the user.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows the Claimant their current list of claims.</li>
            <li>The Claimant swipes left or right on the claim they wish to view expense details for.</li>
            <li>System displays the expense list for that claim.</li>
            <li>The Claimant long clicks on the expense they want to see the details for.</li>
            <li>System displays an alert dialog with the edit option present.</li>
            <li>Claimant presses edit option.</li>
            <li>System displays details of that expense to the screen.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>6.0. Claim is not allowed to be modified.</dd>
            <dd>6.1. System displays that expense cannot be edited.</dd>
            <dd>6.2. Return to step 3.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.06.01 -->
<a name="04.06.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.06.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Edit an expense if changes are still allowed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant long presses the expense they wish to edit and then selects the edit button.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the expense they wish to edit, which claim it is a part of and whether the claim can be edited or not.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense which was selected has its details displayed on the screen.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows the Claimant their current list of expenses for their preselected claim.</li>
            <li>Claimant long clicks the claim they wish to edit and then selects the edit button.</li>
            <li>System shows Claimant current information about the selected expense.</li>
            <li>Claimant presses whichever field they wish to edit.</li>
            <li>Claimant enters appropriate information for the field.</li>
            <li>Claimant presses button to finish editing expense.</li>
            <li>System displays the selected expense with updated information.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>2.0. Claim is not allowed to be modified.</dd>
            <dd>2.1. System displays that expense cannot be edited.</dd>
            <dd>2.2. Return to step 1.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.07.01 -->
<a name="04.07.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.07.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Delete an expense item if changes are still allowed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant long presses the expense they wish to delete and then selects the delete button.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the expense they wish to delete, which claim it is a part of and whether the claim can changed or not.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense being deleted no longer appears in the claims list of expenses.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows Claimant their current list of expenses for the preselected claim.</li>
            <li>Claimant long presses the expense they wish to delete.</li>
            <li>Claimant selects delete from the menu that pops up.</li>
            <li>System displays the list without the expense that was deleted.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>3.0. Claim is not allowed to be modified.</dd>
            <dd>3.1. System displays that expense cannot be deleted.</dd>
            <dd>3.2. Return to step 1.</dd>
       </dl>
    </td>
  </tr>
</table>

<!-- Use Case 04.08.01 -->
<a name="04.08.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 04.08.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Have minimal required navigation in the user interface for adding an expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant long presses an claim and then selects add Expense option.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows which claim they want to add the new expense to and that expenses details.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The expense list for the specified claim is updated with the new expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System displays all current claims.</li>
            <li>Claimant long presses claim.</li>
            <li>System menu appears with options to view/edit claim, delete claim or add expense to claim.</li>
            <li>Claimant presses add expense button.</li>
            <li>System prompts Claimant to enter the date the expense occurred, the category of the expense, a textual description, amount spent and unit of currency.</li>
            <li>Claimant fills in the fields, category and unit of currency are spinners.</li>
            <li>Claimant presses button to add the expense to the claim.</li>
            <li>System displays Expense List with newly created Expense within the list.</li>
        </ol>
    </td>
  </tr>
<tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
       <dl>
            <dd>4.1. Claim is not allowed to be modified.</dd>
            <dd>4.2. System prompts Claimant that claim cannot be modified.</dd>
            <dd>4.3. Return to step 1.</dd>
            <dd>7.1. Required fields are not filled or in wrong format.</dd>
            <dd>7.2. System prompts Claimant which fields need filling or editing.</dd>
            <dd>7.3. Return to step 1.</dd>
       </dl>
    </td>
  </tr>
</table>