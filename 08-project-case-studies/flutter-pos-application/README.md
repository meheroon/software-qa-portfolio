# Flutter POS Application QA Case Study

## Overview

This case study demonstrates QA testing of a Flutter-based point-of-sale
application used for restaurant order management.

## Testing Scope

Testing included:

- Table orders
- Billing workflow
- Offline operation
- Internet reconnection
- Order synchronization
- Table status
- Payment state
- Application logs
- Data consistency

## Testing Approach

The application was tested under both connected and disconnected network
conditions.

Orders were created while offline and application behaviour was monitored
after network connectivity was restored.

## Key Risk Areas

- Local and remote data synchronization
- Incorrect order state
- Stale UI state
- Duplicate synchronization
- Delayed synchronization
- Table state inconsistency

## Investigation Techniques

- Functional testing
- Offline testing
- Reconnection testing
- Regression testing
- Application log analysis
- UI state comparison
- Data consistency validation

## Example Finding

A completed local order could display an unexpected state after synchronization.

This required validation across:

1. Initial local state
2. Connectivity transition
3. Synchronization process
4. Final UI state
5. Application logs

## QA Value

This testing demonstrated that synchronization defects may not be visible
during normal online testing and require deliberate offline-to-online
transition testing.