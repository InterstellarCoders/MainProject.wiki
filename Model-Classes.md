
# Model Classes

In a microservices architecture, ensuring consistent data handling across services is critical. One way to achieve this is by defining common model classes (also known as DTOs, or Data Transfer Objects) that standardize how data is represented and transferred between services.

This page illustrates some example model classes for the microservices in this project. These classes can be reused across all services to ensure consistency.

---

## Common Model Class Structure

For each microservice, we will have model classes that represent entities in the system. These classes can be shared via a common library or kept as part of each service, depending on the use case. Below are examples of typical model classes for user, order, and product services.

---

### **1. User Model Class**

This class represents a user entity in the system.

```java

import java.io.Serializable;
import java.util.Date;

public class User implements Serializable {
    private Long id;
    private String firstName;
    private String lastName;
    private String email;
    private String password;
    private Date dateOfBirth;

    // Constructors
    public User(Long id, String firstName, String lastName, String email, String password, Date dateOfBirth) {
        this.id = id;
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
        this.password = password;
        this.dateOfBirth = dateOfBirth;
    }

    // Getters and Setters
}
```

This class can be used by the **User Service** and any other service that needs user data (like Order Service when associating users with orders).

---

### **2. Product Model Class**

This class represents a product entity in the system.

```java

import java.io.Serializable;

public class Product implements Serializable {
    private Long id;
    private String name;
    private String description;
    private Double price;
    private Integer stockQuantity;

    // Constructors
    public Product(Long id, String name, String description, Double price, Integer stockQuantity) {
        this.id = id;
        this.name = name;
        this.description = description;
        this.price = price;
        this.stockQuantity = stockQuantity;
    }

    // Getters and Setters
}
```

This class can be used by the **Product/Inventory Service** and also referenced by other services (e.g., the **Order Service** when placing orders for products).

---

### **3. Order Model Class**

This class represents an order entity in the system.

```java

import java.io.Serializable;
import java.util.Date;
import java.util.List;

public class Order implements Serializable {
    private Long orderId;
    private Long userId;
    private List<Long> productIds;  // List of product IDs
    private Date orderDate;
    private String orderStatus;

    // Constructors
    public Order(Long orderId, Long userId, List<Long> productIds, Date orderDate, String orderStatus) {
        this.orderId = orderId;
        this.userId = userId;
        this.productIds = productIds;
        this.orderDate = orderDate;
        this.orderStatus = orderStatus;
    }

    // Getters and Setters
    
}
```

This class is used by the **Order Service**. It represents the details of an order placed by a user.

---

### **4. Payment Model Class**

This class represents a payment entity. It contains the relevant details of a payment transaction, such as the amount, the user who made the payment, and the status of the payment.

```java

import java.io.Serializable;
import java.util.Date;

public class Payment implements Serializable {
    private Long paymentId;
    private Long userId;
    private Long orderId;
    private Double amount;
    private String paymentMethod; // E.g., Credit Card, PayPal
    private String paymentStatus; // E.g., Pending, Completed, Failed
    private Date paymentDate;

    // Constructors
    public Payment(Long paymentId, Long userId, Long orderId, Double amount, String paymentMethod, String paymentStatus, Date paymentDate) {
        this.paymentId = paymentId;
        this.userId = userId;
        this.orderId = orderId;
        this.amount = amount;
        this.paymentMethod = paymentMethod;
        this.paymentStatus = paymentStatus;
        this.paymentDate = paymentDate;
    }

    // Getters and Setters
    
}
```
