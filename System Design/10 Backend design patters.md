# 1

## 1. Repository Pattern

What it solves: Separates database operations from business logic and API controllers.

Key takeaway: Makes code easier to test using mocks and allows you to swap underlying databases (e.g., MySQL to PostgreSQL) without rewriting core business logic.

Simple Example: Instead of writing SELECT * FROM users WHERE id = ? inside your API route handler, you call userRepository.findById(id). If you later migrate from PostgreSQL to MongoDB, you only update the UserRepository class while leaving your API and business logic untouched.

## 2. Factory Pattern

What it solves: Centralizes object creation when an application has multiple implementations of the same feature.

Key takeaway: Keeps the rest of the codebase independent of specific implementations, making it easier to add new providers later.

Simple Example: A PaymentFactory.create(provider) method returns a StripeProcessor when given "stripe" or a PayPalProcessor when given "paypal". Your checkout service simply calls .processPayment() without needing to know how each provider is instantiated.

## 3. Singleton Pattern

What it solves: Ensures only one consistent instance of a shared resource exists throughout the application's lifecycle.

Key takeaway: Avoid overusing it like global variables, which creates hidden dependencies; rely on modern Dependency Injection frameworks to manage lifecycles when possible.

Simple Example: An AppConfig or DatabaseConnectionPool class that loads environment settings once when the server boots up and shares that exact same instance across all incoming HTTP requests instead of re-reading files or opening new pools on every call.

### Without the Strategy Pattern
Without the Strategy Pattern, all discount calculations live inside a single method using growing if-else chains. Every time a new customer tier or promotional rule is introduced, you have to modify and re-test this existing class—violating the Open/Closed Principle.

#### Java

```
public class CheckoutService {

    public double calculateFinalPrice(String customerType, double amount) {
        if ("REGULAR".equalsIgnoreCase(customerType)) {
            return amount;
        } else if ("PREMIUM".equalsIgnoreCase(customerType)) {
            return amount * 0.80; // 20% discount
        } else if ("STUDENT".equalsIgnoreCase(customerType)) {
            return amount * 0.85; // 15% discount
        } else if ("FESTIVAL".equalsIgnoreCase(customerType)) {
            return amount > 100 ? amount - 30 : amount; // Flat $30 off over $100
        }
        throw new IllegalArgumentException("Unknown customer type: " + customerType);
    }
}
```

### With the Strategy Pattern
With the Strategy Pattern, each pricing rule is isolated into its own class implementing a common DiscountStrategy interface. CheckoutService delegates the calculation without knowing the internal logic, allowing you to add new discount rules simply by creating new classes.

1. Define the Strategy Interface
Java
```
public interface DiscountStrategy {
    double applyDiscount(double amount);
}
```

2. Implement Concrete Strategies
Java
```
public class RegularDiscount implements DiscountStrategy {
    @Override
    public double applyDiscount(double amount) {
        return amount;
    }
}

public class PremiumDiscount implements DiscountStrategy {
    @Override
    public double applyDiscount(double amount) {
        return amount * 0.80; // 20% discount
    }
}

public class StudentDiscount implements DiscountStrategy {
    @Override
    public double applyDiscount(double amount) {
        return amount * 0.85; // 15% discount
    }
}

public class FestivalDiscount implements DiscountStrategy {
    @Override
    public double applyDiscount(double amount) {
        return amount > 100 ? amount - 30 : amount;
    }
}
```

### 3. Use the Strategy in the Context Class
Java
```
public class CheckoutService {

    public double calculateFinalPrice(DiscountStrategy strategy, double amount) {
        return strategy.applyDiscount(amount);
    }

    public static void main(String[] args) {
        CheckoutService checkout = new CheckoutService();

        System.out.println("Premium Price: $" + checkout.calculateFinalPrice(new PremiumDiscount(), 200.0));
        System.out.println("Festival Price: $" + checkout.calculateFinalPrice(new FestivalDiscount(), 200.0));
    }
}

```

## 4. Strategy Pattern

What it solves: Replaces complex, sprawling if-else chains by moving interchangeable algorithms or business rules into separate, selectable classes.

Key takeaway: Lets you introduce new business rules without modifying existing ones.

Simple Example: An e-commerce checkout calculates shipping fees by dynamically injecting a StandardShipping, ExpressShipping, or FreeMemberShipping strategy class into the cart calculator at runtime rather than running a giant if (tier === 'VIP') ... else if ... block.

## 5. Observer Pattern

What it solves: Decouples components using an event-driven approach where a publisher emits an event and independent subscribers react to it separately.

