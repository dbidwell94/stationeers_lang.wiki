<!--toc:start-->

- [Literals](#literals)
  - [Numbers](#numbers)
  - [Temperature Literals](#temperature-literals)
  - [Booleans](#booleans)
  - [Strings](#strings)
  - [Tuples](#tuples)
  - [Arrays](#arrays)
- [Variables](#variables)
  - [`let` - Mutable Variables](#let-mutable-variables)
  - [`const` - Constants](#const-constants)
- [Device Declarations](#device-declarations)
  - [Device Property Access](#device-property-access)
  - [Device Property Assignment](#device-property-assignment)
  - [Device Stack Access](#device-stack-access)
- [Operators](#operators)
  - [Arithmetic Operators](#arithmetic-operators)
  - [Bitwise Operators](#bitwise-operators)
  - [Compound Assignment Operators](#compound-assignment-operators)
  - [Comparison Operators](#comparison-operators)
  - [Logical Operators](#logical-operators)
  - [Ternary Operator](#ternary-operator)
  - [Operator Precedence](#operator-precedence)
- [Control Flow](#control-flow)
  - [`if` / `else`](#if-and-else)
  - [`loop`](#loop)
  - [`while`](#while)
  - [`break`](#break)
  - [`continue`](#continue)
- [Functions](#functions)
  - [Declaration](#declaration)
  - [Invocation](#invocation)
  - [Return Values](#return-values)
- [Parentheses for Grouping](#parentheses-for-grouping)
<!--toc:end-->

Complete syntax reference for the Slang programming language.

## Literals

### Numbers

Numbers can be integers or decimals. Underscores are allowed as visual
separators:

```rust
const integer = 42;                 // Integer
const decimal = 3.14;               // Decimal
const million = 1_000_000;          // Integer with separators
const decimalSeparators = 5_000.50; // Decimal with separators
```

Numbers can also be binary literals, like such:

```rust
const binary = 0b0001; // 1
const hex = 0xffff; // 65,535
const octal = 0o77; // 63
```

Separators can be used for binary literals as well.

```rust
const binary = 0b0000_0001;
const hex = 0xffff_ffff;
const octal = 0o7_777;
```

### Temperature Literals

Append a unit suffix to specify temperature. Values are automatically converted
to Kelvin at compile time:

| Suffix | Unit       | Example |
| ------ | ---------- | ------- |
| `c`    | Celsius    | `20c`   |
| `f`    | Fahrenheit | `68f`   |
| `k`    | Kelvin     | `293k`  |

```rust
const ROOM_TEMP = 20c;       // Converts to 293.15 Kelvin
const FREEZING  = 32f;       // Converts to 273.15 Kelvin
const ABSOLUTE1 = 0k;        // Already in Kelvin
const ABSOLUTE2 = 0;         // Assumed to be in Kelvin
```

### Booleans

Booleans compile to integer values `1` and `0` in IC10.

```rust
device ac = "d0";

ac.Mode = false;
ac.On = true;
```

### Strings

Strings use double or single quotes. They are primarily used for prefab and
name hashes.

```rust
const AC_HASH = hash("StructureAirConditioner");
const AC_NAME_HASH = hash("Greenhouse Air Conditioner");
```

### Tuples

Tuples are ordered groups of data being declared, assigned, or returned.

```rust
let (item1, item2) = (1, 2);
(item1, item2) = (3, 4);

fn returnATuple() {
  return (1, 2);
}

let (returned1, returned2) = returnATuple();
(returned1, returned2) = returnATuple();
```

You MUST handle every item in a tuple or the compiler will throw an error.
If you do not wish to use a specific item in a tuple, you may use an
underscore to ignore it.

```rust
// `2` is ignored.
let (item1, _) = (1, 2);
```

### Arrays

Arrays are now supported in Slang, and are stored on the `db` housing. As such,
arrays are not supported on devices that don't allow stack access (such as
AC's, Filtration Units, Combustion Centrifuge, etc.). As the IC10 housing has a
stack size of 512, v1 reserves 256 slots for Slang and up to 256 slots for user
arrays. Arrays should be considered advanced: constant indices into local arrays
are checked at compile time, but dynamic indices and array parameters have no
runtime bounds checks, so guard those accesses in your code.

There is no source-level `array.length` property or runtime bounds-checking
helper. The compiler retains each local array's size for allocation and
compile-time index checks. Array sizes must be known at compile time; repeat
sizes may be expressions, but must fold to a non-negative whole number. Dynamic
arrays are not supported.

There are 3 ways to create an array in Slang.

1: Pre-populate with already known values / computed values.

```rust
let array = [1, 2, 3, 4, 5]; // this is an array of length 5, all populated with values.
```

2: Declare an array of size X with no values (dangerous if the IC housing had a stack before, as the values will NOT be overridden)

```rust
let array = [|10|]; // this is an array of length 10, with NO values pushed to the stack.
```

3: Declare an array of size X and populate with a default value

```rust
let array = [|10| 0]; // this is an array of length 10, with all 10 values set to `0`
```

You can access items in any array the same as if you were accessing the stack on an external device.

```rust
let arr = [1, 2, 3, 4, 5];
let arr2 = [|10| 123];

let arrItem = arr[1]; // array indexes all start at 0, so 1 is item 2
let arr2Item = arr2[0]; // slang automatically calculates the offset so you can continue 0 based indexing on different arrays
```

## Variables

### `let` Mutable Variables

Declares a variable that can be reassigned:

```rust
let counter = 0;
// ...
counter = counter + 1;
```

### `const` Constants

Declares a compile-time constant. Constants are inlined and do not consume
registers:

```rust
const MAX_PRESSURE = 10_000;
const PRESSURE_LIMIT = MAX_PRESSURE * 2;
const DOOR_HASH = hash("StructureCompositeDoor");
```

Const initializers are evaluated at compile time and may use expressions the
compiler can fold, including arithmetic and references to earlier constants.
They cannot depend on runtime values such as mutable variables, device
properties, or stack reads. The `hash()` function also computes its result at
compile time.

## Device Declarations

The `device` keyword binds a device port or reference ID to a named variable:

```rust
device self = "db";   // IC housing, or device the IC is plugged into (eg. an AC)
device sensor = "d0"; // Device at port d0
device valve = "d1";  // Device at port d1
device ac1 = "$3FC";  // Device with reference ID $3FC (hexadecimal 1020)
device ac2 = "1020";  // Device with reference ID 1020 (decimal)
```

**Note:** Reference IDs can be found in-game using the Configuration cartridge.

### Device Property Access

Read device properties using dot notation:

```rust
let temp = sensor.Temperature;
let pressure = sensor.Pressure;
let isOn = valve.On;
```

### Device Property Assignment

Write to device properties using dot notation:

```rust
valve.On = true;
valve.Setting = 100;
```

### Device Stack Access

> [!IMPORTANT]
> Direct stack indexing is supported on remote devices, but not on the `db`
> housing. For example, `device self = "db"; self[0] = 1;` is not supported
> because it can interfere with Slang's own stack storage.

Slang arrays are a separate supported path to storage on `db`. They use a
reserved region of the housing stack and must be accessed through the array
variable, such as `values[index]`; do not use a `db` device alias to access
that region directly.

Remote device stack access uses square bracket notation:

```rust
device remote = "d1";

let item10 = remote[9]; // stack is 0 based, so index 9 is item 10. This extracts the value at stack index `9` from the device located on pin `d1`
```

Assigning to the stack works in a similar fashion.

```rust
device remote = "d1";

remote[9] = 255; // this sets the value `255` on the device at the `d1` pin on stack index `9`
```

This can be combined with bitwise operations to create packed commands for many devices.

```rust
device printer = "d0";
let desiredQuantity = 15;

let sheets = hash("ItemIronSheets");

printer[0] = (sheets << 16) | (desiredQuantity << 8) | 2; // store the instruction to print 15 iron sheets
```

## Operators

### Arithmetic Operators

| Operator | Description    | Example  |
| -------- | -------------- | -------- |
| `+`      | Addition       | `a + b`  |
| `-`      | Subtraction    | `a - b`  |
| `*`      | Multiplication | `a * b`  |
| `/`      | Division       | `a / b`  |
| `%`      | Modulo         | `a % b`  |
| `**`     | Exponentiation | `a ** b` |
| `-`      | Negation       | `-a`     |

### Bitwise Operators

| Operator | Description                          | Example   |
| -------- | ------------------------------------ | --------- |
| `>>`     | Shift Right by x amount (arithmetic) | `a >> x`  |
| `>>>`    | Shift Right by x amount (logical)    | `a >>> x` |
| `<<`     | Shift Left by x amount               | `a << x`  |
| `&`      | Bitwise AND                          | `a & x`   |
| `\|`     | Bitwise OR                           | `a \| b`  |
| `^`      | Bitwise XOR between 2 values         | `a ^ b`   |
| `~`      | Bitwise NOT to flip every bit        | `~a`      |

Note: `>>` is mapped to `sra` and `>>>` is mapped to `srl`. These differ in function based on how bits are populated when shifting right.
For example:

- When using `>>`, the _sign_ of the number is preserved. If you are shifting a negative number, the result will still be negative, etc.
  - `0b11111110 >> 1` results in `0b11111111` (`0b11111110` is -2, shifting right 1 (arithmetic) results in -1)
- When using `>>>`, all empty spaces to the left are set as `0`, regardless of the sign of a number.
  - `0b11111110 >>> 1` results in `0b01111111` (`0b11111110` is -2, shifting right 1 (logical) results in 127)

### Compound Assignment Operators

Compound assignments combine an operation with assignment. They can update
mutable variables, device properties, and indexed values.

| Operator | Equivalent expression | Example   |
| -------- | --------------------- | --------- |
| `+=`     | `a = a + b`           | `a += b`  |
| `-=`     | `a = a - b`           | `a -= b`  |
| `*=`     | `a = a * b`           | `a *= b`  |
| `/=`     | `a = a / b`           | `a /= b`  |
| `**=`    | `a = a ** b`          | `a **= b` |
| `&=`     | `a = a & b`           | `a &= b`  |
| `\|=`    | `a = a \| b`          | `a \|= b` |
| `^=`     | `a = a ^ b`           | `a ^= b`  |

```rust
let count = 2;
count += 1;

let flags = 0b0011;
flags |= 0b0100;
```

### Comparison Operators

| Operator | Description           | Example  |
| -------- | --------------------- | -------- |
| `==`     | Equal                 | `a == b` |
| `!=`     | Not equal             | `a != b` |
| `<`      | Less than             | `a < b`  |
| `>`      | Greater than          | `a > b`  |
| `<=`     | Less than or equal    | `a <= b` |
| `>=`     | Greater than or equal | `a >= b` |

### Logical Operators

| Operator | Description | Example    |
| -------- | ----------- | ---------- |
| `&&`     | Logical AND | `a && b`   |
| `\|\|`   | Logical OR  | `a \|\| b` |
| `!`      | Logical NOT | `!a`       |

### Ternary Operator

Conditional expressions using `?` and `:`:

```rust
let result = condition ? valueIfTrue : valueIfFalse;
```

### Operator Precedence

Operators are evaluated in the following order, from highest to lowest
precedence:

| Precedence | Operator(s)                                           | Description                             |
| ---------- | ----------------------------------------------------- | --------------------------------------- |
| 1          | `()` `.` `[]`                                         | Grouping, Property access, Stack Access |
| 2          | `!` `-` `~`                                           | Logical NOT, Negation, Bitwise NOT      |
| 3          | `**`                                                  | Exponentiation                          |
| 4          | `*` `/` `%`                                           | Multiplication, Division, Modulo        |
| 5          | `+` `-`                                               | Addition, Subtraction                   |
| 6          | `<<` `>>` `>>>`                                       | Bitwise Shifts                          |
| 7          | `&`                                                   | Bitwise AND                             |
| 8          | `^`                                                   | Bitwise XOR                             |
| 9          | `\|`                                                  | Bitwise OR                              |
| 10         | `<` `<=` `>` `>=`                                     | Comparison                              |
| 11         | `==` `!=`                                             | Equality                                |
| 12         | `&&`                                                  | Logical AND                             |
| 13         | `\|\|`                                                | Logical OR                              |
| 14         | `?:`                                                  | Ternary conditional                     |
| 15         | `=`, `+=`, `-=`, `*=`, `/=`, `**=`, `&=`, `\|=`, `^=` | Assignment and compound assignment      |

Use parentheses to override precedence:

```rust
let result = (20 + 10) * 5;
```

## Control Flow

### if and else

Conditional branching:

```rust
if (tank.Temperature > 30c) {
    ac.On = true;
} else {
    ac.On = false;
}
```

### `loop`

Infinite loop that runs until `break`:

```rust
loop {
    yield();
    // Loop body
    if (condition) {
        break;  // Exit the loop
    }
}
```

### `while`

Conditional loop that runs while the condition is true:

```rust
while (counter < 100) {
    counter = counter + 1;
    yield();
}
```

### `break`

Exits the current loop:

```rust
loop {
    yield();
    // ...
    if (done) {
        break;
    }
}
```

### `continue`

Skips to the next iteration of the current loop:

```rust
loop {
    yield();
    if (shouldSkip) {
        continue;
    }
    // This code is skipped when shouldSkip is true
    // ...
}
```

## Functions

**Warning:** Functions are currently experimental and may produce suboptimal code.

### Declaration

```rust
fn functionName(arg1, arg2) {
    // Function body
    return arg1 + arg2;
}
```

### Invocation

```rust
let result = functionName(10, 20);
```

### Return Values

Use `return` to exit a function and optionally return a value:

```rust
fn calculate(x) {
    if (x < 0) {
        return 0;  // Early return
    }

    return x * 2;
}

fn doWork() {
    // No return value
    return;
}
```

## Parentheses for Grouping

Use parentheses to control operator precedence:

```rust
let result = (a + b) * c;

let complex = (
    temp > 0c &&
    stress < 50 &&
    (pressure < 10_000 || temp > 20c)
);
```
