
## 🔹 Encapsulation vs Abstraction
- **Encapsulation** → Hide **data** (fields) using access specifiers.  
  - Provides controlled access with getters/setters.  
  - Example:  
    ```java
    class BankAccount {
        private double balance;
        public void deposit(double amt) {
            if (amt > 0) balance += amt;
        }
        public double getBalance() { return balance; }
    }
    ```

- **Abstraction** → Hide **implementation details**, expose only what matters.  
  - Achieved using **interfaces** / **abstract classes**.  
  - Example:  
    ```java
    interface Payment { void pay(double amount); }
    ```

---

## 🔹 Abstract Classes
- Cannot be instantiated (abstract methods not implemented).  
- Can have:
  - **Fields** (state)
  - **Constructors** (for shared initialization)
  - **Abstract methods** (must be implemented by subclass)
  - **Concrete methods** (shared reusable code)
- Example:
  ```java
  abstract class Vehicle {
      int speed;
      void accelerate() { speed += 10; }
      abstract void start();
  }

## Interfaces
Define contracts (only what to do).
- Fields → always \`public static final\` (constants)
- If a class doesn't implement all methods → it must be \`abstract\`
- Supports multiple inheritance of type

**Example:**
\`\`\`java
interface Flyable {
    void fly();
    default void glide() { System.out.println("Gliding..."); }
}
\`\`\`

## 🔹 IS-A vs HAS-A
- **IS-A** → Inheritance  
  \`class Dog extends Animal {}\` // Dog IS-A Animal

- **HAS-A** → Association (one class contains another)  
  \`class Car { Engine engine; }\` // Car HAS-A Engine

## 🔹 Aggregation vs Composition
- **Aggregation** (weak HAS-A) → Independent life cycle  
  *Example: Student–Department*  
  Department exists even if Student is deleted.

- **Composition** (strong HAS-A) → Dependent life cycle  
  *Example: Person–Heart*  
  Heart dies when Person dies.

## 🔹 Abstraction + Polymorphism
- Polymorphism → one interface, many implementations
- Abstraction hides how, polymorphism lets us switch which implementation

**Example:**
\`\`\`java
Payment p = new CreditCardPayment();
p.pay(100);  // Could switch to PayPalPayment without changing client code
\`\`\`

## 🔹 Why Abstraction Improves Code
- Flexibility → Change implementation, client code stays the same
- Safety → Clients can't misuse hidden details
- Maintainability → Depend on contracts, not implementations

## 🔹 Best Practices
- Use abstract classes when you need shared state + partial implementation
- Use interfaces when defining roles/capabilities across unrelated classes
- Keep interfaces small & focused (Interface Segregation Principle)
- Don't over-abstract → too many layers confuse more than they help

## 🔹 Real-World Use Cases
- DAO Layer → Interfaces hide DB logic (UserDAO → MySQLUserDAO / MongoUserDAO)
- API Design → Service contracts expose methods, hide logic
- Frameworks → Spring, Hibernate use interfaces extensively
- Plugins/Strategies → Payment gateways, logging frameworks

## ✅ In short:
- Encapsulation → hide data safely
- Abstraction → hide implementation details, show only essentials
- Abstract class = shared state + behavior
- Interface = shared behavior contract
- Together → flexible, safe, clean, maintainable design`;


## 🔑 Core Questions to Ask Yourself

What problem does abstraction solve?
→ Why do we even need to hide implementation details in the first place?

How is abstraction different from encapsulation?
→ Both "hide things," but what exactly is hidden in each case?

What are the tools Java gives me to achieve abstraction?

Abstract classes

Interfaces

When should I use an abstract class vs an interface?

Multiple inheritance limitations?

Default methods in interfaces (Java 8+)?

State vs. behavior?

How does abstraction improve flexibility and maintainability of code?
→ If I change the implementation, how does abstraction protect client code?

How much abstraction is too much?
→ Can I make my design too abstract to the point where it’s confusing?

### 🛠 Practical Java-Specific Questions

Can I create an object of an abstract class? Why not?

Can an abstract class have a constructor? (Yes, but why?)

Can abstract classes have fields and non-abstract methods?

Can an interface have fields? If yes, what kind of fields?

What happens if a class doesn’t implement all abstract methods of an interface?

Can an abstract class implement an interface without defining its methods?

How does abstraction play a role in polymorphism?
→ e.g., using an interface reference but plugging in different concrete classes.

In real-world projects, where do we use abstraction the most?
→ Examples: DAO layer, API design, service contracts, etc.

### ⚡ Deeper Thinking Questions

How does abstraction support SOLID principles (esp. Dependency Inversion)?

How does abstraction help in testability (e.g., mocking interfaces)?

What happens at runtime when you call a method via an interface reference?

Can abstraction lead to performance overhead (like indirection)?

How does abstraction relate to design patterns (e.g., Strategy, Factory, Adapter)?

