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
