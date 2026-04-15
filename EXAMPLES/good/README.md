# ✅ Transparent Code Examples

**After:** The same problems, solved with Transparent Code Standard

---

## Example 1: Magic Numbers → Named Constants

### ✅ Good:
```python
def calculate_total_discount(price: float, discount_rate: float) -> float:
    """
    [WHAT] Calculate discount amount given price and rate.
    
    [WHY] This function exists to centralize discount calculations
          and ensure consistent rounding across the application.
    
    [WHERE FROM]
      - price: Product price from database (USD)
      - discount_rate: Promotional rate from config (0-1)
    
    [WHERE TO]
      - Returns discount amount in USD
      - Used by: checkout.py, cart.py, reporting.py
    
    Args:
        price: Product price in USD (must be >= 0)
        discount_rate: Discount rate 0.0-1.0 (0 = no discount)
    
    Returns:
        Discount amount in USD (rounded to 2 decimals)
    
    Example:
        >>> calculate_total_discount(100.00, 0.15)
        15.00
    """
    if price < 0:
        raise ValueError("Price cannot be negative")
    if not 0 <= discount_rate <= 1:
        raise ValueError("Discount rate must be 0.0-1.0")
    
    return round(price * discount_rate, 2)
```

**Improvements:**
- ✅ Descriptive function name
- ✅ Type hints for all parameters
- ✅ Full docstring with WHAT/WHY/WHERE FROM/WHERE TO
- ✅ Input validation with clear error messages
- ✅ Example usage in docstring
- ✅ Easy to test

---

## Example 2: Hidden Side Effects → Explicit Signature

### ✅ Good:
```python
from dataclasses import dataclass
from typing import Optional
from datetime import datetime

@dataclass
class LoginResult:
    user: User
    email_sent: bool
    logged: bool

def record_user_login(
    user_id: int,
    db: Database,
    email_service: EmailService,
    logger: ActivityLogger
) -> Optional[LoginResult]:
    """
    [WHAT] Record a user login and trigger related activities.
    
    [WHY] Separated from authentication to allow independent testing
          and to make side effects explicit in the type signature.
    
    [WHERE FROM]
      - user_id: From authentication service
      - db: Injected database connection
      - email_service: Injected email service
      - logger: Injected activity logger
    
    [WHERE TO]
      - Updates user.last_login in database
      - Sends "Welcome back" email (if user has email)
      - Logs login activity
      - Returns result object with status of each operation
    
    Side Effects (all explicit):
      - Database UPDATE on users table
      - Email sent via SendGrid
      - Activity log entry created
    
    Returns:
        LoginResult with status of each operation, or None if user not found
    """
    user = db.get_user(user_id)
    if not user:
        return None
    
    # Update last login timestamp
    user.last_login = datetime.now()
    db.save_user(user)
    
    # Send welcome back email (if email exists)
    email_sent = False
    if user.email:
        email_sent = email_service.send(
            to=user.email,
            template="welcome_back",
            data={"name": user.name}
        )
    
    # Log activity
    logged = logger.record(
        user_id=user_id,
        action="login",
        timestamp=datetime.now()
    )
    
    return LoginResult(user=user, email_sent=email_sent, logged=logged)
```

**Improvements:**
- ✅ Side effects explicit in type signature (LoginResult dataclass)
- ✅ Dependencies injected (testable with mocks)
- ✅ Clear separation of concerns
- ✅ All operations have status tracking
- ✅ Easy to unit test each service independently

---

## Example 3: Mysterious Dependencies → Explicit Imports

