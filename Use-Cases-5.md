# Expense Items / Listing - Use Cases
* [UC 05.01.01][05.01.01]

[05.01.01]: #05.01.01
<hr>

<!-- Use Case 05.01.01 -->
<a name="05.01.01"></a> 
### UC 05.01.01 Test Cases:

	public void testExpenseDisplayed() {
		Date date = new Date(123);
		String cat = "Category1";
		String des = "Description";
		double spent = 45.23;
		String cur = "CAD";
		boolean complete = false;
		boolean reciept = false;
	
		ViewExpenseListActivity activity = startWithExpense(date, cat, des, spent
																cur, complete, reciept);
		View allViews = activity.getWindow().getDecorView();
		TextView categoryView = (TextView) activity.findViewById(R.id.categoryText);
		TextView descripView = (TextView) activity.findViewById(R.id.descriptionText);
		TextView dateView = (TextView) activity.findViewById(R.id.expenseDateText);
		TextView spentView = (TextView) activity.findViewById(R.id.amountSpentText);
		TextView currencyView = (TextView) activity.findViewById(R.id.currencyText);
		TextView completeView = (TextView) activity.findViewById(R.id.completeText);
		TextView recieptView = (TextView) activity.findViewById(R.id.recieptText);
		
		ViewAsserts.assertOnScreen(allViews, (View) categoryView);
		ViewAsserts.assertOnScreen(allViews, (View) descripView);
		ViewAsserts.assertOnScreen(allViews, (View) dateView);
		ViewAsserts.assertOnScreen(allViews, (View) spentView);
		ViewAsserts.assertOnScreen(allViews, (View) currencyView);
		ViewAsserts.assertOnScreen(allViews, (View) completeView);
		ViewAsserts.assertOnScreen(allViews, (View) recieptView);
	}

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th align="Left" class="tg-031e">Name:</th>
    <td class="tg-031e">UC 05.01.01 - ExpenseDisplayed</th>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Participating Actors:</td>
    <td class="tg-031e">Claimant</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Goal:</td>
    <td class="tg-031e">View expense items for a claim in order of entry showing the date of the expense, the category, textual description, amount spent, currency, incompleteness indicator, and if there is a photographic receipt.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Trigger:</td>
    <td class="tg-031e">Claimant selects a claim from the claims list</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Precondition:</td>
    <td class="tg-031e">Claimant knows which claim's expense items they wish to view.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Postcondition:</td>
    <td class="tg-031e">An expense item for the specified claim with all the previously mentioned fields are displayed on the screen.</td>
  </tr>
  <tr>
    <th align="Left" class="tg-031e">Flow:</td>
    <td class="tg-031e">
        <ol>
            <li>System shows a list of claims</li>
            <li>Claimant selects a claim</li>
            <li>System shows information about that claim</li>
            <li>Claimant swipes left</li>
            <li>System displays expense items with specified fields in the order added</li>
        </ol>
    </td>
  </tr>
</table>