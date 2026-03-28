# CalCLI Specifications

## Overview
CLI based calculator with a simple interface.

## Features

### Core Functionality
- Simple CLI interface
- Once started, prints "Write your calculation: " as a prompt
- User enters numbers with operators between them
- Once user hits enter, the app calculates the expression

### Ans Variable
- Stores the last result as "Ans"
- Users can use "Ans" instead of a number in subsequent calculations
- Takes the last result as the number instead of "Ans"

### Expression Evaluation
- Support standard arithmetic operators (+, -, *, /)
- Handle integers and floating-point numbers
- Support parentheses for grouping
- Implement PEMDAS (order of operations)

## Examples

### Basic Calculation
```
User writes: 300/8
App writes: Ans: 37.5
```

### Using Ans Variable
```
User calculates: 4+4
App writes: Ans: 8

User writes: ans-4
App writes: Ans: 4
```

### Complex Calculation with PEMDAS
```
User writes: 4*4-3+4/2
App calculates using proper order of operations
```

### Test Case
```
Input: (6*1+22.90*18)/24
Expected Result: 17.425
```

## User Stories

### US1 - Basic Application
Creating the basic application itself with implementation of all requirements.

### US2 - ASCII Graphic
Display a colorful ASCII graphic introducing the CalCLI application when started.

### US3 - Command Line Arguments
Accept the first argument as an initial calculation.
- Example: `calc (18+4)/2`
- App calculates it and gives the answer
- Continues to interactive mode normally

## Technical Requirements

- Use Rust for implementation
- Handle division by zero gracefully
- Handle invalid expressions gracefully
- Display results with appropriate precision
