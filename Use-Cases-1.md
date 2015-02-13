# Expense Claims / Overall - Use Cases
* [UC 01.01.01][01.01.01]
* [UC 01.02.01][01.02.01]
* [UC 01.03.01][01.03.01]
* [UC 01.04.01][01.04.01]
* [UC 01.05.01][01.05.01]
* [UC 01.06.01][01.06.01]

[01.01.01]: #01.01.01
[01.02.01]: #01.02.01
[01.03.01]: #01.03.01
[01.04.01]: #01.04.01
[01.05.01]: #01.05.01
[01.06.01]: #01.06.01
<hr>

<!-- Use Case 01.01.01 -->
<a name="01.01.01"></a> 
### UC 01.01.01 Test Cases:
    public void testNewClaim() {
        String name = "test";
        Date sDate = new Date(123)
        Date eDate = new Date(456)
        Claim newClaim = new Claim(name, sDate, eDate);
        assertTrue("Names should match", newClaim.getName().equals(name));
        assertTrue("Start date should match", newClaim.getStartDate().equals(sDate));
        assertTrue("End date should match", newClaim.getEndDate().equals(eDate));
    }

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.01.01 - NewClaim</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Create an expense claim that records the name, starting date, and ending date of the claim.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant presses the New Claim button</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows the name, starting date, and ending date of the claim they want to create</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">A new clam with the specified name, starting date, and ending date appears on the Claims List screen.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System prompts Claimant to enter name, starting date, and ending date</li>
            <li>Claimant fills in the fields</li>
            <li>Claimant presses button to make new claim</li>
            <li>System displays Claim List with newly created Claim within the list</li>
        </ol>
    </td>
  </tr>
</table>

<!-- Use Case 01.02.01 -->
<a name="01.02.01"></a> 
### UC 01.02.01 Test Cases:
    public void testAddDestinaion() {
        Claim newClaim = new Claim();
        String l1 = "Place";
        String r1 = "Reason";
        String l2 = "Place 2";
        Stirng r2 = "Reason 2";
        Destination newDestination = new (l1, r1);
        Destination secDestination = new (l2, r2);
        assertFalse("The two destinations should be different", 
                    newDestination.equals(secDestination));
        assertTrue("Place should match", newDestination.getLocation.equals(l1));
        assertTrue("Reason should match", newDesination.getReason.equals(r2));
    }
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.02.01 - AddDestinaion</th>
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

<!-- Use Case 01.03.01 -->
<a name="01.03.01"></a> 
### UC 01.03.01 Test Cases:
    public void testClaimDisplayed() {
        ViewClaimActivity activity = startWithClaim();
        View allViews = activity.getWindow().getDecorView();
        TextView claimName = (TextView) activity.findViewById(R.id.claimNameText);
        TextView startDate = (TextView) activity.findViewById(R.id.startDateText);
        TextView endDate = (TextView) activity.findViewById(R.id.endDateText);
        ViewAsserts.assertOnScreen(allViews, (View) claimName);
        ViewAsserts.assertOnScreen(allViews, (View) startDate);
        ViewAsserts.assertOnScreen(allViews, (View) endDate);
    }

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.03.01 - ClaimDisplayed</th>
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

<!-- Use Case 01.04.01 -->
<a name="01.04.01"></a> 
### UC 01.04.01 Test Cases:
    public void testCantEditClaim() {
        String name = "test";
        Date sDate = new Date(123);
        Date eDate = new Date(456);
        String diffName = "tester";
        Date diffSDate = new Date(789);
        Claim newClaim = new Claim(name, sDate, eDate);
        newClaim.setCanEdit(false);
        newClaim.setName(diffName);
        newClaim.setStartDate(diffSDate);
        assertTrue("Name should not have changed", newClaim.getName.equals(name));
        assertTrue("Start date should not have changed", 
                    newClaim.getStartDate.equals(sDate);
        assertTrue("End date should not have changed", 
                    newClaim.getEndDate.equals(eDate));
    }

    public void testCanEditClaim() {
        String name = "test";
        Date sDate = new Date(123);
        Date eDate = new Date(456);
        String diffName = "tester";
        Date diffSDate = new Date(789);
        Claim newClaim = new Claim(name, sDate, eDate);
        newClaim.setCanEdit(true);
        newClaim.setName(diffName);
        newClaim.setStartDate(diffSDate);
        assertTrue("Name should have changed", newClaim.getName.equals(diffName));
        assertTrue("Start date should have changed", 
                    newClaim.getStartDate.equals(diffSDate);
        assertTrue("End date should not have changed", 
                    newClaim.getEndDate.equals(eDate));
    }

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.04.01 - Edit Claim</th>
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

<!-- Use Case 01.05.01 -->
<a name="01.05.01"></a> testCantEditClaim
### UC 01.05.01 Test Cases:
    public void testCantDeleteClaim() {
        String name = "test";
        Date sDate = new Date(123);
        Date eDate = new Date(456);
        Claim newClaim = new Claim(name, sDate, eDate);
        ClaimList claimsList = new ClaimList();
        claimsList.add(newClaim);
        newClaim.setCanEdit(false);
        claimsList.remove(newClaim);
        assertEquals("Count should still be one", claimsList.getCount(), 1);
    }

    public void testCanDeleteClaim() {
        String name = "test";
        Date sDate = new Date(123);
        Date eDate = new Date(456);
        Claim newClaim = new Claim(name, sDate, eDate);
        ClaimList claimsList = new ClaimList();
        claimsList.add(newClaim);
        newClaim.setCanEdit(true);
        claimsList.remove(newClaim);
        assertEquals("Count should be zero", claimsList.getCount(), 0);
    }
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.05.01 - Delete Claim</th>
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

<!-- Use Case 01.06.01 -->
<a name="01.06.01"></a> 
### UC 01.06.01 Test Cases:
	public void testSavedData() {
		String name = "Justin";
		Date sDate = new Date(123);
		Date eDate = new Date(456);
		ClaimList claims = new ClaimList();
		Claim claim = new Claim(name, sDate, eDate); 
		claims.add(claim);
		claims.saveList();

		ClaimList claims2 = new ClaimList();
		claims2.loadList();

		assertEquals("Two claim lists are not equal", claims, claims2);
	}

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.06.01 - SavedData</th>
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
    <td class="tg-031e">Claimant creates a claim or changes informtestCantEditClaimation about a claim.</td>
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