Key takeaway: Aligns closely with message brokers and event systems like Kafka, RabbitMQ, AWS SNS, and Google Pub/Sub.

Simple Example: When a customer buys an item, the OrderService publishes an OrderPlaced event. The InventoryService listens to deduct stock, the EmailService sends a receipt, and the LoyaltyService adds reward points—all without OrderService calling them directly.

### Without the Observer Pattern
```
public class OrderService {
    private final InventoryService inventoryService = new InventoryService();
    private final EmailService emailService = new EmailService();
    private final LoyaltyService loyaltyService = new LoyaltyService();

    public void placeOrder(String orderId, String customerEmail, double amount) {
        System.out.println("Order placed: " + orderId);

        // Tightly coupled calls to every downstream service
        inventoryService.reserveItems(orderId);
        emailService.sendConfirmation(customerEmail, orderId);
        loyaltyService.addPoints(customerEmail, amount);
    }
}
```
### With the Observer Pattern
```
public record OrderPlacedEvent(String orderId, String customerEmail, double amount) {}

public interface OrderObserver {
    void onOrderPlaced(OrderPlacedEvent event);
}

public class InventoryObserver implements OrderObserver {
    @Override
    public void onOrderPlaced(OrderPlacedEvent event) {
        System.out.println("[Inventory] Reserving stock for order: " + event.orderId());
    }
}

public class EmailObserver implements OrderObserver {
    @Override
    public void onOrderPlaced(OrderPlacedEvent event) {
        System.out.println("[Email] Sending confirmation to: " + event.customerEmail());
    }
}

public class LoyaltyObserver implements OrderObserver {
    @Override
    public void onOrderPlaced(OrderPlacedEvent event) {
        System.out.println("[Loyalty] Crediting points for $" + event.amount());
    }
}
import java.util.ArrayList;
import java.util.List;

public class OrderService {
    private final List<OrderObserver> observers = new ArrayList<>();

    public void subscribe(OrderObserver observer) {
        observers.add(observer);
    }

    public void unsubscribe(OrderObserver observer) {
        observers.remove(observer);
    }

    public void placeOrder(String orderId, String customerEmail, double amount) {
        System.out.println("Order placed: " + orderId);
        OrderPlacedEvent event = new OrderPlacedEvent(orderId, customerEmail, amount);

        // Notify all subscribers without knowing what they do
        for (OrderObserver observer : observers) {
            observer.onOßrderPlaced(event);
        }
    }

    public static void main(String[] args) {
        OrderService orderService = new OrderService();

        // Register independent listeners
        orderService.subscribe(new InventoryObserver());
        orderService.subscribe(new EmailObserver());
        orderService.subscribe(new LoyaltyObserver());

        orderService.placeOrder("ORD-101", "alex@example.com", 149.99);
    }
}
```
## 6. Builder Pattern

What it solves: Simplifies constructing complex objects with many optional parameters step-by-step instead of passing 10+ arguments into a single constructor.

Key takeaway: Improves readability and prevents parameter-order mistakes.

Simple Example: Constructing a custom SQL query or HTTP client fluently:

const query = new QueryBuilder()
  .select("id", "email")
  .from("users")
  .where("active = true")
  .limit(10)
  .build();


## 7. Adapter Pattern

What it solves: Acts as a translation layer between your application and external APIs or legacy systems that use different data formats.

Key takeaway: Isolates external API changes to the adapter layer rather than forcing updates across your entire codebase.

Simple Example: A legacy weather API returns XML with temp_fahrenheit, while your app expects JSON with temperatureCelsius. A WeatherAdapter fetches the XML, parses it, converts the temperature, and returns a clean { temperatureCelsius: 22 } object to your app.

