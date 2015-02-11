# Contents
* [UC 04.01.01][04.01.01]
* [UC 04.02.01][04.02.01]
* [UC 04.03.01][04.03.01]
* [UC 04.04.01][04.04.01]
* [UC 04.05.01][04.05.01]
* [UC 04.06.01][04.06.01]
* [UC 04.07.01][04.07.01]
* [UC 04.08.01][04.08.01]

[home]: https://github.com/myproject/wiki/Home
[techdocs]: https://github.com/myproject/wiki/Technical-documentation
[usermanual]: https://github.com/myproject/wiki/User-manual

[04.01.01]: #04.01.01
[04.02.01]: #04.02.01
[04.03.01]: #04.03.01
[04.04.01]: #04.04.01
[04.05.01]: #04.05.01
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
    <td class="tg-031e">Claimant presses the New Expense button.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the expense date, category, a textual description, amount spent, and unit of currency.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">A New Expense with the specified date, category, a textual description, amount spent, and unit of currency is added to the preselected Claim's list of expenses and is displayed in the expense list screen.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Claimant to enter the date the expense occurred, the category of the expense, a textual description, amount spent and unit of currency.</li>
            <li>Claimant fills in the fields, category and unit of currency are spinners.</li>
            <li>Claimant presses button to add the expense to the claim.</li>
            <li>System displays Expense List with newly created Expense within the list.</li>
        </ol>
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
    <td class="tg-031e">Create an expense claim that records one or more destinations of travel and an associated reason for traveling to each destination.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant selects the Claim they want to add destinations to from the Claim List</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the destination they want to add and the reason for traveling to that destination.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim which had destinations added displays on its information screen that these destinations were added.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows Claimant their current list of claims</li>
            <li>Claimant selects the claim they wish to add a destination to</li>
            <li>System shows Claimant information about the selected claim</li>
            <li>Claimant presses the add new destination button</li>
            <li>System prompts user to enter destination location and reason for travel</li>
            <li>Claimant fills out fields</li>
            <li>Claimant presses button to finish claim</li>
            <li>System displays the selected claim with updated destination list</li>
        </ol>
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
    <td class="tg-031e">View an expense claim and its details.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant selects the claim they wish to view details for from the claim list.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows which expense claim they wish to view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim which was selected has its details displayed on the screen.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows Claimant their current list of claims</li>
            <li>Claimant selects the claim they wish to view to</li>
            <li>System shows Claimant information about the selected claim</li>
        </ol>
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
    <td class="tg-031e">Edit an expense claim if changes are still allowed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant long presses the claim they wish to edit and then selects the edit button.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows which claim they wish to edit and that claim can still be changed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim details have been updated to reflect what the claimant has changed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows Claimant their current list of claims</li>
            <li>Claimant long clicks the claim they wish to edit</li>
            <li>System shows Claimant current information about the selected claim</li>
            <li>Claimant presses whichever field they wish to edit</li>
            <li>Claimant enters appropriate information for the field</li>
            <li>Claimant presses button to finish editing claim</li>
            <li>System displays the selected claim with updated information</li>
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
    <td class="tg-031e">Delete an expense claim if changes are still allowed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant long presses the claim they wish to delete from the claim list and then selects the delete button.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows which claim they wish to delete and the claim can still be changed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim that was deleted no longer appears in the claims list.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows Claimant their current list of claims</li>
            <li>Claimant long presses the claim they wish to delete</li>
            <li>Claimant selects delete from menu that pops up</li>
            <li>System displays list without the claim that was deleted</li>
        </ol>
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
    <td class="tg-031e">Save entered data so that it does not become lost.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant creates, edits, or deletes a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant creates a claim or changes information about a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim will save the claim/changes made and is persistent.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>Claimant creates/edits/deletes a claim</li>
            <li>System updates information about the claim</li>
            <li>System saves information about the claim</li>
        </ol>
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
    <td class="tg-031e">Save entered data so that it does not become lost.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant creates, edits, or deletes a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant creates a claim or changes information about a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim will save the claim/changes made and is persistent.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>Claimant creates/edits/deletes a claim</li>
            <li>System updates information about the claim</li>
            <li>System saves information about the claim</li>
        </ol>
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
    <td class="tg-031e">Save entered data so that it does not become lost.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant creates, edits, or deletes a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant creates a claim or changes information about a claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim will save the claim/changes made and is persistent.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>Claimant creates/edits/deletes a claim</li>
            <li>System updates information about the claim</li>
            <li>System saves information about the claim</li>
        </ol>
    </td>
  </tr>
</table>