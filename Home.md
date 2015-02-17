Welcome to the microsociety wiki!

I like what's developing here!
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

I'm forwarding this as pseudo code to you as the basis for a transaction test for a valid debit card transaction. 

The following test was under development inside of google spreadsheets(old version)to check whether or not a debit card transaction occurred within a permissible time window. Valid transactions need to occur between 2:45 and 3:40 on Tuesday-Thursday, Oz Days.  This did not test for date, only time.
Using the transaction timestamp(D5), this extracted the hour and minute numerical value , added them together, and tested whether they occurred between 885 ($b$3)and 935 ($b$4), that correspond to 2:45 and 3:35 on any given day and inserted an appropriate flag( a color coded cell with a message)

=iferror(if((hour(D5)*60+minute(D5)>=$B$3)*(hour(D5)*60+minute(D5)<=B$4),$C$4,$C$3),"")

>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>

The kids enjoyed watching me use this on Friday. We plan to have the disney business look at this this week (especially with all the disney characters in it.)

They also noticed a couple things":  It lOOKS LIKE Mollie got carried away and over drew her card.. It went from debit to credit card with a negative balance, without stopping the transaction which the kids that might be a good idea. Once  the database is fully set up, I told them it shouldn't be too difficult to drop an appropriate test into the "shopping cart"ahead of the 
"submit" or "transaction was successful" call or action.

1/21/15
Another idea came up that shouldn't be too hard to add.  When the yes(true() value is received that says , go ahead with the transaction on this card, there's enough emeralds on this card for this transaction,  can we link a "ka-ching" sound file to play.  Or when false is rendered, a warning buzz of some kind?  
Optional, but it might make a nice audio reinforcement for the cashier and customer alike..

2/17:  I'm thinking for every transaction, the cashier's name( not number) should be linked.  If there are issues, etc, we'll immediately know who to check with.





