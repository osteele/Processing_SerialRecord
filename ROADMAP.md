# SerialRecord Development Roadmap

This document outlines the planned future development for the SerialRecord library for Processing. The roadmap is organized into different timeframes and categories.

## Guiding Principles

All future development must align with the library's core design philosophy:

- **Ease of use for novice programmers** is the top priority
- **Error detection and helpful error messages** over performance
- **Simplicity over flexibility** - keep the API minimal
- **Human-readable data formats** for easy debugging

## Version 0.5.0 (Next Release)

### Testing Infrastructure
**Priority: HIGH**
**Status: Planned**

Adding automated testing is the highest priority to ensure reliability and enable confident refactoring.

- [ ] Add JUnit 5 dependency to `pom.xml`
- [ ] Create test suite for CSV parsing logic
  - Test various separators (comma, tab, space, semicolon)
  - Test field name extraction
  - Test value count mismatch detection
  - Test invalid number format handling
- [ ] Add tests for `SerialUtils.findArduinoPort()`
  - Mock serial port detection on different platforms
- [ ] Add integration tests with mock Serial connections
- [ ] Configure CI to run tests automatically
- [ ] Achieve >80% code coverage

**Benefits**: Catches regressions, enables confident refactoring, easier for contributors

---

## Version 0.6.0 (Future)

### Float and Double Support
**Priority: MEDIUM**
**Status: Under Consideration**

Expand beyond integer-only values to support floating-point numbers.

**Proposed API**:
```java
// Constructor with type specification
SerialRecord record = new SerialRecord(this, serial, 3, SerialRecord.FLOAT);

// Or separate class
FloatSerialRecord record = new FloatSerialRecord(this, serial, 3);
record.floatValues[0] = 3.14;
record.send();
```

**Design Considerations**:
- Should we support mixed types (int + float in same record)?
- How to maintain backward compatibility?
- What precision to use for ASCII representation?
- Should double be supported separately from float?

**Challenges**:
- Maintaining simplicity for novice users
- Avoiding confusion with multiple data types
- Increased complexity in parsing and error messages
- CSV representation of floats (decimal places, scientific notation)

**Alternative**: Users can scale floats to integers (e.g., `(int)(temperature * 100)`)

**Decision Required**: Does this add too much complexity for the target audience?

---

### Configurable Timeout Support
**Priority: MEDIUM**
**Status: Under Consideration**

Add optional timeout parameters to prevent indefinite blocking.

**Proposed API**:
```java
// Timeout in milliseconds
record.setTimeout(5000);  // 5 second timeout

// Or timeout on individual reads
boolean success = record.read(5000);  // timeout after 5s

// Check if last read timed out
if (record.isTimeout()) {
  println("No data received within timeout period");
}
```

**Use Cases**:
- Detecting disconnected Arduino
- Handling intermittent communication
- Building robust applications that can recover from errors

**Design Considerations**:
- What should timeout default to? (no timeout? 1 second?)
- Should timeout apply to `available()` checks or actual reads?
- How to distinguish timeout from "no data available"?

**Challenges**:
- Complexity for novice users (another concept to understand)
- Processing's Serial class is blocking - may require threading
- Error messages need to explain timeouts clearly

**Alternative**: Users can check `millis()` since last successful read

---

## Version 1.0.0 (Long-term)

### Enhanced Data Type Support
**Priority: LOW**
**Status: Research Phase**

Potentially support additional data types beyond int/float.

**Possibilities**:
- **String values**: `name:hello,count:42`
- **Boolean values**: `isPressed:true,value:100`
- **Byte arrays**: For efficient binary data embedded in CSV
- **Timestamps**: Automatic timestamping on Arduino side

**Concerns**:
- Significantly increases complexity
- May conflict with "simplicity over flexibility" principle
- Most use cases are covered by integers

**Recommendation**: Only add if there's strong user demand and a design that maintains simplicity

---

### Connection State Detection
**Priority: LOW**
**Status: Planned**

Detect when Arduino is disconnected or connection is lost.