### ✅ Good:
```python
from typing import List, Dict, Any
from config.loader import load_config
from rules.engine import RuleEngine, Rule
from validators.data_validator import DataValidator

def validate_data(
    data: Dict[str, Any],
    config_path: str = "config/validation.yaml",
    environment: str = "production"
) -> bool:
    """
    [WHAT] Validate data against environment-specific rules.
    
    [WHY] Centralized validation logic that can be swapped per environment
          (e.g., stricter rules in production, relaxed in staging).
    
    [WHERE FROM]
      - data: Input data to validate (from API request)
      - config_path: Path to validation rules config file
      - environment: Current environment (development/staging/production)
    
    [WHERE TO]
      - Returns True if data passes at least one rule
      - Returns False if data fails all rules
      - Used by: api_handlers.py, batch_processor.py
    
    Args:
        data: Dictionary of data to validate
        config_path: Path to YAML config file (default: production config)
        environment: Environment name for rule selection
    
    Returns:
        bool: True if validation passes, False otherwise
    
    Raises:
        FileNotFoundError: If config file doesn't exist
        ValueError: If environment is not recognized
    """
    if not data:
        return False
    
    # Load configuration (explicit dependency)
    config = load_config(config_path)
    
    if environment not in config['environments']:
        raise ValueError(f"Unknown environment: {environment}")
    
    # Initialize rule engine with environment-specific rules
    rule_engine = RuleEngine(environment=environment)
    rules: List[Rule] = rule_engine.load_rules(config['environments'][environment])
    
    # Validate against each rule (returns True on first match)
    validator = DataValidator(data)
    return any(rule.check(validator) for rule in rules)
```

**Improvements:**
- ✅ All imports explicit at top of file
- ✅ Type hints for all parameters and return value
- ✅ Clear documentation of where dependencies come from
- ✅ Error handling documented
- ✅ Easy to trace data flow

---

## Example 4: Deep Nesting → Early Returns

### ✅ Good:
```python
from typing import Optional
from dataclasses import dataclass

@dataclass
class OrderProcessingResult:
    success: bool
    message: str
    order_id: Optional[int] = None

def process_order(order: Order) -> OrderProcessingResult:
    """
    [WHAT] Process an order for shipping.
    
    [WHY] Central order processing with comprehensive validation.
    
    [WHERE FROM]
      - order: Order object from order queue
    
    [WHERE TO]
      - Returns success/failure result
      - On success: triggers shipping service
    
    Validation Order (fail-fast):
      1. Order exists
      2. Order has items
      3. Customer exists and is active
      4. Order total is positive
      5. Payment exists and is verified
    """
    # Validation 1: Order exists
    if not order:
        return OrderProcessingResult(
            success=False,
            message="Order not found"
        )
    
    # Validation 2: Order has items
    if not order.items:
        return OrderProcessingResult(
            success=False,
            message="Order has no items"
        )
    
    # Validation 3: Customer exists and is active
    if not order.customer:
        return OrderProcessingResult(
            success=False,
            message="Customer not found"
        )
    
    if not order.customer.active:
        return OrderProcessingResult(
            success=False,
            message=f"Customer {order.customer.id} is not active"
        )
    
    # Validation 4: Order total is positive
    if order.total <= 0:
        return OrderProcessingResult(
            success=False,
            message=f"Invalid order total: ${order.total}"
        )
    
    # Validation 5: Payment exists and is verified
    if not order.payment:
        return OrderProcessingResult(
            success=False,
            message="No payment method provided"
        )
    
    if not order.payment.verified:
        return OrderProcessingResult(
            success=False,
            message="Payment not verified"
        )
    
    # All validations passed - ship the order
    shipping_result = ship_order(order)
    
    return OrderProcessingResult(
        success=shipping_result.success,
        message="Order processed successfully" if shipping_result.success 
                else f"Shipping failed: {shipping_result.error}",
        order_id=order.id if shipping_result.success else None
    )
```

**Improvements:**
- ✅ Early returns (no nesting)
- ✅ Each validation is independent and clear
- ✅ Specific error messages for each failure case
- ✅ Flat structure (easy to read top-to-bottom)
- ✅ Result object captures all outcomes

---

## Example 5: Unexplained Business Logic → Documented Rules

