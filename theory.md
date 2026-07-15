![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)

```
Single Responsibility Principle (SRP)
The Core Idea: A class should have one, and only one, reason to change.

What it means: A single class or module should only have one specific job or responsibility. If a class is handling database connections, error logging, and user interface updates all at once, it becomes fragile and highly coupled. By keeping classes focused on a single task, your code becomes easier to test, debug, and reuse.
Open/Closed Principle (OCP)
The Core Idea: Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.

What it means: You should be able to add new functionality to your software without having to rewrite or alter existing, tested code

Dependency Inversion Principle (DIP)
The Core Idea: High-level modules should not depend on low-level modules; both should depend on abstractions.

What it means: Instead of complex, high-level parts of your application relying directly on simple, concrete utility classes (like a specific MySQL database connection), both should rely on a shared interface.This decouples your code, meaning you can swap out the underlying database for a different one later without having to rewrite all of your high-level business logic.

1. High-Level vs. Low-Level Parts
Think of your software like a restaurant:

High-Level Modules (The "What"): These are the core business logic or the main purpose of your application. They dictate what the system should do. They are closer to the user's needs.

Restaurant analogy: The Head Chef or the Manager. They care about fulfilling an order, managing the menu, and making sure the customer gets fed.

Low-Level Modules (The "How"): These are the specific, concrete utility classes or tools that perform detailed, mechanical tasks. They dictate how things are executed technically.

Restaurant analogy: The specific brand of oven, a particular blender, or a specific delivery service.

In code, a High-Level part might be a PaymentProcessor or a UserManager. A Low-Level part is the specific code that talks to a MySQLDatabase or sends an email via SendGridEmailService.


example
2. The Concept with an Example
Let's look at how code is built with and without Dependency Inversion.

The Bad Way (High-level depends directly on Low-level)
Imagine a NotificationManager (High-level) that directly creates and uses a SmsService (Low-level).

[ NotificationManager (High-Level) ] ───> tightly coupled to ───> [ SmsService (Low-Level) ]
If the NotificationManager explicitly instantiates new SmsService(), it is completely trapped. It cannot send emails or WhatsApp messages without you going inside and rewriting its internal code.

The DIP Way (Both depend on an Abstraction)
Instead of the high-level class depending on the low-level class, we introduce an Interface (the abstraction) between them.

[ NotificationManager (High-Level) ] ───> [ INotificationProvider (Interface) ] <─── [ SmsService (Low-Level) ]
                                                                                <─── [ EmailService (Low-Level)


                                                                                3. What Happens If We Don't Do This? (The "Errors")
If you don't follow DIP, you won't usually get a traditional compiler "error" or a crash immediately. Instead, you get architectural errors (often called "code smells") that make your life miserable as the project grows:

The "Rigidity" Trap: If you decide to switch your database from MySQL to MongoDB, or your payment gateway from Stripe to PayPal, you can't just change one file. Because your high-level business logic is glued directly to MySQL/Stripe, you have to open up and rewrite your core business classes. This heavily increases the risk of introducing bugs into code that used to work perfectly.

The Testing Nightmare: It becomes incredibly difficult to write Unit Tests. If your UserManager class is tightly glued to a real MySQLDatabase class, you cannot test the user logic without connecting to a live, physical database. With DIP, you can easily pass a fake "MockDatabase" interface into the class for instant, isolated testing.


Node js example
// 1. The Abstraction (The Interface)
// Both high-level and low-level modules will depend on this.
interface INotificationProvider {
    send(message: string): void;
}

// 2. Low-Level Module A (Concrete implementation)
class EmailService implements INotificationProvider {
    send(message: string): void {
        console.log(`Sending Email: ${message}`);
        // Complex email logic goes here
    }
}

// 3. Low-Level Module B (Concrete implementation)
class SmsService implements INotificationProvider {
    send(message: string): void {
        console.log(`Sending SMS text: ${message}`);
        // Complex SMS logic goes here
    }
}

// 4. High-Level Module
// It ONLY knows about the INotificationProvider interface. 
// It has no idea if it's using Email or SMS.
class NotificationManager {
    private provider: INotificationProvider;

    // We "inject" the dependency through the constructor
    constructor(provider: INotificationProvider) {
        this.provider = provider;
    }

    sendNotification(message: string): void {
        // Business logic here...
        this.provider.send(message);
    }
}

// --- Usage ---

// We can easily swap the underlying service without touching NotificationManager!
const emailService = new EmailService();
const myAppEmail = new NotificationManager(emailService);
myAppEmail.sendNotification("Hello via Email!");

const smsService = new SmsService();
const myAppSms = new NotificationManager(smsService);
myAppSms.sendNotification("Hello via SMS!");


// same go example
package main

import "fmt"

// 1. The Abstraction (The Interface)
// High-level modules will require this, low-level modules will satisfy it.
type NotificationProvider interface {
	Send(message string) error
}

// 2. Low-Level Module A
type EmailService struct{}

// EmailService implicitly implements NotificationProvider by having a Send method
func (e *EmailService) Send(message string) error {
	fmt.Printf("Sending Email: %s\n", message)
	return nil
}

// 3. Low-Level Module B
type SmsService struct{}

// SmsService implicitly implements NotificationProvider
func (s *SmsService) Send(message string) error {
	fmt.Printf("Sending SMS text: %s\n", message)
	return nil
}

// 4. High-Level Module
// It depends purely on the interface, not a concrete struct.
type NotificationManager struct {
	provider NotificationProvider
}

// Constructor function that injects the dependency
func NewNotificationManager(p NotificationProvider) *NotificationManager {
	return &NotificationManager{
		provider: p,
	}
}

func (nm *NotificationManager) SendNotification(message string) error {
	// Business logic here...
	return nm.provider.Send(message)
}

// --- Usage ---
func main() {
	// We instantiate our low-level services
	emailSvc := &EmailService{}
	smsSvc := &SmsService{}

	// We pass the low-level service into the high-level manager
	appWithEmail := NewNotificationManager(emailSvc)
	appWithEmail.SendNotification("Hello via Email!")

	// Swapping to SMS requires zero changes to NotificationManager
	appWithSms := NewNotificationManager(smsSvc)
	appWithSms.SendNotification("Hello via SMS!")
}


```
![alt text](image-3.png)
![alt text](image-4.png)

