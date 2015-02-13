# Expense Claims / Offline - Use Cases
* [UC 09.01.01][09.01.01]

[09.01.01]: #09.01.01
<hr>

<!-- Use Case 09.01.01 -->
<a name="09.01.01"></a> 
### UC 09.01.01 Test Cases:

	public void testDataPush() {
		String text = "Charles";
		Date sDate = new Date(123);
		Date eDate = new Date(456);

		ClaimList claims = new ClaimList();
		Claim claim = new Claim(text, sDate, eDate);
		Connection connect = new Connection();
		connect.getConnection();
		connect.save(claims);
	
		ClaimList claims2 = new ClaimList();
		connect.load(claims2);
	
		assertEquals("Loaded claim should be the same", claims, claims2);
	}

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 09.01.01 - DataPushed</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">Be able to work on expense claims and items while offline and push the application information online once there is connectivity.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant works on claim while offline and then gets an online connection.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant is working offline and then gets an online connection.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">The relevant application information is all sent online and is properly stored.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>Claimant works on claims or expense items</li>
            <li>Claimant connects online</li>
            <li>System pushes application data online</li>
        </ol>
    </td>
  </tr>
</table>