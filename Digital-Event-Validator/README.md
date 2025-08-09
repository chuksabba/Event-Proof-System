# TicketChain: Blockchain Event Ticketing Platform

A decentralized event management and ticketing ecosystem built on blockchain technology using Clarity smart contracts for the Stacks blockchain. This platform enables secure event creation, ticket sales, ownership transfers, secondary marketplace functionality, and real-time event operations with cryptographic authentication.

## Features

### Core Ticketing System
- **Secure Ticket Purchases**: Individual, pair, and bundle ticket purchasing
- **Cryptographic Authentication**: Each ticket includes a unique authentication code
- **Ownership Tracking**: Complete ticket ownership history and validation
- **Multi-tier Pricing**: Flexible pricing structures for different event types

### Event Management
- **Event Creation**: Comprehensive event setup with metadata
- **Venue Management**: Capacity control and attendance tracking  
- **Dynamic Updates**: Real-time event information modifications
- **Status Management**: Active/inactive event states

### Secondary Marketplace
- **Resale Controls**: Organizer-configurable resale permissions
- **Price Limits**: Maximum resale price enforcement
- **Secure Transfers**: Verified ownership transfers
- **Gift Functionality**: Free ticket transfers between users

### Security & Authentication
- **Cryptographic Codes**: SHA-256 based ticket authentication
- **Access Control**: Role-based permissions for organizers
- **Anti-fraud**: Multiple validation layers
- **Attendance Verification**: Check-in system for event day

## Smart Contract Architecture

### Data Structures

#### Event Registry
```clarity
(define-map event-registry
  { event-identifier: uint }
  {
    event-organizer: principal,
    event-title: (string-ascii 100),
    event-description: (string-utf8 500),
    venue-name: (string-ascii 100),
    scheduled-date: uint,
    ticket-price: uint,
    maximum-attendance: uint,
    current-ticket-sales: uint,
    event-status-active: bool,
    resale-permitted: bool,
    maximum-resale-price: uint
  }
)
```

#### Ticket Registry
```clarity
(define-map ticket-registry
  { event-identifier: uint, ticket-identifier: uint }
  {
    ticket-owner: principal,
    resale-price: uint,
    available-for-resale: bool,
    ticket-redeemed: bool,
    attendee-checked-in: bool
  }
)
```

## Getting Started

### Prerequisites

- Stacks blockchain node or testnet access
- Clarity CLI tools
- STX tokens for transaction fees

### Deployment

1. Clone the repository
2. Deploy the smart contract to Stacks blockchain:
```bash
clarinet deploy --network testnet
```

### Basic Usage

#### Creating an Event
```clarity
(contract-call? .ticketchain create-new-event
  "Concert Title"
  u"Amazing live music event"
  "Madison Square Garden"
  u1000000  ;; Future block height
  u50000000 ;; Price in microSTX (0.05 STX)
  u5000     ;; Maximum attendance
  true      ;; Resale permitted
  u75000000 ;; Maximum resale price
)
```

#### Purchasing a Ticket
```clarity
(contract-call? .ticketchain purchase-single-ticket u1)
```

#### Listing Ticket for Resale
```clarity
(contract-call? .ticketchain list-ticket-for-resale
  u1        ;; Event ID
  u1        ;; Ticket ID  
  u60000000 ;; Resale price
)
```

## API Reference

### Public Functions

#### Event Management

**`create-new-event`**
- Creates a new event with specified parameters
- **Parameters**: title, description, venue, date, price, capacity, resale settings
- **Returns**: Event identifier
- **Access**: Any user

**`update-event-details`**
- Updates existing event information
- **Parameters**: event-id, updated details
- **Returns**: Success boolean
- **Access**: Event organizer only

**`deactivate-event`**
- Deactivates an upcoming event
- **Parameters**: event-id
- **Returns**: Success boolean
- **Access**: Event organizer only

#### Ticket Purchasing

**`purchase-single-ticket`**
- Buys one ticket for specified event
- **Parameters**: event-id
- **Returns**: Ticket identifier
- **Access**: Any user with sufficient STX

**`purchase-ticket-pair`**
- Purchases two tickets in one transaction
- **Parameters**: event-id
- **Returns**: List of ticket identifiers
- **Access**: Any user with sufficient STX

