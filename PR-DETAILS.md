## Overview

This PR introduces a complete smart contract system for analyzing and tracking documentation quality gaps. The system consists of two complementary contracts that measure different aspects of technical debt and documentation decay.

## Contracts Implemented

### 1. todo-comment-archaeological-layer-dating.clar (333 lines)

A comprehensive system for tracking TODO comments as they age from temporary fixes into permanent infrastructure.

**Key Features:**
- TODO registration with metadata (file path, line number, priority, tags)
- Lifecycle tracking (active, resolved, archived)
- Age calculation and categorization (fresh, maturing, aged, ancient)
- Priority management (low, medium, high, critical)
- User-specific TODO listings
- Resolution rate analytics
- Historical status change tracking

**Public Functions:**
- `register-todo` - Create new TODO with full metadata
- `resolve-todo` - Mark TODO as completed
- `archive-todo` - Archive old or irrelevant TODOs
- `update-priority` - Change TODO priority level
- `reactivate-todo` - Bring archived TODOs back to active

**Read-Only Functions:**
- `get-todo` - Retrieve TODO details
- `get-todo-age` - Calculate age in blocks
- `get-todo-age-category` - Get age category label
- `get-user-todos` - List all TODOs for a user
- `get-statistics` - Aggregate metrics across all TODOs
- `get-status-history` - View complete lifecycle history
- `calculate-resolution-rate` - Compute percentage of resolved TODOs
- `is-ancient-todo` - Check if TODO is over 365 blocks old

### 2. example-code-bit-rot-coefficient.clar (446 lines)

Measures documentation health by tracking code examples and their test results over time.

**Key Features:**
- Example code registration with full metadata
- Test result tracking (success, failure, deprecation warnings)
- Version compatibility matrix
- Bit rot coefficient calculation
- Time-based decay factors
- Freshness scoring system
- Deprecation warning management

**Public Functions:**
- `register-example` - Add code example to tracking system
- `record-test-result` - Log test execution results
- `update-compatibility` - Track version compatibility
- `mark-deprecated` - Flag deprecated examples
- `update-example-status` - Change example status
- `update-example-code` - Update example with new code

**Read-Only Functions:**
- `get-example` - Retrieve example details
- `get-test-results` - View test history
- `get-version-compatibility` - Check version support
- `get-deprecation-records` - View deprecation history
- `calculate-bit-rot` - Compute decay percentage
- `get-freshness-score` - Calculate health score with level
- `get-failure-rate` - Test failure percentage
- `get-success-rate` - Test success percentage
- `get-global-statistics` - System-wide metrics
- `is-example-healthy` - Boolean health check
- `get-example-age` - Time since creation
- `get-time-since-last-test` - Time since last validation

## Technical Details

### Data Structures

Both contracts use efficient Clarity data structures:
- Maps for O(1) lookup performance
- Lists for historical tracking (bounded for gas efficiency)
- Tuples for complex nested data
- Optional types for nullable fields

### Security Features

- Principal-based access control
- Creator-only modifications
- Input validation on all public functions
- Immutable historical records
- Error handling with descriptive codes

### Bit Rot Calculation Algorithm

The bit rot coefficient combines multiple factors:
1. **Failure Rate**: Percentage of failed tests
2. **Warning Rate**: Half-weight of deprecation warnings
3. **Time Decay**: Additional penalty based on test staleness
   - 0-90 blocks: No penalty
   - 91-180 blocks: +20%
   - 181-365 blocks: +30%
   - 365+ blocks: +50%

### Metrics & Thresholds

**TODO Age Categories:**
- Fresh: 0-30 blocks
- Maturing: 31-90 blocks
- Aged: 91-365 blocks
- Ancient: 365+ blocks

**Bit Rot Levels:**
- Excellent: 0-20%
- Good: 21-40%
- Fair: 41-60%
- Poor: 61-80%
- Critical: 81-100%

## Use Cases

### For Development Teams
- Quantify technical debt through TODO aging
- Track documentation quality objectively
- Identify documentation issues before users encounter them
- Prioritize maintenance work with data-driven insights

### For Open Source Projects
- Demonstrate documentation health to contributors
- Build trust through transparency
- Track improvement metrics over time
- Identify high-impact areas for contribution

### For Developer Relations
- Ensure getting-started guides remain functional
- Monitor example code health proactively
- Improve onboarding experience
- Reduce support burden from broken examples

## Testing

Both contracts have been validated with `clarinet check`:
```
✔ 2 contracts checked
```

All syntax is valid and contracts compile successfully.

## Code Quality

- **Total Lines**: 779 lines of Clarity code
- **Functions**: 44 total (24 public, 20 read-only)
- **Error Handling**: Comprehensive with descriptive error codes
- **Documentation**: Inline comments explaining complex logic
- **Naming**: Clear, descriptive function and variable names

## Gas Efficiency Considerations

- Bounded list sizes prevent unbounded growth
- Map-based lookups for O(1) performance
- Private helper functions for code reuse
- Minimal on-chain storage through efficient data structures

## Future Enhancements

Possible extensions (not in this PR):
- Batch operations for multiple TODOs/examples
- Event emission for external indexing
- Integration with external oracles for real-time testing
- DAO governance for threshold adjustments
- NFT badges for documentation quality milestones

## Breaking Changes

None - this is the initial implementation.

## Migration Guide

No migration needed - new deployment.

## Related Issues

Addresses the need for transparent, immutable tracking of documentation quality metrics on-chain.

---

**Verification Steps:**
1. Clone repository
2. Run `clarinet check` - confirms both contracts compile
3. Review contract code for security and logic
4. Test functions via `clarinet console` if desired

**Contract Sizes:**
- todo-comment-archaeological-layer-dating.clar: 333 lines
- example-code-bit-rot-coefficient.clar: 446 lines
