Welcome to the Auction App wiki!

**An Android application where users can place items for auction or place bids on items.**

### Use cases -
- Auction
- Buying/Selling

### Libraries used - 
- Material Design UI
- Firebase (Auth, Storage, FireStore, Functions, Messaging)
- Navigation
- JetPack
- PrettyTime

### Features -
- Authentication (Login, Register, Reset password).
- Registration includes User's First name, Last name, Email, Password.
- Bottom Navigation Tab to easily navigate to Auctions list, Transaction History, Profile, and Sign out.
- Better UI with Material Design.
- You can place items up for Auction with ease.
- Get bids from other users in real time.
- View your Transaction history with ease.
- You can delete your placed items anytime.
- Money is kept on hold to avoid scams.

### Database design -
#### _Using Firebase_
- 3 Collections - (**Profiles, Auction, History**)

- Profiles contains all of the User information.
> Data fields - firstname (string), lastname (string), email (string), balance (number), hold (number)
- Auction contains all of the Auction item information including the Bids.
> Data fields - name (string), created_at (server timestamp), bids (array), winningBid (string)
- History collection contains all the transaction information between users.
> Data fields - amount (string), created_at (server timestamp), seller (string)

Uses Firebase Cloud Functions for a serverless framework. 
The Firebase callable functions include:

* createUserProfile({balance, fname, lname}) - Creates a user profile
* addMoney({amount}) - Adds money to user's account.
* postNewItem({item_name, start, minFinalBid}) - Posts a new item for auction
* bidOnItem({itemId, bid}) - puts a Bid on an item
* acceptBidOnItem({itemId}) - Accepts the current highest bid for an item
* cancelItem({itemId}) - Removes a bid for an item

