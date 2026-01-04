# Legacy Student Account Management System - Documentation

## Overview
This is a legacy COBOL-based Account Management System designed to handle student financial account operations. The system manages account balances and provides functionality for viewing balances, crediting, and debiting student accounts.

---

## COBOL Program Architecture

### 1. **main.cob** - MainProgram
**Purpose**: Main entry point for the Student Account Management System

**Key Functions**:
- Displays an interactive menu-driven interface with four options
- Coordinates user input and routes requests to the Operations program
- Manages the application loop until user chooses to exit

**Menu Options**:
1. View Balance (TOTAL) - Displays current student account balance
2. Credit Account (CREDIT) - Adds funds to student account
3. Debit Account (DEBIT) - Removes funds from student account
4. Exit - Terminates the program

**Flow**:
```
Display Menu → Accept User Choice → Route to Operations → Repeat Until Exit
```

---

### 2. **operations.cob** - Operations
**Purpose**: Handles all account transactions and balance operations

**Key Functions**:
- **TOTAL**: Retrieves and displays the current account balance
  - Calls DataProgram with 'READ' operation
  - Displays current balance to user

- **CREDIT**: Adds specified amount to student account
  - Prompts user for credit amount
  - Reads current balance from DataProgram
  - Adds amount to balance
  - Writes new balance back to DataProgram
  - Displays confirmation with new balance

- **DEBIT**: Removes specified amount from student account
  - Prompts user for debit amount
  - Reads current balance from DataProgram
  - **Validates** that sufficient funds exist before processing
  - Subtracts amount from balance (if funds available)
  - Writes new balance back to DataProgram
  - Displays confirmation or error message

**Business Rules**:
- **Insufficient Funds Protection**: Debit operations are rejected if the account balance is less than the requested debit amount
- **Balance Persistence**: All balance changes are immediately persisted to the DataProgram storage
- **User Feedback**: All operations provide clear messages about transaction status

---

### 3. **data.cob** - DataProgram
**Purpose**: Manages persistent storage of student account balance data

**Key Functions**:
- **READ Operation**: Retrieves the current account balance
  - Accepts PASSED-OPERATION = 'READ'
  - Returns current STORAGE-BALANCE value

- **WRITE Operation**: Stores the updated account balance
  - Accepts PASSED-OPERATION = 'WRITE'
  - Updates STORAGE-BALANCE with new value

**Storage**:
- **STORAGE-BALANCE**: Initial value of 1000.00 (currency format: 9(6)V99)
  - Represents total funds available in the student account
  - Persists across transaction calls within the program execution

**Data Format**:
- Balance is stored as PIC 9(6)V99 (allows values up to 9,999,999.99)

---

## Business Rules & Student Account Guidelines

1. **Minimum Balance**: While not enforced by code, the system allows balance to potentially reach zero
2. **Overdraft Prevention**: The system explicitly prevents negative balances through the insufficient funds check in DEBIT operation
3. **Transaction Tracking**: All debit and credit operations include user feedback with resulting balance
4. **Data Isolation**: Each program execution session maintains its own balance (initial value 1000.00)
5. **Operation Validation**: Only valid operations (READ, WRITE, TOTAL, CREDIT, DEBIT) are processed

---

## Data Flow Diagram

```
MainProgram (User Interface)
    ↓
    ├→ Operations (TOTAL) ──→ DataProgram (READ) → Returns Balance
    │
    ├→ Operations (CREDIT) ──→ DataProgram (READ) → Modify → DataProgram (WRITE)
    │
    └→ Operations (DEBIT) ──→ DataProgram (READ) → Validate → Modify → DataProgram (WRITE)
```

---

## Technical Specifications

| Aspect | Details |
|--------|---------|
| **Language** | COBOL |
| **Architecture Pattern** | Three-tier (UI, Business Logic, Data) |
| **Data Format** | Fixed-point decimal (PIC 9(6)V99) |
| **Interface Type** | Interactive menu-driven console |
| **Initial Balance** | 1000.00 |
| **Max Account Balance** | 9,999,999.99 |

---

## Sequence Diagram - Data Flow

```mermaid
sequenceDiagram
    participant User
    participant MainProgram as MainProgram<br/>(main.cob)
    participant Operations as Operations<br/>(operations.cob)
    participant DataProgram as DataProgram<br/>(data.cob)

    User->>MainProgram: Start Program
    loop Menu Loop (Until Exit)
        MainProgram->>User: Display Menu
        User->>MainProgram: Enter Choice (1-4)
        
        alt Choice = 1 (View Balance)
            MainProgram->>Operations: CALL 'Operations' USING 'TOTAL '
            Operations->>DataProgram: CALL 'DataProgram' USING 'READ'
            DataProgram-->>Operations: Return STORAGE-BALANCE
            Operations->>User: Display "Current balance: [amount]"
            Operations-->>MainProgram: Return
            
        else Choice = 2 (Credit Account)
            MainProgram->>Operations: CALL 'Operations' USING 'CREDIT'
            Operations->>User: Display "Enter credit amount:"
            User->>Operations: Enter AMOUNT
            Operations->>DataProgram: CALL 'DataProgram' USING 'READ'
            DataProgram-->>Operations: Return STORAGE-BALANCE
            Operations->>Operations: ADD AMOUNT to FINAL-BALANCE
            Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE'
            DataProgram->>DataProgram: Update STORAGE-BALANCE
            DataProgram-->>Operations: Return
            Operations->>User: Display "Amount credited. New balance: [amount]"
            Operations-->>MainProgram: Return
            
        else Choice = 3 (Debit Account)
            MainProgram->>Operations: CALL 'Operations' USING 'DEBIT '
            Operations->>User: Display "Enter debit amount:"
            User->>Operations: Enter AMOUNT
            Operations->>DataProgram: CALL 'DataProgram' USING 'READ'
            DataProgram-->>Operations: Return STORAGE-BALANCE
            alt FINAL-BALANCE >= AMOUNT
                Operations->>Operations: SUBTRACT AMOUNT from FINAL-BALANCE
                Operations->>DataProgram: CALL 'DataProgram' USING 'WRITE'
                DataProgram->>DataProgram: Update STORAGE-BALANCE
                DataProgram-->>Operations: Return
                Operations->>User: Display "Amount debited. New balance: [amount]"
            else FINAL-BALANCE < AMOUNT
                Operations->>User: Display "Insufficient funds for this debit."
            end
            Operations-->>MainProgram: Return
            
        else Choice = 4 (Exit)
            MainProgram->>User: Display "Exiting the program. Goodbye!"
            MainProgram->>MainProgram: Set CONTINUE-FLAG = 'NO'
        end
    end
    MainProgram->>MainProgram: STOP RUN
```

---

## Future Modernization Considerations

This legacy COBOL system is a candidate for modernization to:
- Implement persistent database storage (replacing in-memory balance)
- Migrate to modern web-based or REST API interfaces
- Add transaction history logging
- Implement role-based access control
- Add comprehensive error handling and validation
- Support multi-user concurrent access
- Include audit trails for compliance
