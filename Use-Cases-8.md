# Expense Claims / Approval - Use Cases

# Contents
* [UC 08.01.01][08.01.01]
* [UC 08.01.02][08.01.02]
* [UC 08.02.01][08.02.01]
* [UC 08.03.01][08.03.01]
* [UC 08.04.01][08.04.01]
* [UC 08.04.02][08.04.02]
* [UC 08.05.01][08.05.01]
* [UC 08.06.01][08.06.01]
* [UC 08.06.02][08.06.02]
* [UC 08.07.01][08.07.01]
* [UC 08.08.01][08.08.01]

[home]: https://github.com/myproject/wiki/Home
[techdocs]: https://github.com/myproject/wiki/Technical-documentation
[usermanual]: https://github.com/myproject/wiki/User-manual

[08.01.01]: #08.01.01
[08.01.02]: #08.01.02
[08.02.01]: #08.02.01
[08.03.01]: #08.03.01
[08.04.01]: #08.04.01
[08.04.02]: #08.04.02
[08.05.01]: #08.05.01
[08.06.01]: #08.06.01
[08.06.02]: #08.06.02
[08.07.01]: #08.07.01
[08.08.01]: #08.08.01
<hr>

<!-- Use Case 08.01.01 -->
<a name="08.01.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.01.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testGetSubmittedClaims() in ClaimsApprovalTest.java</th>
  </tr>   
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver sees all the claims that have been submitted for approval (besides those submitted by Approver).</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Approver" option on the claim list.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">N/A. (If no claims have been submitted, they will see an empty list.)</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">A list of all submitted claims (other than those submitted by Approver) is displayed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System displays a list of all submitted claims.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 08.01.02 -->
<a name="08.01.02"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.01.02</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.01</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testShowClaimDetailsInList() in ClaimsApprovalTest.java</th>
  </tr>   
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">For each claim in the claim list, Approver sees the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Approver" option on the claim list.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">The claim list contains at least one claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">For each claim in the claim list, the claimant name, the travel start date, the destination(s) of travel, the claim status, the total currency amounts and any approver name are displayed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System displays, for each claim, the claimant name, the travel start date, the destination(s) of travel, the claim status, the total currency amounts and any approver name.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 08.02.01 -->
<a name="08.02.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.02.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.02</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testClaimListOrder() in ClaimsApprovalTest.java</th>
  </tr>   
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">The claims list is sorted by travel start date, starting with the oldest.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver navigates to the claims list and chooses the option to sort by travel start date.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">The claim list contains at least one claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claims list is sorted by travel start date, starting with the oldest, and the list view is updated.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System sorts the claims list by travel start date, starting with the oldest.</li>
            <li>System updates the list view.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 08.03.01 -->
<a name="08.03.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.03.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.03</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testShowClaim() in ClaimsApprovalTest.java</th>
  </tr>   
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver sees all the details for a chosen submitted claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses a claim from the submitted claims list.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">At least one claim has been submitted.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">A view containing all the details of the chosen claim is displayed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System displays a view containing all the details of the chosen submitted claim.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 08.04.01 -->
<a name="08.04.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.04.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.04</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testGetExpenses() in ClaimsApprovalTest.java</th>
  </tr>   
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver sees all the expenses for a chosen submitted claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Show expenses" option on the claim view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">N/A. (If no expenses are associated with the chosen claim, they will see an empty list.)</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">A list of all expenses associated with the chosen submitted claim is displayed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System displays a list of all expenses associated with the chosen submitted claim.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 08.04.02 -->
<a name="08.04.02"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.04.02</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.04</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testShowExpenseDetailsInList() in ClaimsApprovalTest.java</th>
  </tr>   
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">For each expense in the expense list for a chosen submitted claim, Approver sees the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt. The list is sorted by date, starting with the oldest.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Show expenses" option on the claim view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">The expense list contains at least one expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">For each expense in the expense list, the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt are displayed, sorted by date with the oldest first.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System displays, for each expense, the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt are displayed, sorted by date with the oldest first.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 08.05.01 -->
<a name="08.05.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.05.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.05</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testShowReceipt() in ClaimsApprovalTest.java</th>
  </tr>    
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver sees the attached photographic receipt for a chosen expense in a submitted claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "View receipt" option on the expense view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">A receipt has been added for the expense.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The photograph of the receipt is displayed.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System displays the photograph of the receipt for the chosen expense.</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 08.06.01 -->
<a name="08.06.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.06.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.06</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testAddApproverComment(), testCommentMyClaim() in ClaimsApprovalTest.java</th>
  </tr>    
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver writes a comment for a chosen submitted claim that explains why the claim was returned or provides accounting details if it is approved.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Add comment" option on the claim view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">No comment has been added to the claim yet.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">Approver's comment is added to the claim; the claim view is updated.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Approver for a comment.</li>
            <li>Approver writes a comment.</li>
      			<li>System saves the comment.</li>
      			<li>System updates the claim view.</li>
        </ol>        
    </td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
        <p>1.1 Approver is Claimant for the chosen claim.</p>
        <p>1.2 System displays that the claim cannot be commented.</p>  
        <p>2.1 Field is filled in incorrectly.</p>
        <p>2.2 System informs Approver of this.</p> 
        <p>2.3 Return to step 2.</p>        
    </td>        
  </tr>   
