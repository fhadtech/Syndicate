# Underground Network Syndicate - Decentralized Shadow Asset Succession Protocol

A sophisticated smart contract system for managing succession protocols and resource allocation in underground network operations on the Stacks blockchain.

## Overview

This smart contract implements a decentralized system for managing underground network cells, conspirator recruitment, and succession protocols. It provides a secure framework for resource allocation, contraband tracking, and operational management within a syndicate structure.

## Features

- **Cell Management**: Establish and manage underground cells with designated lieutenants
- **Conspirator Recruitment**: Add conspirators with specific contraband allocations and operation logs
- **Succession Protocol**: Automated succession when kingpins become inactive
- **Hideout Reporting**: Track operational cycles and activity timestamps
- **Input Validation**: Comprehensive validation for all operations and data
- **Access Control**: Role-based permissions for different network participants

## Contract Structure

### Core Entities

- **Kingpin**: Cell leader who establishes and manages the cell
- **Lieutenant**: Designated successor with execution privileges
- **Conspirator**: Network member with allocated contraband shares
- **Shadow Boss**: Contract administrator (deployer)

### Data Storage

The contract uses three main data maps:

1. **underground-cells**: Stores cell information and status
2. **underground-conspirators**: Manages conspirator details and allocations
3. **underground-kingpin-records**: Tracks operational cycles and activity

## Functions

### Public Functions

#### `establish-cell(lieutenant: principal)`
Creates a new underground cell with the specified lieutenant.

**Parameters:**
- `lieutenant`: Principal address of the designated lieutenant

**Requirements:**
- Lieutenant cannot be the same as the kingpin
- Kingpin cannot have an existing active cell

**Returns:** `(ok true)` on success

#### `recruit-conspirator(conspirator: principal, smuggling: uint, contraband: string-ascii, log: optional string-utf8)`
Adds a new conspirator to the cell with specified contraband allocation.

**Parameters:**
- `conspirator`: Principal address of the new conspirator
- `smuggling`: Contraband share allocation (1-100)
- `contraband`: Type of contraband (must be valid type)
- `log`: Optional operation log entry (max 256 characters)

**Requirements:**
- Conspirator cannot be the kingpin
- Cell protocol must not be executed
- Valid smuggling ratio and contraband type
- Total cell smuggling cannot exceed 100%

**Returns:** `(ok true)` on success

#### `submit-hideout-report(optional-cycle: optional uint)`
Submits a hideout report with operation cycle information.

**Parameters:**
- `optional-cycle`: Optional operation cycle duration in seconds (30-365 days)

**Requirements:**
- Operation cycle must be within valid range
- If no cycle provided, uses minimum duration

**Returns:** `(ok true)` on success

#### `execute-succession-protocol(cell-kingpin: principal)`
Executes succession protocol for an inactive kingpin's cell.

**Parameters:**
- `cell-kingpin`: Principal address of the inactive kingpin

**Requirements:**
- Caller must be the designated lieutenant
- Cell must be active and not previously executed
- Sufficient time must have passed since last hideout report
- Cell must have allocated smuggling operations

**Returns:** `(ok true)` on success

#### `disband-cell()`
Disbands the caller's cell from the network.

**Requirements:**
- Cell protocol must not be executed
- Caller must be the kingpin

**Returns:** `(ok true)` on success

#### `update-lieutenant(new-lieutenant: principal)`
Updates the lieutenant for the caller's cell.

**Parameters:**
- `new-lieutenant`: Principal address of the new lieutenant

**Requirements:**
- New lieutenant cannot be the kingpin
- Cell protocol must not be executed

**Returns:** `(ok true)` on success

### Read-Only Functions

#### `get-cell(kingpin: principal)`
Retrieves cell information for the specified kingpin.

#### `get-conspirator(cell-kingpin: principal, conspirator: principal)`
Gets conspirator details for a specific cell.

#### `is-cell-active(kingpin: principal)`
Checks if a cell is currently active.

#### `get-kingpin-records(kingpin: principal)`
Retrieves operational records for a kingpin.

#### `get-valid-contraband-types()`
Returns list of valid contraband types.

## Constants and Validation

### Contraband Types
- `ENCRYPTED-DRIVES`
- `STEALTH-EQUIPMENT`
- `BLACK-MARKET-GOODS`
- `SHADOW-TECH`
- `TUNNEL-SUPPLIES`
- `UNDERGROUND-MAPS`

### Operational Limits
- **Smuggling Ratio**: 1-100%
- **Operation Duration**: 30-365 days (in seconds)
- **Maximum Operation Log**: 256 UTF-8 characters