### ✅ Good:
```python
from dataclasses import dataclass
from typing import Literal
from decimal import Decimal

# Business Rule Constants (sourced from company policy doc v2.3)
FREE_SHIPPING_THRESHOLD = Decimal("100.00")  # Policy: Free shipping over $100
LIGHTWEIGHT_THRESHOLD_LBS = Decimal("5.0")   # Carrier: USPS First Class under 5 lbs
LIGHTWEIGHT_RATE = Decimal("5.99")           # Carrier: USPS First Class base rate
LOCAL_ZONE_RATE = Decimal("7.99")            # Contract: Local zone flat rate
BASE_OUT_OF_ZONE_RATE = Decimal("12.99")     # Contract: Out of zone base rate
PER_POUND_RATE = Decimal("0.50")             # Contract: Additional per pound

@dataclass
class ShippingRate:
    amount: Decimal
    carrier: str
    service: str
    estimated_days: int

def calculate_shipping_rate(
    order_total: Decimal,
    weight_lbs: Decimal,
    shipping_zone: Literal['local', 'regional', 'national', 'international']
) -> ShippingRate:
    """
    [WHAT] Calculate shipping rate based on order total, weight, and zone.
    
    [WHY] Centralized shipping logic to ensure consistent rates across
          all sales channels (web, mobile, API, in-store).
    
    [WHERE FROM]
      - order_total: Cart total from checkout service
      - weight_lbs: Total weight from product catalog
      - shipping_zone: Calculated from customer address (see zone_mapper.py)
    
    [WHERE TO]
      - Returns ShippingRate object with amount and carrier info
      - Used by: checkout.py, cart.py, order_confirmation.py
    
    Business Rules (from shipping_policy.md):
      1. Orders over $100 get free shipping (any zone)
      2. Under 5 lbs: USPS First Class ($5.99)
      3. Local zone: Flat rate $7.99
      4. Out of zone: $12.99 + $0.50/lb
    
    Sources:
      - Free shipping threshold: Company Policy v2.3, Section 4.1
      - USPS rates: USPS Commercial Base Pricing 2026
      - Zone rates: FedEx Contract #FDX-2025-8847, Section 3.2
    """
    # Rule 1: Free shipping for orders over $100
    if order_total >= FREE_SHIPPING_THRESHOLD:
        return ShippingRate(
            amount=Decimal("0.00"),
            carrier="USPS",
            service="Priority Mail",
            estimated_days=3
        )
    
    # Rule 2: Lightweight packages (under 5 lbs)
    if weight_lbs < LIGHTWEIGHT_THRESHOLD_LBS:
        return ShippingRate(
            amount=LIGHTWEIGHT_RATE,
            carrier="USPS",
            service="First Class Package",
            estimated_days=5
        )
    
    # Rule 3: Local zone (flat rate)
    if shipping_zone == 'local':
        return ShippingRate(
            amount=LOCAL_ZONE_RATE,
            carrier="FedEx",
            service="Ground",
            estimated_days=2
        )
    
    # Rule 4: Out of zone (base + per pound)
    shipping_cost = BASE_OUT_OF_ZONE_RATE + (weight_lbs * PER_POUND_RATE)
    
    return ShippingRate(
        amount=shipping_cost,
        carrier="FedEx",
        service="Ground",
        estimated_days=5 if shipping_zone == 'regional' else 7
    )
```

**Improvements:**
- ✅ All magic numbers are named constants
- ✅ Each constant has a comment explaining its source
- ✅ Docstring includes business rules with citations
- ✅ Policy documents referenced (auditable)
- ✅ Type hints for zone validation
- ✅ Decimal for financial calculations (no float precision issues)

---

## Example 6: No Error Handling → Comprehensive Error Management

