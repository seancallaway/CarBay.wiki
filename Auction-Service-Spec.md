# Infrastructure

Golang/Gin API  
PostgreSQL DB  
GORM ORM  
RabbitMQ Service Bus

# API Endpoints

| METHOD | ENDPOINT         | Controller     | PUBLIC? |
|--------|------------------|----------------|---------|
| GET    | api/auctions     | GetAuctions    | Yes     |
| POST   | api/auctions     | CreateAuction  | No      |
| GET    | api/auctions/:id | GetAuctionById | Yes     |
| PUT    | api/auctions/:id | UpdateAuction  | No      |
| DELETE | api/auctions/:id | DeleteAuction  | No      |

# Events

## Emitted

* **AuctionCreated**
  * When the auction is created, in response to CreateAuction
  * Emits JSON of auction
* **AuctionUpdated**
  * When the auction is updated, in response to UpdateAuction
  * Emits JSON of auction
* **AuctionDeleted**
  * When the auction is deleted, in response to DeleteAuction
  * Emits AuctionID

## Consumed

* **Bid.BidPlaced**
  * When a bid has been placed in the Bid Service
* **Bid.BiddingFinished**
  * When an auction has reached the AuctionEnd date.