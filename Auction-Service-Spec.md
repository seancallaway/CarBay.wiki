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

## Schemas

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://github.com/seancallaway/CarBay/wiki/Auction-Service-Spec/auction.schema.json",
  "title": "Auction",
  "description": "A CarBay auction",
  "type": "object",
  "properties": {
    "id": {
      "description": "A UUID identifying the auction",
      "type": "string"
    },
    "createdAt": {
      "description": "The timestamp of when the auction was created",
      "type": "string"
    },
    "updatedAt": {
      "description": "The timestamp of when the auction was last updated",
      "type": "string"
    },
    "auctionEnd": {
      "description": "The timestamp of when the auction ends",
      "type": "string"
    },
    "seller": {
      "description": "The username of the seller",
      "type": "string"
    },
    "winner": {
      "description": "The username of the winning bidder",
      "type": "string"
    },
    "make": {
      "description": "The make of the car",
      "type": "string"
    },
    "model": {
      "description": "The model of the car",
      "type": "string"
    },
    "year": {
      "description": "The year of the car",
      "type": "integer"
    },
    "color": {
      "description": "The color of the car",
      "type": "string"
    },
    "mileage": {
      "description": "The mileage on the car",
      "type": "integer"
    },
    "imageUrl": {
      "description": "The URL of the image of the car",
      "type": "string"
    },
    "status": {
      "description": "The auction's status",
      "oneOf": [
        {"const": "live", "title": "An active auction accepting bids"},
        {"const": "reserveNotMet", "title": "An ended auction, but the reserve price was not met"},
        {"const": "finished", "title": "A completed auction with a winning bid"}
      ]
    },
    "reservePrice": {
      "description": "The auction's reserve price",
      "type": "integer"
    },
    "soldAmount": {
      "description": "The ending bid price for the auction",
      "type": "integer"
    },
    "currentHighBid": {
      "description": "The current high bid on the auction",
      "type": "integer"
    }
  },
  "required": [
    "id",
    "createdAt",
    "updatedAt",
    "auctionEnd",
    "seller",
    "make",
    "model",
    "year",
    "color",
    "mileage",
    "imageUrl",
    "status",
    "reservePrice"
  ]
}
```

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