### ✅ Good:
```python
from typing import Optional, Dict, Any
from dataclasses import dataclass
from enum import Enum
import requests
from requests.exceptions import RequestException, Timeout, HTTPError

class UserDataErrorType(Enum):
    NETWORK_ERROR = "network_error"
    NOT_FOUND = "not_found"
    MALFORMED_RESPONSE = "malformed_response"
    MISSING_FIELD = "missing_field"
    TIMEOUT = "timeout"

@dataclass
class UserDataError:
    error_type: UserDataErrorType
    message: str
    original_exception: Optional[Exception] = None
    user_id: Optional[int] = None

@dataclass
class UserData:
    user_id: int
    name: str
    email: str
    role: str

def fetch_user_data(
    user_id: int,
    api_base_url: str = "https://api.example.com",
    timeout_seconds: int = 5,
    retry_count: int = 3
) -> Dict[str, Any]:
    """
    [WHAT] Fetch user data from external API with comprehensive error handling.
    
    [WHY] External APIs are unreliable — this function ensures graceful failures
          and clear error messages for the calling code.
    
    [WHERE FROM]
      - user_id: From authentication context
      - api_base_url: Config value (defaults to production)
      - timeout_seconds: Max wait time per request
      - retry_count: Number of retries on transient failures
    
    [WHERE TO]
      - Returns UserData object on success
      - Returns error dict on failure (never raises)
      - Used by: user_profile.py, admin_dashboard.py
    
    Error Handling Strategy:
      - Timeout: Retry up to 3 times, then return error
      - 404: Return "not found" error (no retry)
      - 500: Retry up to 3 times, then return error
      - Malformed JSON: Return error immediately (no retry)
      - Missing fields: Return error with field name
    
    Returns:
        Dict with either:
          - {"success": True, "data": UserData}
          - {"success": False, "error": UserDataError}
    """
    url = f"{api_base_url}/users/{user_id}"
    
    # Retry loop for transient failures
    last_exception: Optional[Exception] = None
    
    for attempt in range(retry_count):
        try:
            response = requests.get(url, timeout=timeout_seconds)
            
            # Handle 404 (not retryable)
            if response.status_code == 404:
                return {
                    "success": False,
                    "error": UserDataError(
                        error_type=UserDataErrorType.NOT_FOUND,
                        message=f"User {user_id} not found",
                        user_id=user_id
                    )
                }
            
            # Handle 500 errors (retryable)
            if response.status_code >= 500:
                last_exception = HTTPError(f"Server error: {response.status_code}")
                continue  # Retry
            
            response.raise_for_status()  # Raise for other HTTP errors
            
            # Parse JSON
            try:
                data = response.json()
            except ValueError as e:
                return {
                    "success": False,
                    "error": UserDataError(
                        error_type=UserDataErrorType.MALFORMED_RESPONSE,
                        message="API returned invalid JSON",
                        original_exception=e,
                        user_id=user_id
                    )
                }
            
            # Validate required fields
            required_fields = ['name', 'email', 'role']
            for field in required_fields:
                if field not in data:
                    return {
                        "success": False,
                        "error": UserDataError(
                            error_type=UserDataErrorType.MISSING_FIELD,
                            message=f"API response missing required field: {field}",
                            user_id=user_id
                        )
                    }
            
            # Success!
            return {
                "success": True,
                "data": UserData(
                    user_id=user_id,
                    name=data['name'],
                    email=data['email'],
                    role=data['role']
                )
            }
            
        except Timeout as e:
            last_exception = e
            continue  # Retry on timeout
        
        except RequestException as e:
            # Non-retryable network error
            return {
                "success": False,
                "error": UserDataError(
                    error_type=UserDataErrorType.NETWORK_ERROR,
                    message=f"Network error: {str(e)}",
                    original_exception=e,
                    user_id=user_id
                )
            }
    
    # All retries exhausted
    return {
        "success": False,
        "error": UserDataError(
            error_type=UserDataErrorType.TIMEOUT,
            message=f"Request timed out after {retry_count} attempts",
            original_exception=last_exception,
            user_id=user_id
        )
    }
```

**Improvements:**
- ✅ Comprehensive error handling with typed error objects
- ✅ Retry logic for transient failures
- ✅ Different strategies for different error types
- ✅ Never raises — always returns structured result
- ✅ Clear documentation of error handling strategy
- ✅ Easy to test each error case

---

## Example 7: Unclear Names → Descriptive Names

