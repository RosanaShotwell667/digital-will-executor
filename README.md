# Digital Will Executor

An automated digital asset inheritance system built on the Stacks blockchain using Clarity smart contracts. This platform enables secure, time-locked transfers of digital assets to designated beneficiaries with built-in liveness monitoring.

## Overview

The Digital Will Executor provides a trustless, blockchain-based solution for managing digital asset inheritance. Smart contracts automate the entire process, from storing beneficiary information to executing transfers when predetermined conditions are met, eliminating the need for traditional legal intermediaries.

## Key Features

- **Secure Beneficiary Management**: Store beneficiary information with cryptographic security
- **Liveness Monitoring**: Automated tracking of account activity to determine transfer conditions
- **Time-Locked Transfers**: Configurable inactivity periods before asset transfers execute
- **Automated Execution**: Smart contracts handle all transfers without manual intervention
- **Multiple Beneficiaries**: Support for distributing assets among multiple recipients
- **Revocable Wills**: Account owners can update or cancel their wills at any time while active
- **Privacy Preserved**: Beneficiary information encrypted and stored securely on-chain

## Smart Contracts

### inheritance-vault

The core contract managing the entire digital will system. It stores beneficiary information, monitors account liveness, and executes asset transfers upon meeting specified conditions.

**Main Functions:**
- Create and configure digital wills with beneficiary details
- Monitor account activity and track last interaction timestamps
- Define inactivity thresholds for automatic execution
- Execute transfers to beneficiaries when conditions are met
- Update beneficiary information and distribution percentages
- Cancel or revoke wills before execution
- Verify liveness through periodic check-ins

## How It Works

1. **Will Creation**: Account owners create a digital will specifying beneficiaries and distribution rules
2. **Liveness Tracking**: The contract monitors account activity and records last active timestamps
3. **Inactivity Period**: A configurable time period defines when a will should execute
4. **Condition Check**: After the inactivity period passes, the contract verifies execution conditions
5. **Asset Transfer**: Upon verification, assets are automatically distributed to beneficiaries according to specified percentages
6. **Liveness Reset**: Any account activity resets the inactivity timer

## Use Cases

- **Digital asset inheritance**: Cryptocurrency, NFTs, and digital collectibles
- **Business continuity**: Transfer of business-critical digital assets
- **Family security**: Ensuring loved ones receive access to digital wealth
- **Estate planning**: Modern approach to digital asset distribution
- **Emergency access**: Automated backup access for critical accounts
- **Succession planning**: Organizational asset transfer protocols

## Technology Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Token Standard**: STX (Stacks native token)

## Security Features

- Immutable will parameters once inactivity period begins
- Owner-only administrative controls
- Time-locked execution prevents premature transfers
- Cryptographic verification of beneficiaries
- Transparent on-chain audit trail
- Protection against unauthorized modifications

## Liveness Verification

The system uses multiple methods to verify account liveness:
- Transaction activity
- Explicit check-in functions
- Contract interactions
- Configurable grace periods

## Getting Started

### Prerequisites

- Clarinet installed
- Stacks wallet
- Understanding of blockchain and inheritance planning

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd digital-will-executor

# Run contract checks
clarinet check

# Run tests
clarinet test
```

## Configuration

Users can configure:
- Inactivity threshold (minimum time before execution)
- Beneficiary addresses and distribution percentages
- Grace periods for execution
- Check-in frequency requirements

## Development

The project follows standard Clarinet project structure:

```
digital-will-executor/
├── contracts/          # Clarity smart contracts
├── tests/             # Contract tests
├── settings/          # Network configurations
└── Clarinet.toml      # Project configuration
```

## Important Considerations

- **Test Thoroughly**: Always test will configurations in testnet environments
- **Backup Access**: Maintain traditional backup access methods
- **Regular Check-ins**: Perform periodic liveness checks to prevent accidental execution
- **Legal Compliance**: Consult legal professionals for jurisdiction-specific requirements
- **Beneficiary Communication**: Ensure beneficiaries understand how to claim assets

## Contributing

Contributions are welcome! Please ensure all contracts pass `clarinet check` before submitting pull requests.

## License

MIT License

## Support

For issues, questions, or contributions, please open an issue on GitHub.

## Disclaimer

This smart contract system is provided as-is for educational and experimental purposes. Users should consult with legal and financial professionals before using it for actual estate planning.
