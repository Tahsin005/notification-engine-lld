# Notification Engine

A robust and extensible Notification Engine implemented in C++, showcasing several Low-Level Design (LLD) patterns to manage, decorate, and deliver notifications across multiple channels.

## Features

- **Extensible Notifications**: Easily add new notification types or modify existing ones using decorators.
- **Multiple Delivery Channels**: Support for Email, SMS, and Pop-up notifications.
- **Centralized Management**: Shared `NotificationService` for dispatching notifications.
- **Real-time Updates**: Observers are notified immediately when a new notification is sent.

## Design Patterns Used

The project demonstrates the following design patterns:

### 1. Singleton Pattern
The `NotificationService` class is implemented as a Singleton to ensure there is only one instance managing notifications across the application.
- **Class**: `NotificationService`

### 2. Decorator Pattern
Used to dynamically add responsibilities (like timestamps and signatures) to notifications without modifying the base class.
- **Classes**: `TimestampDecorator`, `SignatureDecorator`

### 3. Observer Pattern
The system uses the Observer pattern to notify various components (like the `Logger` and `NotificationEngine`) when a new notification is generated.
- **Interfaces**: `IObserver`, `IObservable`
- **Concrete Classes**: `NotificationObservable`, `Logger`, `NotificationEngine`

### 4. Strategy Pattern
The `NotificationEngine` uses the Strategy pattern to decouple the notification delivery logic from the engine itself, allowing for different delivery methods (Email, SMS, Pop-up).
- **Interface**: `INotificationStrategy`
- **Strategies**: `EmailStrategy`, `SMSStrategy`, `PopUpStrategy`

## Architecture

The system's architecture is visualized in the Class Diagram below:

![Class Diagram](UML.png)

## Getting Started

### Prerequisites
- C++ Compiler (e.g., g++)

### Compilation
```bash
g++ NotificationSystem.cpp -o NotificationSystem
```

### Running the Engine
```bash
./NotificationSystem
```

## Example Output

When you run the system, you will see output similar to this:

```text
Logging New Notification : 
[2025-01-04 14:22:00] Your order has been shipped!
-- Customer Care

Sending email Notification to: random.person@gmail.com
[2025-01-04 14:22:00] Your order has been shipped!
-- Customer Care

Sending SMS Notification to: +91 9876543210
[2025-01-04 14:22:00] Your order has been shipped!
-- Customer Care

Sending Popup Notification: 
[2025-01-04 14:22:00] Your order has been shipped!
-- Customer Care
```
