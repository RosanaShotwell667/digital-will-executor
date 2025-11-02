## Overview

This pull request introduces a comprehensive digital will and inheritance management system built on the Stacks blockchain. The platform automates digital asset inheritance with time-locked transfers, liveness monitoring, and secure beneficiary management.

## What's New

### Inheritance Vault Contract (`inheritance-vault.clar`)

A sophisticated smart contract (325 lines) that manages the entire digital will lifecycle:

**Core Features:**
- **Will Creation**: Users can create digital wills with multiple beneficiaries and custom inactivity periods (minimum 30 days)
- **Liveness Monitoring**: Automatic tracking of account activity to determine when transfers should execute
- **Time-Locked Execution**: Configurable inactivity thresholds prevent premature asset transfers
- **Beneficiary Management**: Support for up to 10 beneficiaries with percentage-based distribution
- **Asset Deposits**: Owners can deposit STX tokens into their will vaults
- **Check-In System**: Manual liveness verification resets inactivity timers
- **Will Revocation**: Owners can cancel wills and withdraw deposited assets at any time
- **Flexible Updates**: Modify inactivity periods while will is active

**Data Structures:**
- Will records tracking owner, activity, balance, and execution status
- Beneficiary mappings with percentage allocations and claim status
- Owner-to-will relationships for easy lookup
- Comprehensive activity timestamps

**Security Features:**
- Owner-only administrative controls
- Validation of beneficiary percentages (must total 100%)
- Minimum inactivity period enforcement (4,320 blocks ≈ 30 days)
- Prevention of duplicate will creation per owner
- Claim tracking to prevent double-distributions
- Time-based access controls

## Technical Implementation

### Read-Only Functions
- `get-will`: Retrieve complete will details
- `get-beneficiary`: Check beneficiary allocation and claim status
- `get-owner-will`: Find will ID for a given owner
- `is-will-ready-to-execute`: Verify if inactivity period has passed
- `get-will-status`: Comprehensive status including blocks since last activity
- `get-beneficiary-allocation`: Calculate exact inheritance amount for beneficiary
- `can-check-in`: Validate check-in eligibility

### Public Functions
- `create-will`: Initialize new digital will with beneficiary list
- `deposit-to-will`: Add STX tokens to will vault (resets activity timer)
- `check-in`: Manual liveness check to reset inactivity period
- `execute-will`: Claim inheritance for specific beneficiary (after inactivity period)
- `revoke-will`: Cancel will and withdraw all deposited assets
- `update-inactivity-period`: Modify inactivity threshold

### Private Helper Functions
- `sum-percentages`: Validate total beneficiary percentages equal 100%
- `add-beneficiary-to-will`: Register beneficiaries during will creation
- `validate-percentages`: Ensure proper distribution setup
- `calculate-total-percentage`: Sum beneficiary allocations

## Use Cases

This system enables various inheritance and succession scenarios:
- Cryptocurrency estate planning
- Emergency access protocols for digital assets
- Business continuity and succession planning
- Family wealth transfer automation
- NFT and digital collectible inheritance
- Organizational asset management

## Liveness Monitoring

The contract tracks account liveness through:
- Automatic timestamp updates on deposits
- Explicit check-in function calls
- Block height comparison for inactivity calculation
- Configurable grace periods (minimum 30 days)

## Distribution Logic

- Beneficiaries receive proportional shares based on their percentage allocation
- Individual beneficiaries can claim independently after the inactivity period
- Each beneficiary can only claim once
- Partial distributions are supported (beneficiaries claim separately)

## Testing

The contract passes all Clarinet syntax checks with only standard input validation warnings (expected for public-facing functions).

## Configuration

Updated `Clarinet.toml` to include the inheritance-vault contract with appropriate settings for all network environments (development, testnet, mainnet).

## Safety Considerations

- **Minimum 30-day inactivity period** prevents accidental executions
- **Owner controls** allow will cancellation and asset withdrawal at any time while active
- **Check-in system** provides simple method to prevent unwanted execution
- **No automatic full execution** - beneficiaries must claim individually
- **Transparent on-chain tracking** of all will states and transactions
