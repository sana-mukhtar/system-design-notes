# OOP in Go — Quick Interview Revision

> Go is **not a traditional OOP language** like Java/C++.
> It has no classes or traditional inheritance, but supports OOP ideas using **structs, methods, interfaces, and composition**.

---

## 1. OOP 4 Pillars

| Concept       | Simple Meaning                     | Go                  |
| ------------- | ---------------------------------- | ------------------- |
| Encapsulation | Protect data                       | Exported/unexported |
| Abstraction   | Hide implementation                | Interfaces          |
| Inheritance   | Reuse parent behavior              | ❌ Not traditional   |
| Polymorphism  | Same interface, different behavior | Interfaces          |

---

## 2. Struct = Class-like Type

Go has no classes. Use structs.

```go
type User struct {
	Name string
	Age  int
}
```

Object:

```go
user := User{Name: "John", Age: 25}
```

---

## 3. Methods

Method = function attached to a type.

```go
func (u User) SayHello() {
	fmt.Println("Hello", u.Name)
}
```

Call:

```go
user.SayHello()
```

### Receiver

```go
func (u User) Method()   // value receiver
func (u *User) Method()  // pointer receiver
```

**Value:** works on copy
**Pointer:** can modify original

---

# 4. Encapsulation

**Meaning:** Protect data and control how it is accessed.

Go uses capitalization:

```go
type User struct {
	Name string // exported
	age  int    // unexported
}
```

```text
Uppercase → exported
lowercase → unexported
```

No `public/private/protected` keywords.

Go usually use methods to control access:

```go
type BankAccount struct {
	balance int
}

func (b *BankAccount) Deposit(amount int) {
	if amount > 0 {
		b.balance += amount
	}
}

func (b BankAccount) Balance() int {
	return b.balance
}
```

### Remember

```text
Encapsulation → Protect data
```

---

# 5. Abstraction

**Meaning:** Hide implementation details and expose only what is needed.

Interfaces are commonly used.

```go
type Payment interface {
	Pay(amount int)
}
```

Implementation:

```go
type CardPayment struct{}

func (c CardPayment) Pay(amount int) {
	fmt.Println("Paid by card")
}
```

User only needs:

```go
payment.Pay(100)
```

### Encapsulation vs Abstraction

| Encapsulation | Abstraction |
|---|---|
| Protects data | Hides implementation complexity |
| Controls access to data | Controls what functionality is exposed |
| Focuses mainly on **data** | Focuses mainly on **behavior** |
| Prevents unwanted/invalid changes | Hides unnecessary details |
| Go: unexported fields + methods | Go: interfaces |
| Example: hiding `balance` | Example: exposing `Pay()` without its internal logic |

### Simple Real-World Example

Think about an **ATM**:

**Encapsulation:**

- Your bank balance is protected.
- You cannot directly change your balance.
- You use operations like deposit and withdraw.

**Abstraction:**

- You select **Withdraw ₹500**.
- You don't need to know how the bank verifies your account, checks the balance, or processes the transaction.

---

# 6. Interface

An interface defines behavior.

```go
type Animal interface {
	Speak()
}
```

A type automatically implements an interface if it has the required methods.

```go
type Dog struct{}

func (d Dog) Speak() {
	fmt.Println("Bark")
}
```

No `implements` keyword in Go.

### Important

```text
Interface → What
Struct    → Data + implementation
```

---

# 7. Polymorphism

**Meaning:** Same interface, different behavior.

```go
type Animal interface {
	Speak()
}

type Dog struct{}

func (d Dog) Speak() {
	fmt.Println("Bark")
}

type Cat struct{}

func (c Cat) Speak() {
	fmt.Println("Meow")
}

func MakeSound(a Animal) {
	a.Speak()
}
```

```go
MakeSound(Dog{})
MakeSound(Cat{})
```

Output:

```text
Bark
Meow
```

### Remember

```text
Go achieves polymorphism mainly through interfaces.
```

---

## 8. Inheritance

Inheritance means a child type gets properties and behavior from a parent type. It represents an **IS-A** relationship.

**Examples:**
* Dog IS-A Animal
* Car IS-A Vehicle
* Manager IS-A Employee

Traditional OOP languages support structures like:
`Animal` $\rightarrow$ `Dog`

The child can reuse behavior from the parent.

### Inheritance in Go
Go does not support traditional class inheritance. There is no `class Dog extends Animal`. Go instead prefers **composition**.

---

## 9. Composition

Composition means building a type by combining other types. It represents a **HAS-A** relationship.

**Examples:**
* Car HAS-A Engine
* Computer HAS-A CPU
* Order HAS-A Customer

**Example:**

```go
type Engine struct{}

func (e Engine) Start() {
	fmt.Println("Engine started")
}

type Car struct {
	engine Engine
}

func main() {
	car := Car{}
	car.engine.Start()
}
```

In this example, `Car` does not become an `Engine`; it simply has an `Engine`.

---

## 10. Composition vs Inheritance

Both are used for code reuse, but the relationship is different:
* **Inheritance** $\rightarrow$ IS-A
* **Composition** $\rightarrow$ HAS-A

### Inheritance
Inheritance creates a parent-child relationship (`Animal` $\rightarrow$ `Dog`). The child reuses behavior from the parent. 

However, inheritance can create **tight coupling**. If the parent changes, child types can be affected. Large inheritance hierarchies can also become difficult to understand:
`A` $\rightarrow$ `B` $\rightarrow$ `C` $\rightarrow$ `D`

To understand `D`, you may need to understand behavior coming from several parent types.

