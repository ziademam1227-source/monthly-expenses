# Manual acceptance tests

1. Enter income 15000, savings 7000, fixed total 1500, variable total 1000. Expected available budget 8000 and remaining 5500; expense percentage 16.67%; savings percentage 46.67%.
2. Change savings to 8000. Expected budget 7000 and remaining 4500.
3. Initial variable list contains exactly one row; add three more and edit names/amounts.
4. Rename a fixed category and delete a variable row. Totals must update immediately.
5. Create next month. Income, savings, category names carry forward; expense amounts and paid statuses reset. Switch back and confirm previous month unchanged.
6. Mark an expense paid/unpaid; totals must not change.
7. Set expenses above available budget; remaining is negative and warning appears. No values are silently adjusted.
8. Set income to zero; percentages show 0%.
9. Export JSON, import it after making a test change, and verify the imported state.
10. Deploy Apps Script and HTTPS host; verify both Sheet tabs, one summary row per month, and one detail row per expense. Test a failed sync and confirm local values remain.

11. Select a saved month and use Delete month. Confirm the warning, then verify that the month disappears from the selector and its records are removed from the local database. Verify all other months remain unchanged. After synchronization, confirm the deleted month no longer appears in either Google Sheets tab.
12. Select an empty month (if shown) and verify Delete month is disabled.


## Fixed expense paid-to-date checks
- Set a fixed expense planned amount to 2,000 and paid so far to 500: row remaining must show 1,500.
- Change paid so far to 900: row remaining must show 1,100, not 1,500 + 900.
- Dashboard total expenses must increase by 400 when paid so far changes from 500 to 900.
- Remaining-to-spend must decrease by 400 after that same change.
- Set paid so far above planned amount: row remaining should show a negative amount rather than silently capping the payment.
- Add a new month: fixed planned and paid-so-far amounts reset to zero while category names carry forward.
- Verify Google Sheets Expense Details includes planned, paid-so-far, remaining, and amount-spent values for fixed expenses.
- Existing records migrate: previously checked fixed expenses become fully paid; unchecked fixed expenses start with zero paid.
