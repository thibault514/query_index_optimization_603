### The Product team wants a new card: “Top songs in your region,” with region and sub-region display names.
### Region is not in the schema yet. Discuss the options

We should NOT add a region code to every play (we should not denormalize). This would reduce application performance: we would have to have an additional WRITE function for every play, a write that does not benefit the application or the customer him/herself during that interaction. Furthermore, it is not a flexible approach.

Rather, the Region is a property of the Account, and should be stored in the accounts table. More specifically:
- Each Account should have a Country: in the Accounts table, we add an attribute or field called Country.
- We also build a hierarchical table: Country > Sub-Region > Region
    - This allows analysts to flexibly redefine the Region/Sub-Region structures.


This does move "the effort" into a join. We acknowledge that summing the count of plays by using a “group by Region” on the plays table is pretty straightforward, and favors that approach. However and as mentionned, the region is a property of the Account and not the Play itself, and it’s bad practice to start to go down this road. (We wouldn’t want to write the account holder’s “free vs. premium” status on every play, so we shouldn’t want to do this with Region either...)

The report would now need to join Plays with Accounts. The join load is reduced by adding an idex, however and more practically speaking, since we are summing over the whole table, an index of Accounts on the Plays table won’t actually be that beneficial. On the other hand, we can speed things up somewhat buy using the INCLUDE feature and grabbing the Country as an attribute to the Account_ID index in the Accounts table.

The report:
- would join the Plays table to the Account Table:
- Sum the number of Plays by Country
- From this “sub-total”, we would join the Countries to their regions and sub-regions, providing the final report
   - Since there are only 200 rows in the Country sub-total table and there is a 1:1 mapping of Countries to Regions and Sub-Regions, this last join/step is not computationally expensive.
     - This can also be written as a two-step CTE.

Summary:
- The choice is more around data modeling than query performance: we don’t want to start stamping Customers attributes on each transaction -- that's just bad practice.
- This approach forces a join to the Accounts table.
- Adding an index of Accounts on Plays is useful in most scenarios. However when summing over the whole table, the index has little practical value.
- Creating an index of Account_IDs that INCLUDE’s the Country in the accounts table is to our advantage and might speed things up.
- By summing the number of Plays by Country, we can they roll that data up by Region and Sub-Region. By creating a mapping table of Country to Region/Sub-Region, management can make changes to the reporting (change the definitions of regions, or even in some cases map the same country to multiple regions…)