```
// ============================================================================
// 1. EXTERNAL / LEGACY THIRD-PARTY SYSTEM (Incompatible Interface)
// ============================================================================
class LegacyXmlPaymentGateway {
    // Expects XML string and cents (integer) instead of JSON/Object and dollars (double)
    public String executeXmlTransaction(String xmlPayload) {
        System.out.println("[LegacyGateway] Processing XML: " + xmlPayload);
        return "<response><status>SUCCESS</status></response>";
    }
}

// ============================================================================
// 2. WITHOUT THE ADAPTER PATTERN
// ============================================================================
class CheckoutServiceWithoutAdapter {
    private final LegacyXmlPaymentGateway legacyGateway = new LegacyXmlPaymentGateway();

    public void processOrder(String customerId, double amountInDollars) {
        // Problem: Business logic is polluted with third-party data formatting & conversion.
        // If you switch gateways or XML format changes, every service like this must be updated.
        int amountInCents = (int) (amountInDollars * 100);
        String xmlPayload = "<payment><cust_id>" + customerId + "</cust_id><cents>" + amountInCents + "</cents></payment>";

        String xmlResponse = legacyGateway.executeXmlTransaction(xmlPayload);
        boolean success = xmlResponse.contains("<status>SUCCESS</status>");

        System.out.println("[Without Adapter] Payment completed: " + success);
    }
}

// ============================================================================
// 3. WITH THE ADAPTER PATTERN
// ============================================================================

// --- Target Interface (What our application expects) ---
interface PaymentProcessor {
    boolean pay(String customerId, double amountInDollars);
}

// --- Adapter (Translates our interface to the third-party interface) ---
class LegacyGatewayAdapter implements PaymentProcessor {
    private final LegacyXmlPaymentGateway legacyGateway;

    public LegacyGatewayAdapter(LegacyXmlPaymentGateway legacyGateway) {
        this.legacyGateway = legacyGateway;
    }

    @Override
    public boolean pay(String customerId, double amountInDollars) {
        // All format translation (dollars -> cents, fields -> XML) is isolated here
        int amountInCents = (int) (amountInDollars * 100);
        String xmlPayload = "<payment><cust_id>" + customerId + "</cust_id><cents>" + amountInCents + "</cents></payment>";

        String xmlResponse = legacyGateway.executeXmlTransaction(xmlPayload);
        return xmlResponse.contains("<status>SUCCESS</status>");
    }
}

// --- Clean Application Service (Depends only on our standard interface) ---
class CheckoutServiceWithAdapter {
    private final PaymentProcessor paymentProcessor;

    public CheckoutServiceWithAdapter(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }

    public void processOrder(String customerId, double amountInDollars) {
        // Clean call: completely unaware of XML or legacy formatting
        boolean success = paymentProcessor.pay(customerId, amountInDollars);
        System.out.println("[With Adapter] Payment completed: " + success);
    }
}

// ============================================================================
// 4. MAIN EXECUTION
// ============================================================================
public class AdapterPatternDemo {
    public static void main(String[] args) {
        // Without Adapter
        CheckoutServiceWithoutAdapter oldCheckout = new CheckoutServiceWithoutAdapter();
        oldCheckout.processOrder("CUST-42", 99.50);

        System.out.println("--------------------------------------------------");

        // With Adapter
        LegacyXmlPaymentGateway legacyGateway = new LegacyXmlPaymentGateway();
        PaymentProcessor adapter = new LegacyGatewayAdapter(legacyGateway);
        CheckoutServiceWithAdapter cleanCheckout = new CheckoutServiceWithAdapter(adapter);
        cleanCheckout.processOrder("CUST-42", 99.50);
    }
}

```

## 8. Decorator Pattern

What it solves: Dynamically wraps existing services with additional behaviors—such as caching, logging, metrics, or authorization—without altering the core service implementation.

Key takeaway: Functions similarly to middleware in backend frameworks, keeping core classes focused on their primary responsibility.

Simple Example: You have a UserService that fetches user data from a database. You wrap it in a CachedUserService decorator that checks Redis first—if found, it returns the cached user; if not, it delegates to the underlying UserService and caches the result.

```

```
## 9. CQRS (Command Query Responsibility Segregation)

What it solves: Separates data modification operations (Commands) from data retrieval operations (Queries) so read-heavy and write-heavy workloads can be scaled and optimized independently.

Key takeaway: Ideal for high-traffic systems with asymmetrical read/write loads, though unnecessary for simple CRUD apps.

Simple Example: In a social media app, creating a post (CreatePostCommand) writes normalized data to a primary PostgreSQL database, while loading a user's timeline (GetFeedQuery) reads pre-computed, denormalized JSON documents from a fast Redis or Elasticsearch read replica.

## 10. Circuit Breaker Pattern

What it solves: Protects distributed systems from cascading failures by temporarily halting requests to an unresponsive external service and returning a fallback response instead of waiting on timeouts.

Key takeaway: Periodically tests if the failing service has recovered before resuming normal traffic (commonly implemented via Resilience4j, Polly, or Istio).

Simple Example: If an external flight-pricing API fails 5 times in a row, the circuit breaker "trips" open for 30 seconds and immediately returns cached estimates to users instead of hanging threads. After 30 seconds, it allows one test request through to see if the external API has recovered.