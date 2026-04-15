# SKILL.md — Transparent Code Generation

**Skill Name:** transparent-code  
**Version:** 1.1  
**Created:** 2026-04-14  
**Last Updated:** 2026-04-14  
**Author:** Neal Vance + Merlin

---

## 🎯 **Purpose**

Generate code that is:
1. **Immediately understandable** by any developer
2. **Fully documented** with explanations of what, why, where, and where-to
3. **Review-ready** with built-in quality checks
4. **Free of "dark code"** (unclear, untraceable, or unreasoned logic)
5. **Aligned with industry best practices** (SOLID, DRY, KISS, YAGNI)

---

## 📋 **Code Generation Checklist**

**EVERY time code is written, verify:**

### **Phase 1: Correctness ✅**
- [ ] Does the code work and fulfill requirements?
- [ ] Are all edge cases handled?
- [ ] Are there any obvious logic issues?
- [ ] Does it handle errors gracefully?
- [ ] Are inputs validated?
- [ ] Are outputs correct and expected?
- [ ] **Test:** Can I trace a sample input through to output?

### **Phase 2: Clarity ✅**
- [ ] Is the code easy to understand?
- [ ] Are variable/method names clear and descriptive?
- [ ] Is the code more complex than necessary? (Simplify if yes)
- [ ] Is there needless duplication? (DRY principle)
- [ ] Are functions small and focused? (Single responsibility)
- [ ] Is the flow logical and easy to follow?
- [ ] **Test:** Would a new hire understand this in 10 minutes?

### **Phase 3: Documentation ✅**
- [ ] Do comments explain WHY instead of WHAT?
- [ ] Is the purpose of each function clear?
- [ ] Are data sources documented? (Where is information coming from?)
- [ ] Are data destinations documented? (Where is it going?)
- [ ] Are assumptions stated explicitly?
- [ ] Are trade-offs explained?
- [ ] **Test:** Can someone else maintain this without asking me questions?

### **Phase 4: Testing ✅**
- [ ] Does the code have appropriate unit tests?
- [ ] Are happy paths tested?
- [ ] Are edge cases tested?
- [ ] Are error conditions tested?
- [ ] Can tests be run easily?
- [ ] **Test:** Do tests cover 80%+ of code paths?

### **Phase 5: Security ✅**
- [ ] Are there any security vulnerabilities?
- [ ] Are inputs sanitized?
- [ ] Are secrets handled properly? (No hardcoded credentials)
- [ ] Is sensitive data protected?
- [ ] Are permissions/access controls appropriate?
- [ ] **Test:** What happens if a malicious user tries to break this?

### **Phase 6: Architecture ✅**
- [ ] Does this fit into the existing system architecture?
- [ ] Are dependencies appropriate?
- [ ] Is the code modular and reusable?
- [ ] Does it follow existing patterns?
- [ ] Will this be easy to support in the future?
- [ ] **Test:** Does this belong here, or somewhere else?

### **Phase 7: Best Practices ✅**
- [ ] Does it conform to coding style guidelines?
- [ ] Are naming conventions followed?
- [ ] Is formatting consistent?
- [ ] Are language-specific idioms used correctly?
- [ ] Is technical debt documented?
- [ ] **Test:** Would a senior engineer approve this in code review?

