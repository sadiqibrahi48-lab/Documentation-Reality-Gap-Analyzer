# Documentation Reality Gap Analyzer

A Clarity smart contract system that analyzes and tracks the gap between documentation promises and actual code functionality.

## Overview

The Documentation Reality Gap Analyzer provides tools to measure and track common software engineering phenomena:

1. **TODO Comment Archaeological Layer Dating** - Tracks and dates TODO comments to measure how long "temporary" code remains in production
2. **Example Code Bit Rot Coefficient** - Measures the health and accuracy of code examples in documentation

This system helps development teams maintain documentation quality and understand technical debt accumulation over time.

## Smart Contracts

### 1. todo-comment-archaeological-layer-dating.clar

This contract implements a system for tracking and dating TODO comments in codebases. It allows developers to:

- Register TODO comments with timestamps and metadata
- Track when TODOs are resolved or become permanent fixtures
- Calculate the age of TODO comments
- Categorize TODOs by severity and age
- Generate statistics on technical debt accumulation

**Key Features:**
- Immutable timestamp recording
- Age calculation in days
- Status tracking (active, resolved, archived)
- Priority levels (low, medium, high, critical)
- Historical tracking of TODO lifecycle

### 2. example-code-bit-rot-coefficient.clar

This contract measures the decay of code examples in documentation by tracking:

- Example code snippets and their test results
- Success/failure rates over time
- Deprecation warnings and breaking changes
- Version compatibility issues
- Freshness scores for documentation

**Key Features:**
- Example validation tracking
- Bit rot percentage calculation
- Time-series data for code example health
- Version tracking for API changes
- Automated scoring system

## Use Cases

### For Development Teams
- Track technical debt through TODO comment aging
- Measure documentation quality objectively
- Identify outdated examples before users encounter them
- Prioritize documentation updates based on usage and decay

### For Open Source Maintainers
- Demonstrate documentation health to contributors
- Identify high-priority documentation issues
- Track improvement over time
- Build trust through transparent quality metrics

### For Developer Relations
- Ensure getting-started guides remain functional
- Monitor example code health across documentation
- Proactively update deprecated examples
- Improve developer onboarding experience

## Technical Details

### Built With
- **Clarity**: Smart contract language for Stacks blockchain
- **Clarinet**: Development environment and testing framework

### Data Storage
All data is stored on-chain using Clarity data structures:
- Maps for efficient lookup
- Lists for historical tracking
- Tuples for complex data structures

### Security Considerations
- Read-only functions for data queries
- Access control for write operations
- Input validation for all user-submitted data
- Immutable historical records

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Basic understanding of Clarity smart contracts
- Stacks wallet for deployment

### Installation

```bash
# Clone the repository
git clone https://github.com/sadiqibrahi48-lab/Documentation-Reality-Gap-Analyzer.git

# Navigate to project directory
cd Documentation-Reality-Gap-Analyzer

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Development

```bash
# Open Clarinet console for interactive testing
clarinet console

# Deploy to testnet
clarinet deploy --testnet
```

## Contract Architecture

### TODO Comment Archaeological Layer Dating

**Data Structures:**
- `todos`: Map storing TODO metadata
- `todo-stats`: Aggregate statistics
- `resolution-history`: Timeline of resolved TODOs

**Public Functions:**
- `register-todo`: Add new TODO to tracking
- `resolve-todo`: Mark TODO as resolved
- `archive-todo`: Move old TODO to archive
- `update-priority`: Change TODO priority level

**Read-Only Functions:**
- `get-todo-age`: Calculate days since TODO creation
- `get-active-todos`: List all unresolved TODOs
- `get-statistics`: Aggregate metrics
- `get-todo-by-id`: Retrieve specific TODO details

### Example Code Bit Rot Coefficient

**Data Structures:**
- `examples`: Map of code examples
- `test-results`: Historical test outcomes
- `version-compatibility`: API version tracking

**Public Functions:**
- `register-example`: Add code example to tracking
- `record-test-result`: Log test success/failure
- `update-compatibility`: Track version changes
- `mark-deprecated`: Flag outdated examples

**Read-Only Functions:**
- `calculate-bit-rot`: Compute decay percentage
- `get-freshness-score`: Calculate example health
- `get-failure-rate`: Success/failure statistics
- `get-example-history`: Retrieve test timeline

## Metrics and Scoring

### TODO Age Categories
- Fresh (0-30 days): New technical debt
- Maturing (31-90 days): Needs attention
- Aged (91-365 days): Significant technical debt
- Ancient (365+ days): Critical infrastructure

### Bit Rot Coefficient
- 0-20%: Excellent (most examples work)
- 21-40%: Good (minor issues)
- 41-60%: Fair (needs updates)
- 61-80%: Poor (major problems)
- 81-100%: Critical (documentation unusable)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Inspired by real-world documentation maintenance challenges
- Built on Stacks blockchain for transparency and immutability
- Designed to promote better documentation practices

## Support

For questions, issues, or feature requests, please open an issue on GitHub.

---

**Note**: This is a proof-of-concept system demonstrating how blockchain technology can be applied to software engineering quality metrics. The contracts are designed for educational purposes and demonstration of Clarity smart contract capabilities.
