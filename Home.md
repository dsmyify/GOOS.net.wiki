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

## The Auction Protocol
The protocol for messages between a bidder and an auction house is simple.

**Bidders send commands, which can be:**

_Join_: A bidder joins an auction. The sender of the message identifies the bidder, and the id identifies the item.

_Bid_: A bidder sends a bidding price to the auction.

**Auctions send events, which can be:**

_Price_: An auction reports the currently accepted price. This event also includes the minimum increment that the next bid must be raised by, and the name of bidder who bid this price. The auction will send this event to a bidder when it joins and to all bidders whenever a new bid has been accepted.

_Close_: An auction announces that it has closed. The winner of the last price event has won the auction.

**To Do List**

**Single item: join, lose without bidding**
This is our starting case where we put together the core infrastructure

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