# Infrastructure

Golang/Gin API  
Mongo DB  
RabbitMQ Service Bus

# API Endpoints

| METHOD | ENDPOINT              | Controller     | PUBLIC? |
|--------|-----------------------|----------------|---------|
| GET    | api/search?searchTerm | Search         | Yes     |

# Schemas

# Events

## Emitted

None

## Consumed

* **Auction.AuctionCreated**
  * When an auction has been created in the Auction service
* **Auction.AuctionUpdated**
  * When an auction has been updated in the Auction service
* **Auction.AuctionDeleted**
  * When an auction has been deleted in the Auction service
* **Auction.AuctionFinished**
  * When an auction has reached its end time.
* **Bid.BidPlaced**
  * When an bid has been placed on an auction in the Bid service.