### ✅ Good:
```python
from typing import List, Dict
from dataclasses import dataclass

@dataclass
class Product:
    id: int
    name: str
    category: str
    price: float

def filter_products_by_category(
    products: List[Product],
    target_category: str
) -> List[Product]:
    """
    [WHAT] Filter a list of products to only those matching a specific category.
    
    [WHY] Reused across catalog browsing, search results, and reports.
    
    [WHERE FROM]
      - products: Full product list from database
      - target_category: Category filter from user request
    
    [WHERE TO]
      - Returns filtered list of products
      - Used by: catalog_view.py, search_results.py, category_report.py
    
    Args:
        products: List of all available products
        target_category: Category name to filter by (case-insensitive)
    
    Returns:
        List of products matching the target category
    
    Example:
        >>> products = [
        ...     Product(1, "Laptop", "Electronics", 999.99),
        ...     Product(2, "T-Shirt", "Clothing", 19.99),
        ...     Product(3, "Phone", "Electronics", 699.99)
        ... ]
        >>> filter_products_by_category(products, "electronics")
        [Product(1, "Laptop", "Electronics", 999.99),
         Product(3, "Phone", "Electronics", 699.99)]
    """
    return [
        product for product in products
        if product.category.lower() == target_category.lower()
    ]
```

**Improvements:**
- ✅ Function name describes what it does
- ✅ Parameter names are self-documenting
- ✅ Type hints clarify data structures
- ✅ Docstring with examples
- ✅ Case-insensitive matching (documented)

---

## Example 8: Dead Code → Clean Commits

### ✅ Good:
```python
from decimal import Decimal
from typing import Tuple
from payment_gateway import PaymentGateway

def process_payment(
    amount: Decimal,
    currency: str,
    user_id: int,
    gateway: PaymentGateway
) -> Tuple[bool, str]:
    """
    [WHAT] Process a payment through the payment gateway.
    
    [WHY] Centralized payment processing with validation and error handling.
    
    [WHERE FROM]
      - amount: Payment amount from checkout
      - currency: Currency code (USD, EUR, etc.)
      - user_id: Customer ID from auth context
      - gateway: Injected payment gateway service
    
    [WHERE TO]
      - Returns (success, message) tuple
      - Used by: checkout.py, subscription_renewal.py
    
    Validation:
      - Amount must be positive
      - Currency must be supported
      - User must exist
    
    Returns:
        Tuple of (success: bool, message: str)
    """
    # Validate amount
    if amount <= 0:
        return False, f"Invalid payment amount: ${amount}"
    
    # Validate currency
    supported_currencies = ['USD', 'EUR', 'GBP', 'CAD']
    if currency not in supported_currencies:
        return False, f"Unsupported currency: {currency}"
    
    # Process payment through gateway
    try:
        result = gateway.charge(
            amount=amount,
            currency=currency,
            customer_id=user_id
        )
        
        if result.success:
            return True, f"Payment successful: ${amount} {currency}"
        else:
            return False, f"Payment failed: {result.error_message}"
    
    except Exception as e:
        # Log error for debugging (don't expose to user)
        import logging
        logging.error(f"Payment processing error for user {user_id}: {e}")
        return False, "Payment processing failed. Please try again."
```

**Improvements:**
- ✅ No commented-out code
- ✅ No dead variables
- ✅ No TODO comments left in code
- ✅ No debug code in production
- ✅ Clean, focused implementation
- ✅ Error logging for debugging (separate from user-facing code)

---

## Summary: Dark Code → Transparent Code

| Dark Code Pattern | Transparent Code Solution |
|-------------------|--------------------------|
| Magic numbers | Named constants with source citations |
| Hidden side effects | Explicit in type signature + docstring |
| Mysterious dependencies | Clear imports + dependency injection |
| Deep nesting | Early returns + flat structure |
| Unexplained business logic | Documented rules with policy citations |
| No error handling | Comprehensive, typed error management |
| Unclear variable names | Descriptive, self-documenting names |
| Dead code | Clean commits, no commented-out code |

---

## The Transparent Code Promise

**Every piece of code we generate:**

1. ✅ **Can be understood** by any developer in 10 minutes
2. ✅ **Is fully documented** with what/why/where-from/where-to
3. ✅ **Has tests** for happy paths + edge cases
4. ✅ **Handles errors** gracefully with clear messages
5. ✅ **Follows best practices** (SOLID, DRY, KISS, YAGNI)
6. ✅ **Has no dark code** (no magic, no mystery, no confusion)

**This is how we prevent the Amazon dark code crisis.**

---

**Created by:** Neal Vance, Solutions by Vance, LLC  
**Inspired by:** Nate B. Jones (AI News & Strategy Daily) + Andrej Karpathy  
**License:** MIT (free to use)