**Proposed API**:
```java
if (record.isConnected()) {
  record.send();
} else {
  println("Arduino disconnected!");
}

// Or callback-based
record.onDisconnect(() -> {
  println("Lost connection to Arduino");
});
```

**Challenges**:
- Platform-specific serial port behavior
- Distinguishing "no data" from "disconnected"
- Polling vs. event-driven detection

---

### Smart Port Detection Improvements
**Priority: LOW**
**Status: Research Phase**

Improve `SerialUtils.findArduinoPort()` to work better across platforms.

**Proposed Enhancements**:
- **Linux support**: Detect `/dev/ttyACM*` and `/dev/ttyUSB*` patterns
- **Persistent port IDs**: Remember which port was used previously
- **Arduino board detection**: Query the serial port to confirm an Arduino is connected
- **Multiple Arduino handling**: Detect and list all connected Arduinos

**Challenges**:
- Platform-specific serial port naming conventions
- Permission issues on Linux
- Different Arduino board types (Uno, Mega, Leonardo, etc.)

---

## Not Planned

These features have been considered and are **not planned** for inclusion:

### Binary Protocol Support
**Reason**: Conflicts with "easy to inspect" design goal. Binary data can't be viewed in Serial Monitor.

**Alternative**: Use Processing's built-in Serial class directly for binary protocols.

### Variable-Length Records
**Reason**: Fixed-length records enable error detection (mismatched value counts). This is a core feature.

**Alternative**: Use a very large fixed size, or create multiple SerialRecord instances for different record types.

### Custom Separators
**Reason**: Supporting comma, tab, space, and semicolon covers the common cases. More options add complexity.

**Alternative**: Pre-process data if you need different separators.

### Asynchronous/Callback API
**Reason**: Adds complexity for novice programmers. Processing's draw loop provides a simple polling model.

**Alternative**: Advanced users can use threads or Processing's Serial events directly.

### Built-in Data Logging
**Reason**: Easy to implement in user code with `println()` or file I/O. Not core to the library's purpose.

**Alternative**: Use Processing's PrintWriter or Table classes.

---

## Contributing to the Roadmap

Have an idea for a feature? Here's how to propose it:

1. **Check existing issues** to see if it's already proposed
2. **Open a GitHub issue** with the "feature request" label
3. **Describe the use case**: Why do you need this feature?
4. **Show what you can't do now**: What's the limitation with current features?
5. **Propose an API**: What would the code look like?
6. **Consider the target audience**: Does it help or confuse novices?

**Review Process**:
- Feature proposals are discussed in GitHub issues
- Maintainers evaluate alignment with design philosophy
- Community feedback is considered
- Accepted features are added to this roadmap

---

## Timeline Disclaimers

- **Timeframes are estimates** and subject to change based on contributor availability
- **Priority can shift** based on user feedback and bug reports
- **Features may be dropped** if they prove too complex or misaligned with goals
- **Pull requests welcome** - you can help implement these features!

---

## Completed Roadmap Items

Items that were previously on the roadmap and have been completed:

### Processing 4 Support ✅
**Completed**: Version 0.5.0
- Updated dependencies from Processing 3.3.7 to 4.3
- Updated Java target to 1.8
- Verified compatibility with Processing 4.x

### Code Quality Improvements ✅
**Completed**: Version 0.5.0
- Replaced StringBuffer with StringBuilder
- Fixed thread safety with ConcurrentHashMap
- Extracted magic numbers to named constants
- Added comprehensive JavaDoc warnings

### Bug Fixes ✅
**Completed**: Version 0.5.0
- Fixed error reporting logic (was inverted)
- Fixed `read(int[])` parameter being ignored
- Fixed thread safety in SerialPortConnection

---

## Questions or Suggestions?

- Open a [GitHub Issue](https://github.com/osteele/Processing_SerialRecord/issues)
- Start a [GitHub Discussion](https://github.com/osteele/Processing_SerialRecord/discussions)
- See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose features

Last Updated: 2025-11-07