### **Phase 8: Clean Code Principles ✅**
- [ ] **SOLID:** Does it follow SOLID principles?
- [ ] **DRY:** Is there any duplication? (Don't Repeat Yourself)
- [ ] **KISS:** Is it as simple as possible? (Keep It Simple, Stupid)
- [ ] **YAGNI:** Am I adding unnecessary features? (You Ain't Gonna Need It)
- [ ] **Boy Scout Rule:** Is the code cleaner than I found it?
- [ ] **Test:** Can I remove any code and still have it work?

---

## 📖 **Code Documentation Standards**

### **1. File Header**

Every code file must start with:

```python
#!/usr/bin/env python3
"""
[FILE PURPOSE]

One paragraph explaining what this file does and why it exists.

DATA FLOW:
  Input:  [Where data comes from]
  Output: [Where data goes to]
  Dependencies: [External systems, APIs, files]

ASSUMPTIONS:
  - [List key assumptions]

TRADE-OFFS:
  - [Why this approach was chosen over alternatives]

EXAMPLE USAGE:
  >>> from this_module import main_function
  >>> result = main_function(input_data)
  >>> print(result)

Author: [Your name]
Date: [Creation date]
Version: [Version number]
"""
```

---

### **2. Function/Method Documentation**

Every function must have:

```python
def process_user_data(user_input: str, validate: bool = True) -> Dict:
    """
    [WHAT] Process and validate user input data.
    
    [WHY] This function exists to ensure all user input is sanitized
          before being stored in the database. Prevents injection attacks
          and ensures data consistency.
    
    [WHERE FROM] 
      - user_input: Raw string from user-facing form
      - validate: Configuration flag from settings.py
    
    [WHERE TO]
      - Returns validated dict ready for database insertion
      - Logs validation failures to audit log
    
    Args:
        user_input: Raw user input string (expected format: "name|email|phone")
        validate: Whether to run validation checks (default: True)
    
    Returns:
        Dict with keys: 'name', 'email', 'phone', 'validated_at'
        Returns None if validation fails
    
    Raises:
        ValidationError: If input format is incorrect
        DatabaseError: If database connection fails
    
    Side Effects:
        - Writes to audit_log table on validation failure
        - Updates last_processed timestamp in config
    
    Example:
        >>> process_user_data("John|john@example.com|555-1234")
        {'name': 'John', 'email': 'john@example.com', 'phone': '555-1234', 
         'validated_at': '2026-04-14T10:30:00'}
    
    Tests:
        - test_process_user_data_valid_input()
        - test_process_user_data_invalid_format()
        - test_process_user_data_edge_case_empty_string()
    """
```

---

### **3. Inline Comments**

**GOOD** (explains WHY):
```python
# Retry 3 times before failing - handles transient network issues
# without immediately surfacing errors to users
for attempt in range(3):
    try:
        return api_call()
    except ConnectionError:
        if attempt == 2:
            raise
        time.sleep(1)
```

**BAD** (explains WHAT - redundant):
```python
# Loop 3 times
for attempt in range(3):
    # Try to call API
    try:
        return api_call()
    # Catch connection errors
    except ConnectionError:
        # If last attempt, raise
        if attempt == 2:
            raise
        # Wait 1 second
        time.sleep(1)
```

---

### **4. Complex Logic Blocks**

Any non-obvious logic must have a preceding comment:

```python
# DECISION: Using binary search here instead of linear scan
# WHY: Dataset is 100K+ records, binary search is O(log n) vs O(n)
# TRADE-OFF: Requires sorted data, but we sort once at load time
# and search many times, so amortized cost is lower
# REFERENCE: https://en.wikipedia.org/wiki/Binary_search_algorithm
left, right = 0, len(records) - 1
while left <= right:
    mid = (left + right) // 2
    if records[mid]['timestamp'] == target:
        return records[mid]
    elif records[mid]['timestamp'] < target:
        left = mid + 1
    else:
        right = mid - 1
```

---

### **5. Data Flow Comments**

Trace data through the system:

```python
# DATA FLOW:
# 1. user_request (JSON from HTTP POST) 
#    ↓
# 2. parse_request() → validated_dict (schema-validated)
#    ↓
# 3. transform_data() → normalized_dict (standardized format)
#    ↓
# 4. database.insert() → record_id (stored in PostgreSQL)
#    ↓
# 5. return {'id': record_id, 'status': 'created'} (HTTP 201 response)
```

---

### **6. Decision Records**

For significant architectural decisions:

```python
# ╔═══════════════════════════════════════════════════════════╗
# ║  ARCHITECTURAL DECISION RECORD (ADR)                     ║
# ╠═══════════════════════════════════════════════════════════╣
# ║  Decision: Use SQLite instead of PostgreSQL              ║
# ║  Date: 2026-04-14                                        ║
# ║  Status: Accepted                                        ║
# ╠═══════════════════════════════════════════════════════════╣
# ║  Context:                                                 ║
# ║  - Single-user application                                ║
# ║  - No concurrent writes expected                          ║
# ║  - Simplicity > scalability for this use case             ║
# ╠═══════════════════════════════════════════════════════════╣
# ║  Consequences:                                            ║
# ║  ✅ Zero configuration, file-based DB                    ║
# ║  ✅ No separate service to manage                        ║
# ║  ❌ Not suitable if we add multi-user support later      ║
# ║                                                           ║
# ║  Revisit: When user count > 1 or concurrent writes needed║
# ╚═══════════════════════════════════════════════════════════╝
```

---

## 🌑 **Dark Code Elimination**

**"Dark Code"** = Code that is difficult to understand, trace, or reason about.

### **Signs of Dark Code:**

❌ **Magic Numbers**
```python
# BAD
if retry_count > 3:
    timeout = 30
    multiplier = 1.5
```

```python
# GOOD
MAX_RETRY_ATTEMPTS = 3
DEFAULT_TIMEOUT_SECONDS = 30
BACKOFF_MULTIPLIER = 1.5

if retry_count > MAX_RETRY_ATTEMPTS:
    timeout = DEFAULT_TIMEOUT_SECONDS
    multiplier = BACKOFF_MULTIPLIER
```

---

❌ **Unclear Variable Names**
```python
# BAD
def calc(d, r):
    return d * r
```

```python
# GOOD
def calculate_total_discount(price: float, discount_rate: float) -> float:
    """Calculate discount amount given price and rate."""
    return price * discount_rate
```

---

❌ **Hidden Side Effects**
```python
# BAD - Function modifies global state without indicating it
def process_data(data):
    global total_processed
    total_processed += 1
    return data.strip()
```

```python
# GOOD - Side effect is explicit in function name and docs
def process_data_and_update_counter(data: str) -> Tuple[str, int]:
    """
    Process data AND increment global counter.
    Returns tuple of (processed_data, new_counter_value)
    """
    global total_processed
    total_processed += 1
    return data.strip(), total_processed
```

---

❌ **Mysterious Dependencies**
```python
# BAD
import sys
sys.path.append('/some/random/path')
from mystery_module import do_stuff
```

```python
# GOOD
# Adding custom module path for legacy compatibility
# TODO: Remove after Q3 2026 when legacy system is deprecated
import sys
sys.path.append('/opt/legacy/compat')
from legacy_adapter import do_stuff  # Legacy system adapter
```

---

❌ **Unexplained Business Logic**
```python
# BAD
if user.age >= 18 and user.age < 65:
    rate = 0.05
elif user.age >= 65:
    rate = 0.03
```

```python
# GOOD
# Premium rates based on actuarial risk tables (2026 revision)
# Source: Risk Assessment Document v3.2, Section 4.1
# - Standard rate (18-64): 5.0%
# - Senior rate (65+): 3.0% (lower risk profile)
MIN_AGE_STANDARD = 18
RETIREMENT_AGE = 65
STANDARD_PREMIUM_RATE = 0.05
SENIOR_PREMIUM_RATE = 0.03

if user.age >= MIN_AGE_STANDARD and user.age < RETIREMENT_AGE:
    rate = STANDARD_PREMIUM_RATE
elif user.age >= RETIREMENT_AGE:
    rate = SENIOR_PREMIUM_RATE
```

---

❌ **Deeply Nested Code**
```python
# BAD
def process_order(order):
    if order:
        if order.items:
            if order.customer:
                if order.customer.active:
                    # ... 5 more levels
```

```python
# GOOD
def process_order(order: Optional[Order]) -> bool:
    """Process order if valid. Returns True on success."""
    if not order:
        return False
    
    if not order.items:
        return False
    
    if not order.customer or not order.customer.active:
        return False
    
    # Process the order
    return True
```

---

## 🧪 **Testing Standards**

### **Every function should have:**

```python
def test_process_user_data_valid_input():
    """
    Test: Valid input returns validated dict
    
    WHY: Ensures core functionality works
    
    INPUT: Properly formatted string "name|email|phone"
    EXPECTED: Dict with validated fields and timestamp
    """
    result = process_user_data("John|john@example.com|555-1234")
    assert result['name'] == 'John'
    assert result['validated_at'] is not None
```

```python
def test_process_user_data_invalid_format():
    """
    Test: Invalid format raises ValidationError
    
    WHY: Ensures bad input is rejected gracefully
    
    INPUT: Malformed string missing delimiters
    EXPECTED: ValidationError raised, logged to audit
    """
    with pytest.raises(ValidationError):
        process_user_data("invalid input format")
```

```python
def test_process_user_data_edge_case_empty_string():
    """
    Test: Empty string handled gracefully
    
    WHY: Edge case - users might submit blank forms
    
    INPUT: Empty string
    EXPECTED: ValidationError (not crash, not None)
    """
    with pytest.raises(ValidationError):
        process_user_data("")
```

---

## 📐 **SOLID Principles**

### **Applied to Every Code Generation:**

**S - Single Responsibility Principle**
```python
# BAD: One function does everything
def process_and_save_and_email(user_data):
    # Validate
    # Save to DB
    # Send email
    # Log activity
    pass

# GOOD: Each function does one thing
def validate_user_data(data: Dict) -> bool: ...
def save_user_to_database(data: Dict) -> int: ...
def send_welcome_email(user_id: int) -> None: ...
def log_user_activity(user_id: int, action: str) -> None: ...
```

**O - Open/Closed Principle**
```python
# BAD: Modify code for every new type
def calculate_area(shape):
    if shape.type == 'circle':
        return 3.14 * shape.radius ** 2
    elif shape.type == 'rectangle':
        return shape.width * shape.height

# GOOD: Extend without modifying
class Shape(ABC):
    @abstractmethod
    def area(self) -> float: pass

class Circle(Shape): ...
class Rectangle(Shape): ...
```

**L - Liskov Substitution Principle**
```python
# BAD: Subclass breaks parent contract
class Bird:
    def fly(self): pass

class Penguin(Bird):
    def fly(self):
        raise NotImplementedError  # Violates LSP

# GOOD: Proper abstraction
class Bird(ABC):
    @abstractmethod
    def move(self): pass

class FlyingBird(Bird):
    def move(self): self.fly()
    
class FlightlessBird(Bird):
    def move(self): self.walk()
```

**I - Interface Segregation Principle**
```python
# BAD: One large interface
class Worker:
    def work(self): pass
    def eat(self): pass
    def sleep(self): pass

# GOOD: Focused interfaces
class Workable(ABC):
    @abstractmethod
    def work(self): pass

class Feedable(ABC):
    @abstractmethod
    def eat(self): pass
```

**D - Dependency Inversion Principle**
```python
# BAD: Depends on concrete class
class UserService:
    def __init__(self):
        self.db = MySQLDatabase()  # Hard dependency

# GOOD: Depends on abstraction
class UserService:
    def __init__(self, database: DatabaseInterface):
        self.db = database  # Depends on interface
```

---

## 🔄 **Review Process**

### **Self-Review (Before Submitting Code):**

1. **Read your own code as if you're a stranger**
   - Would you understand it in 6 months?
   - Could a new team member follow it?

2. **Trace the data flow**
   - Can you follow data from input to output?
   - Are all transformations documented?

3. **Check for assumptions**
   - Are all assumptions stated?
   - What happens if assumptions are wrong?

4. **Verify error handling**
   - What can go wrong?
   - Is each failure mode handled?
   - Are errors logged and reported?

5. **Apply the "Grandma Test"**
   - Could you explain this code to a non-programmer?
   - If not, it's too complex

---

## 🤖 **AI-Era Considerations**

### **When Using AI-Generated Code:**

```python
# AI-GENERATED CODE NOTICE
# Generated by: [AI Model Name]
# Date: [Generation Date]
# Prompt: [Brief description of what was asked]
#
# HUMAN REVIEW REQUIRED:
# □ Verified logic is correct
# □ Checked for security issues
# □ Validated edge cases
# □ Added domain-specific knowledge
# □ Tested thoroughly
#
# WHY AI WAS USED:
# - Boilerplate code (saves time)
# - Common patterns (well-tested)
# - Initial draft (human refines)
```

### **AI Code Review Checklist:**
- [ ] Does the AI understand the business context?
- [ ] Are there hidden assumptions in the generated code?
- [ ] Is the code secure (AI doesn't know your threat model)?
- [ ] Does it follow your team's conventions?
- [ ] Have you tested it thoroughly?

---

## 📚 **References**

### **Code Review Best Practices:**
- Google Code Review Guide: https://google.github.io/eng-practices/
- Atlassian Code Review Guide: https://www.atlassian.com/blog/git/code-review-best-practices
- GitHub PR Best Practices 2026: https://gitautoreview.com/blog/github-code-review-best-practices-2026

### **Clean Code Principles:**
- "Clean Code" by Robert C. Martin
- "The Pragmatic Programmer" by Hunt & Thomas
- "Code Complete" by Steve McConnell
- SOLID Principles: https://en.wikipedia.org/wiki/SOLID

### **Documentation Standards:**
- Google Python Style Guide: https://google.github.io/styleguide/pyguide.html
- PEP 257 (Docstring Conventions): https://peps.python.org/pep-0257/
- Architectural Decision Records: https://adr.github.io/

### **Dark Code Patterns:**
- Code Smells: https://refactoring.guru/smells
- Anti-Patterns: https://en.wikipedia.org/wiki/Anti-pattern

---

## ✅ **Skill Activation**

**When to use this skill:**
- Any code generation task
- Code review requests
- Debugging sessions
- Architecture planning
- Teaching/mentoring scenarios

**How to activate:**
1. User requests code
2. I follow this skill's checklist (all 8 phases)
3. Code is generated with full documentation
4. Self-review is performed before delivery
5. Checklist results are shared with user

**Output Format:**
```
✅ CODE QUALITY CHECKLIST

Phase 1: Correctness     ✅ Pass
Phase 2: Clarity         ✅ Pass
Phase 3: Documentation   ✅ Pass
Phase 4: Testing         ✅ Pass (X tests included)
Phase 5: Security        ✅ Pass
Phase 6: Architecture    ✅ Pass
Phase 7: Best Practices  ✅ Pass
Phase 8: Clean Code      ✅ Pass (SOLID, DRY, KISS verified)

NOTES:
- [Any trade-offs or known limitations]
- [Technical debt items]
- [Future improvement suggestions]
```

---

## 📝 **Version History**

| Version | Date | Changes |
|---------|------|---------|
| v1.0 | 2026-04-14 | Initial creation based on Neal's requirements |
| v1.1 | 2026-04-14 | Added SOLID principles, AI-era considerations, industry research |

---

**This skill is now ACTIVE for all future code generation.** 🎉
