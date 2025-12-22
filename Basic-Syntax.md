## Variables and Constants

Slang distinguishes between mutable variables and static constants:

### let
Declares a variable that can change. These are stored in registers or on the stack depending on availability.
```rust
let myItem = 0;
```

### const
Declares a value that never changes, similar to `define` in IC10. Using `const` is more optimized because the compiler does not need to assign a register for it, and the value of the `const` is injected at compile-time to reduce line count
```rust
const targetTemp = 20c;
```

## Data Types and Units

### Numbers with Units

Slang supports "Temperature Literals". This allows you to specify a temperature in your unit of choice (Celsius, Kelvin, and Fahrenheit) without needing to convert the temp to Kelvin in your code. This dramatically improves readability and lets you focus more on your core logic rather than conversions.
```rust
let tempC = 20c;
let tempF = 68f;
let tempK = 293.15k;
```
If the unit suffix is omitted, Slang assumes you are using Kelvin and will NOT process the number. All temperature literals are converted to Kelvin at compile-time.

## Device Interaction

The `device` keyword allows you to map an IC10 pin to a readable name. This also allows you to use the **_WIP_** dot notation to set and load items from a device. Unless you are using batched / named commands, you must provide a `device` to the function.

```rust
device airConditioner = "d0";

airConditioner.On = true;
let temperatureSetting = airConditioner.Setting;
```

The long-handed syntax for the snippet above would be:

```rust
device airConditioner = "d0";

set(airConditioner, "On", true);
let temperatureSetting = load(airConditioner, "Setting");
```