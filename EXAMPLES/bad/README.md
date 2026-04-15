# ❌ Dark Code Examples

**Before:** Code that AI typically generates (and why it's dangerous)

---

## Example 1: Magic Numbers

### ❌ Bad:
```python
def calc(d, r):
    return d * r
```

**Problems:**
- What does `d` represent? Price? Distance? Duration?
- What does `r` represent? Rate? Ratio? Radius?
- What does the function return? Discount? Result? Revenue?
- No validation for edge cases
- No documentation

---

## Example 2: Hidden Side Effects

### ❌ Bad:
```python
def process_user(user_id):
    user = db.get(user_id)
    user.last_login = now()
    db.save(user)
    send_email(user.email, "Welcome back!")
    log_activity(user_id, "login")
    return user
```

**Problems:**
- Function name suggests it returns user, but also:
  - Updates database
  - Sends email
  - Logs activity
- No indication of side effects in signature
- Hard to test (need to mock db, email, logging)
- Violates single responsibility principle

---

## Example 3: Mysterious Dependencies

### ❌ Bad:
```python
def validate(data):
    if not data:
        return False
    
    config = load_config()
    rules = get_rules(config['env'])
    
    for rule in rules:
        if rule.check(data):
            return True
    
    return False
```

**Problems:**
- Where does `load_config()` come from? (import? global?)
- What is `get_rules()`? Database? File? Hardcoded?
- What does `rule.check()` do?
- No type hints
- No documentation of validation logic

---

## Example 4: Deeply Nested Code

### ❌ Bad:
```python
def process_order(order):
    if order:
        if order.items:
            if order.customer:
                if order.customer.active:
                    if order.total > 0:
                        if order.payment:
                            if order.payment.verified:
                                # Finally do something
                                return ship_order(order)
                            else:
                                return None
                        else:
                            return None
                    else:
                        return None
                else:
                    return None
            else:
                return None
        else:
            return None
    else:
        return None
```

**Problems:**
- Arrow anti-pattern (deep nesting)
- Hard to follow logic
- Multiple exit points buried in nesting
- No early returns
- Cognitive overload

---

## Example 5: Unexplained Business Logic

### ❌ Bad:
```python
def calculate_shipping(order):
    if order.total > 100:
        return 0
    elif order.weight < 5:
        return 5.99
    elif order.zone == 'local':
        return 7.99
    else:
        return 12.99 + (order.weight * 0.5)
```

**Problems:**
- Why $100 threshold for free shipping? (Company policy? Competitor?)
- Why 5 lbs for lightweight rate? (Carrier requirement?)
- What are the valid zones? (Where is this defined?)
- No documentation of business rules
- Magic numbers everywhere

---

## Example 6: No Error Handling

### ❌ Bad:
```python
def fetch_user_data(user_id):
    response = requests.get(f"https://api.example.com/users/{user_id}")
    data = response.json()
    return {
        'name': data['name'],
        'email': data['email'],
        'role': data['role']
    }
```

**Problems:**
- What if API is down?
- What if user doesn't exist (404)?
- What if response is malformed?
- What if required fields are missing?
- No timeout specified
- No retry logic

---

## Example 7: Unclear Variable Names

### ❌ Bad:
```python
def p(d, t):
    r = []
    for i in d:
        if i['t'] == t:
            r.append(i)
    return r
```

**Problems:**
- What is `p`? Process? Parse? Print?
- What is `d`? Data? Dictionary? Dataset?
- What is `t`? Type? Time? Tag?
- What is `r`? Result? Response? Records?
- What is `i`? Item? Index? Instance?

---

## Example 8: Dead Code

### ❌ Bad:
```python
def process_payment(amount, currency, user_id):
    # Old validation - keeping just in case
    # if amount < 0:
    #     raise ValueError("Negative amount")
    
    # Deprecated: use new service instead
    # legacy_validation(amount)
    
    # TODO: Remove after Q2 2026
    debug_mode = True
    
    if debug_mode:
        print(f"Processing {amount} {currency} for {user_id}")
    
    # Actual processing
    result = payment_gateway.charge(amount, currency, user_id)
    
    # Unused variable
    timestamp = datetime.now()
    
    return result
```

**Problems:**
- Commented-out code (why is it there?)
- TODO comments that never get done
- Unused variables
- Debug code left in production
- No cleanup before commit

---

## The Cost of Dark Code

**Amazon's Lesson (April 2026):**
- 16,000 engineers fired
- AI wrote code nobody understood
- Organizational comprehension crisis
- Years of technical debt

**Don't let this happen to you.**

Use the Transparent Code Standard.

---

**Source:** Inspired by Nate B. Jones, AI News & Strategy Daily (April 13, 2026)
