# Borrowing Server

A decentralized lending and borrowing platform on the Stacks blockchain, enabling secure, transparent, and efficient peer-to-peer financial interactions.

## Overview

Borrowing Server creates a robust decentralized finance (DeFi) ecosystem where:
- Users can lend their crypto assets and earn interest
- Borrowers can access loans with transparent terms
- Smart contracts manage collateralization and risk
- Participants interact without traditional intermediaries

The platform leverages blockchain technology to ensure:
- Transparent loan terms
- Automated collateral management
- Fair interest rate calculation
- Immutable transaction records
- Secure, trustless lending interactions

## Architecture

```mermaid
graph TD
    A[Asset Deposit] --> B[Liquidity Pool]
    B --> C[Loan Request]
    C --> D[Collateral Validation]
    D --> E[Loan Approval]
    E --> F[Interest Accrual]
    
    B --> G[Risk Assessment]
    C --> G
    D --> G
    
    H[User Actions] --> I[Deposit Assets]
    H --> J[Request Loan]
    H --> K[Manage Collateral]
```

### Core Components
- Liquidity Pool Management
- Loan Request Processing
- Collateral Tracking
- Interest Rate Calculation
- Risk Assessment
- User Asset Management

## Contract Documentation

### lending-pool.clar

The main contract managing the complete lifecycle of decentralized lending and borrowing.

#### Key Features:
- Asset deposit and withdrawal
- Loan request and approval
- Collateral management
- Interest rate computation
- Risk mitigation
- Liquidation mechanisms

#### Access Control
- Lenders: Can deposit assets and earn interest
- Borrowers: Can request loans and manage collateral
- Platform: Manages risk and ensures protocol stability

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Stacks wallet for interactions

### Basic Usage

1. Create a Challenge:
```clarity
(contract-call? .brightwave create-challenge 
    "Summer Short Stories" 
    "Write a summer-themed short story" 
    "fiction" 
    u43200 
    u43200 
    u100000 
    u1000000)
```

2. Submit Work:
```clarity
(contract-call? .brightwave submit-work 
    u1 
    "My Summer Tale" 
    0x...)
```

3. Vote for a Submission:
```clarity
(contract-call? .brightwave vote-for-submission u1)
```

## Function Reference

### Public Functions

#### Challenge Management
```clarity
(create-challenge (title (string-ascii 100)) (description (string-utf8 500)) (genre (string-ascii 50)) (duration uint) (voting-duration uint) (submission-fee uint) (stake uint))
(finalize-challenge (challenge-id uint))
```

#### Submission Operations
```clarity
(submit-work (challenge-id uint) (title (string-ascii 100)) (content-hash (buff 32)))
(vote-for-submission (submission-id uint))
(tip-submission (submission-id uint) (amount uint))
```

#### Reward Claims
```clarity
(claim-rewards (submission-id uint))
(claim-creator-rewards (challenge-id uint))
```

#### Social Features
```clarity
(follow-writer (writer principal))
(unfollow-writer (writer principal))
```

## Development

### Testing
1. Clone the repository
2. Install dependencies: `clarinet install`
3. Run tests: `clarinet test`

### Local Development
1. Start Clarinet console: `clarinet console`
2. Deploy contract: `(contract-call? .brightwave ...)` 

## Security Considerations

### Limitations
- Maximum 100 submissions per challenge
- Maximum 100 votes per user per challenge
- Challenge duration limits: 12 hours minimum, 6 months maximum

### Best Practices
- Always verify challenge status before interactions
- Check reward eligibility before claiming
- Avoid self-voting
- Verify transaction success
- Consider gas costs for operations

### Platform Fees
- Challenge creation: 1 STX
- Default submission fee: 0.1 STX
- Platform fee: 5% of rewards
- Reward distribution:
  - First place: 50%
  - Second place: 30%
  - Third place: 15%
  - Challenge creator: 5%