### Composition
Composition builds a type from smaller components:
`Car` $\rightarrow$ `Engine`, `Wheels`, `GPS`, `AC`

The relationships are:
* Car HAS-A Engine
* Car HAS-A Wheels
* Car HAS-A GPS
* Car HAS-A AC

Each component has its own responsibility. This usually results in:
* Lower coupling
* Better flexibility
* Easier testing
* Easier replacement of components
* Better maintainability
-----

# 10. Embedding

Embedding allows methods/fields of one type to be promoted to another.

```go
type Person struct {
	Name string
}

func (p Person) Introduce() {
	fmt.Println(p.Name)
}

type Employee struct {
	Person
}
```

Now:

```go
employee.Introduce()
```

### Important

> Embedding is **not traditional inheritance**. It is composition with promoted methods/fields.

---

# 11. Constructor

Go has no constructor keyword.

Convention:

```go
func NewUser(name string) *User {
	return &User{Name: name}
}
```

Usage:

```go
user := NewUser("John")
```

---

# 12. Method Overloading

Go does **not support method overloading**.

Not allowed:

```go
func Add(a, b int)
func Add(a, b, c int)
```

Use different names or variadic functions.

```go
func Add(numbers ...int) int {
	sum := 0

	for _, n := range numbers {
		sum += n
	}

	return sum
}
```

---

# 13. Operator Overloading

Go does **not support operator overloading**.

You cannot customize:

```text
+  -  *  /  ==
```

for your own types.

---

# 14. Empty Interface / `any`

Empty interface:

```go
interface{}
```

Modern Go:

```go
any
```

`any` is an alias for `interface{}`.

It can hold any type:

```go
var value any

value = 10
value = "hello"
value = true
```

---

# 15. Type Assertion

Get the underlying value from an interface.

```go
var value any = 10

number, ok := value.(int)

if ok {
	fmt.Println(number)
}
```

---

# 16. Type Switch

Check the actual type.

```go
switch v := value.(type) {
case int:
	fmt.Println("int", v)
case string:
	fmt.Println("string", v)
default:
	fmt.Println("unknown")
}
```

---

# 17. Interface Composition

Interfaces can be combined.

```go
type Reader interface {
	Read()
}

type Writer interface {
	Write()
}

type ReadWriter interface {
	Reader
	Writer
}
```

A `ReadWriter` must implement both methods.

---

# 18. Small Interfaces

Go prefers **small interfaces**.

Instead of:

```go
type Machine interface {
	Print()
	Scan()
	Fax()
}
```

Prefer:

```go
type Printer interface {
	Print()
}

type Scanner interface {
	Scan()
}
```

> **Small interfaces are easier to implement and test.**

---

# 19. Dependency Injection

Give dependencies from outside instead of creating them inside.

```go
type Database interface {
	Save()
}

type Service struct {
	db Database
}

func NewService(db Database) Service {
	return Service{db: db}
}
```

Benefit:

```text
Loose coupling
Easy testing
Easy to replace implementation
```

---

# 20. SOLID — One Line Each

```text
S → Single Responsibility
    One type should have one main responsibility.

O → Open/Closed
    Open for extension, closed for modification.

L → Liskov Substitution
    Implementations should work wherever the abstraction is expected.

I → Interface Segregation
    Don't force types to implement unnecessary methods.

D → Dependency Inversion
    Depend on abstractions, not concrete implementations.
```

---

# 21. Association / Aggregation / Composition

```text
Association
→ Objects are related.

Aggregation
→ HAS-A, but child can exist independently.

Composition
→ HAS-A, strong ownership.
```

Example:

```text
Teacher ↔ Student
→ Association

University → Department
→ Aggregation

Car → Engine
→ Composition
```

---

# 22. Important Interview Differences

### Encapsulation vs Abstraction

```text
Encapsulation → Protect data
Abstraction   → Hide implementation
```

### Inheritance vs Composition

```text
Inheritance → IS-A
Composition  → HAS-A
```

### Struct vs Interface

```text
Struct    → Data + behavior
Interface → Behavior/contract
```

### Value vs Pointer Receiver

```text
Value receiver   → copy
Pointer receiver → original value
```

### Interface vs Implementation

```text
Interface → What
Implementation → How
```

---

# 23. Nil Interface Trap

Important interview question.

```go
type MyError struct{}

func (e *MyError) Error() string {
	return "error"
}

func getError() error {
	var err *MyError = nil
	return err
}
```

```go
err := getError()

fmt.Println(err == nil)
```

Result:

```text
false
```

Why?

An interface contains:

```text
dynamic type + dynamic value
```

Here:

```text
type  = *MyError
value = nil
```

So the interface itself is not nil.

---

# 24. Method Set — Quick Rule

If method uses value receiver:

```go
func (u User) Hello() {}
```

Both can satisfy the interface:

```text
User
*User
```

If method uses pointer receiver:

```go
func (u *User) Hello() {}
```

Only:

```text
*User
```

satisfies the interface.

---

# 25. Go OOP Cheat Sheet

```text
Class              → struct
Object             → struct instance
Constructor        → NewX() function
Public             → Uppercase
Private            → lowercase
Inheritance        → Not supported traditionally
Composition        → Preferred
Polymorphism       → Interfaces
Abstraction        → Interfaces
Encapsulation      → Visibility + methods
Method Overloading → Not supported
Operator Overload  → Not supported
```

## Final Interview Answer

**Q: Is Go an OOP language?**

> Go is not a traditional OOP language because it doesn't have classes or traditional inheritance. However, it supports many OOP principles through structs, methods, interfaces, encapsulation, polymorphism, and composition. Go generally prefers composition over inheritance.
