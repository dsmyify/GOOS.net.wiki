Growing Object-Orientated Software Guided By Tests 

# Auction Sniper
An application that watches online auctions and automatically bids slightly higher whenever the price changes, until it reaches a stop-price or the auction closes.

* Item: is something that can be identified and bought.
* Bidder: is a person or organization that is interested in buying an item.
* Bid: is a statement that a bidder will pay a given price for an item.
* Current price: is the current highest bid for the item.
* Stop price: is the most a bidder is prepared to pay for an item.
* Auction: is a process for managing bids for an item.
* Auction house: is an institution that hosts auctions.





**Single item: join, lose without bidding**
This is our starting case where we put together the core infrastructure; it is the subject of Chapter 10.

**Single item: join, bid, and lose**
Add bidding to the basic connectivity.

**Single item: join, bid, and win**
Distinguish who sent the winning bid.

**Show price details**
Start to fill out the user interface.

**Multiple items**
Support bidding for multiple items in the same application.

**Add items through the user interface**
Implement input via the user interface.

**Stop bidding at the stop price**
More intelligence in the Sniper algorithm