**`purchase-ticket-bundle`**
- Purchases five tickets in one transaction
- **Parameters**: event-id
- **Returns**: List of ticket identifiers
- **Access**: Any user with sufficient STX

#### Secondary Market

**`list-ticket-for-resale`**
- Lists owned ticket for resale
- **Parameters**: event-id, ticket-id, price
- **Returns**: Success boolean
- **Access**: Ticket owner only

**`remove-ticket-from-resale`**
- Removes ticket from resale market
- **Parameters**: event-id, ticket-id
- **Returns**: Success boolean
- **Access**: Ticket owner only

**`purchase-resale-ticket`**
- Purchases ticket from secondary market
- **Parameters**: event-id, ticket-id
- **Returns**: Success boolean
- **Access**: Any user with sufficient STX

#### Ticket Management

**`transfer-ticket-ownership`**
- Transfers ticket to another user
- **Parameters**: event-id, ticket-id, recipient
- **Returns**: Success boolean
- **Access**: Ticket owner only

**`validate-and-redeem-ticket`**
- Validates and redeems ticket for entry
- **Parameters**: event-id, ticket-id, auth-code
- **Returns**: Success boolean
- **Access**: Event organizer only

**`check-in-event-attendee`**
- Checks in attendee at event
- **Parameters**: event-id, ticket-id
- **Returns**: Success boolean
- **Access**: Event organizer only

### Read-Only Functions

**`get-complete-event-information`**
- Retrieves all event details
- **Parameters**: event-id
- **Returns**: Event data or error

**`get-complete-ticket-information`**
- Retrieves all ticket details
- **Parameters**: event-id, ticket-id
- **Returns**: Ticket data or error

**`get-user-tickets-for-event`**
- Gets all tickets owned by user for specific event
- **Parameters**: owner-address, event-id
- **Returns**: List of ticket IDs

**`verify-ticket-ownership-and-validity`**
- Verifies ticket ownership and validity
- **Parameters**: event-id, ticket-id, claimed-owner
- **Returns**: Boolean verification result

**`get-remaining-ticket-availability`**
- Gets number of tickets still available
- **Parameters**: event-id
- **Returns**: Available ticket count

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 100 | ERR-ACCESS-DENIED | Insufficient permissions |
| 101 | ERR-EVENT-DOES-NOT-EXIST | Event not found |
| 102 | ERR-TICKET-DOES-NOT-EXIST | Ticket not found |
| 103 | ERR-EVENT-HAS-EXPIRED | Event date has passed |
| 104 | ERR-PAYMENT-INSUFFICIENT | Insufficient funds |
| 105 | ERR-EVENT-SOLD-OUT | No tickets available |
| 106 | ERR-TICKET-ALREADY-REDEEMED | Ticket already used |
| 107 | ERR-EVENT-ALREADY-CREATED | Duplicate event creation |
| 108 | ERR-PRICE-OUT-OF-RANGE | Invalid price value |
| 109 | ERR-INVALID-EVENT-DATE | Invalid event date |
| 110 | ERR-INVALID-TICKET-QUANTITY | Invalid ticket quantity |
| 111 | ERR-TICKET-NOT-FOR-SALE | Ticket not listed for resale |
| 112 | ERR-CANNOT-TRANSFER-TO-SELF | Cannot transfer to same address |
| 113 | ERR-ATTENDEE-ALREADY-CHECKED-IN | Attendee already checked in |
| 114 | ERR-INVALID-PARAMETER | Invalid input parameter |

## Security Features

### Authentication
- SHA-256 cryptographic authentication codes for each ticket
- Principal-based access control
- Multi-layer validation for all operations

### Anti-Fraud Measures
- Ownership verification before transfers
- Redemption status tracking
- Check-in status monitoring
- Price limit enforcement

### Access Control
- Event organizer permissions
- Ticket owner restrictions
- Time-based validations

## Limitations

- Maximum ticket price: 1,000,000,000 microSTX
- Maximum tickets per user: 100
- Maximum event title length: 100 characters
- Maximum event description length: 500 characters
- Maximum venue name length: 100 characters
- Authentication code length: 32 bytes

## Testing

Run the test suite using Clarinet:

```bash
clarinet test
```