</table>

<!-- Use Case 08.06.02 -->
<a name="08.06.02"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.06.02</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.06</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testEditApproverComment(), testCommentMyClaim() in ClaimsApprovalTest.java</th>
  </tr>    
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver edits the comment for a chosen submitted claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Edit comment" option on the claim view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">A comment has already been added to the claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The new comment overwrites the old one; the claim view is updated.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Approver for a comment by showing the old comment as editable.</li>        
            <li>Approver writes a new comment.</li>
      	    <li>System saves the new comment over the old one.</li>
      	    <li>System updates the claim view.</li>
        </ol>
    </td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
        <p>1.1 Approver is Claimant for the chosen claim.</p>
        <p>1.2 System displays that the claim cannot be commented.</p>
        <p>2.1 Field is filled in incorrectly.</p>
        <p>2.2 System informs Approver of this.</p> 
        <p>2.3 Return to step 2.</p>        
    </td>      
  </tr>   
</table>

<!-- Use Case 08.07.01 -->
<a name="08.07.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.07.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.07</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testApproveOrReturnClaim(), testApproveOrReturnMyClaim() in ClaimsApprovalTest.java</th>
  </tr>   
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver returns a chosen submitted claim as not approved.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Return claim" option on the claim view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">The claim has not yet been returned or approved.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim's status is changed from "Submitted" to "Returned"; Approver's name is attached to the status; Approver can no longer add a comment to or change the status of the claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System changes the claim status from "Submitted" to "Returned", preventing further edits by Approver.</li>
            <li>System adds Approver's name to the claim status.</li>
        </ol>
    </td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
        <p>1.1 Approver is Claimant for the chosen claim.</p>
        <p>1.2 System displays that the claim cannot be returned.</p>  
    </td>     
  </tr>   
</table>

<!-- Use Case 08.08.01 -->
<a name="08.08.01"></a> 
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 08.08.01</th>  
  </tr>
  <tr>
    <th align="Left" class="tg-031e">User Story:</th>
    <td class="tg-031e">US 08.08</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Test Cases:</th>
    <td class="tg-031e">testApproveOrReturnClaim(), testApproveOrReturnMyClaim() in ClaimsApprovalTest.java</th>
  </tr>  
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Approver</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Approver approves a chosen submitted claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Approver chooses the "Approve claim" option on the claim view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">The claim has not yet been returned or approved.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The claim's status is changed from "Submitted" to "Approved"; Approver's name is attached to the status; Approver can no longer add a comment to or change the status of the claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System changes the claim status from "Submitted" to "Approved", preventing further edits by Approver.</li>
            <li>System adds Approver's name to the claim status.</li>
        </ol>
    </td>    
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Exceptions:</td>
    <td class="tg-031e">
        <p>1.1 Approver is Claimant for the chosen claim.</p>
        <p>1.2 System displays that the claim cannot be approved.</p>  
    </td>     
  </tr>  
</table>