## what is use of static
```
In languages like TypeScript or Java, yes, one of the main reasons people use static variables is to ensure there is only one copy in memory that everything points to. If you change a static variable in one place, it changes everywhere.

In Go, because we don't have classes, we achieve this "point to the exact same copy" behavior using Pointers (*).

Look at the difference in how they ensure a single shared instance:

In TypeScript (Static/Singleton)
TypeScript
class DatabaseConnection {
    // Only one copy of this array will ever exist in memory
    private static connectionPool: string[] = []; 
}
In Go (Pointers)
Instead of making the data static, you create a regular struct instance, and then you pass a pointer to that instance to every service that needs it.

Go
// 1. You create ONE instance of your Redis client in main()
redisClient := redis.NewClient(...)

// 2. You pass a POINTER (&) of that exact same client to your Repositories
repoA := NewLimiterRepo(redisClient)
repoB := NewUserRepo(redisClient)
Because both repoA and repoB hold a pointer (*redis.Client), they are both looking at the exact same copy in memory. If the connection drops or updates, both repositories see the change instantly.





```
## should we use static in database connection?
![alt text](image-5.png)
```
No, you should not use traditional static classes/methods for database connections." I

// 1. Define an interface so business logic is decoupled
interface IDatabase {
    query(sql: string): Promise<any>;
}

// 2. Implement the concrete class as a regular instance
class PostgresDatabase implements IDatabase {
    private pool: any; // Holds the actual connection
    
    async query(sql: string) { return this.pool.query(sql); }
}

// 3. Inject it via the constructor
class OrderProcessor {
    private db: IDatabase;
    constructor(db: IDatabase) { this.db = db; }
}

The wrong way

class StaticDatabase {
    // There is only ONE copy of this variable in the entire running app
    private static connectionString: string;

    static setConnection(url: string) {
        this.connectionString = url;
    }

    static query(sql: string) {
        console.log(`Executing query on: ${this.connectionString}`);
    }
}

// 1. App starts up and sets up US database
StaticDatabase.setConnection("mongodb://usa-server:27017");

// 2. A split second later, the app initializes the EU database
StaticDatabase.setConnection("mongodb://europe-server:27017"); 

// 3. A US user tries to fetch their profile:
StaticDatabase.query("SELECT * FROM users WHERE id = 'US_USER_123'");
// OUTPUT: Executing query on: mongodb://europe-server:27017 
// ❌ CRASH or DATA LEAK! The US user is querying the European server!

The Correct Way (Using Injected Instances)
By removing static, we can create as many unique database instances as we want and pass them exactly where they need to go.

TypeScript
class DatabaseInstance {
    private connectionString: string;

    constructor(url: string) {
        this.connectionString = url; // Saved uniquely inside THIS object instance
    }

    query(sql: string) {
        console.log(`Executing query on: ${this.connectionString}`);
    }
}

// 1. Create two completely independent database tools
const usDB = new DatabaseInstance("mongodb://usa-server:27017");
const euDB = new DatabaseInstance("mongodb://europe-server:27017");

// 2. Run queries safely at the exact same time
usDB.query("SELECT * FROM users"); // Output: Executing query on: usa-server
euDB.query("SELECT * FROM users"); // Output: Executing query on: europe-server


```