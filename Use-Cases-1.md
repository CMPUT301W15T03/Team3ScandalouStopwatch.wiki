<!-- Use Case 01.01.01 -->
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.01.01</th>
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
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 01.02.01</th>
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

