# SOLID Principles
## S — Single Responsibility Principle (SRP)

> **A class/module should have only one responsibility.**

### ❌ Bad Example

```go
type UserService struct{}

func (UserService) CreateUser() {}
func (UserService) SendEmail()  {}
func (UserService) GenerateReport() {}
```

`UserService` has **3 responsibilities**:

* User creation
* Email sending
* Report generation

### ✅ Good Example

```go
type UserService struct{}
func (UserService) CreateUser() {}

type EmailService struct{}
func (EmailService) SendEmail() {}

type ReportService struct{}
func (ReportService) GenerateReport() {}
```

Each service has **one responsibility**.

### 🧠 Remember

**SRP = One responsibility → One reason to change**

# O — Open/Closed Principle (OCP)

> **A class/module should be open for extension but closed for modification.**

### Simple Meaning

**Add new behavior without changing existing code.**

### ❌ Bad Example

```go
func Pay(method string) {
	if method == "card" {
		// Card payment
	} else if method == "upi" {
		// UPI payment
	}
}
```

Adding a new payment method means **modifying existing code**.

### ✅ Good Example

```go
type Payment interface {
	Pay()
}

type Card struct{}

func (Card) Pay() {}

type UPI struct{}

func (UPI) Pay() {}
```

Now we can add:

```go
type PayPal struct{}

func (PayPal) Pay() {}
```

without changing the existing `Payment` implementations.

### 🧠 Remember

> **Add new behavior → Extend the code, don't modify existing code.**

# L — Liskov Substitution Principle (LSP)

> **A child type should be usable wherever its parent type is expected.**

### Simple Meaning

**Replacing the parent with the child should not break the code.**

### ❌ Bad Example

```go
type Bird interface {
	Fly()
}

type Penguin struct{}

func (Penguin) Fly() {
	panic("Penguin can't fly")
}
```

`Penguin` cannot properly behave like a `Bird` that can fly.

### ✅ Good Example

```go
type Bird interface {
	Eat()
}

type FlyingBird interface {
	Bird
	Fly()
}

type Penguin struct{}

func (Penguin) Eat() {}
```

Now `Penguin` doesn't need to implement `Fly()`.

### 🧠 Remember

> **Child should behave like its parent without breaking the code.**

# I — Interface Segregation Principle (ISP)

Segregate = Separate.

> **A class should not be forced to implement methods it doesn't need.**

### Simple Meaning

**Prefer small, focused interfaces.**

### ❌ Bad Example

```go
type Worker interface {
	Work()
	Eat()
	Sleep()
}
```

A `Robot` only needs `Work()`, but is forced to implement `Eat()` and `Sleep()`.

### ✅ Good Example

```go
type Worker interface {
	Work()
}

type Eater interface {
	Eat()
}

type Sleeper interface {
	Sleep()
}
```

Now each type implements only the interfaces it needs.

### 🧠 Remember

> **Don't force a type to depend on methods it doesn't use.**

# D — Dependency Inversion Principle (DIP)

> **High-level code should depend on abstractions, not concrete implementations.**

### ❌ Bad Example

```go
type EmailService struct{}

func (EmailService) Send(message string) {}

type UserService struct {
	email EmailService
}
```

`UserService` directly depends on `EmailService`.

If we want to use SMS, we need to change `UserService`.

### ✅ Good Example

```go
type Notifier interface {
	Send(message string)
}

type Email struct{}

func (Email) Send(message string) {}

type SMS struct{}

func (SMS) Send(message string) {}

type UserService struct {
	notifier Notifier
}
```

Now `UserService` depends on the **`Notifier` interface**, not `Email` or `SMS`.

```go
userService := UserService{
	notifier: Email{},
}
```

or:

```go
userService := UserService{
	notifier: SMS{},
}
```

### 🧠 Remember

> **High-level code → Interface ← Low-level implementation**

**DIP = Depend on abstractions, not concrete implementations.**

> **P.S. I found this [link](https://medium.com/backticks-tildes/the-s-o-l-i-d-principles-in-pictures-b34ce2f1e898) way better to understand SOLID through diagrams.**

