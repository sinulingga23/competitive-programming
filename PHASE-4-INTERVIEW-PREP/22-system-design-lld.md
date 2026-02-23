# System Design - Low Level Design (LLD)

> Detailed design of individual components and classes.

---

## Concept Explanation

### What is LLD?

**Low Level Design** focuses on:
- Class/Module design
- Database schema
- API design
- Design patterns
- Code organization

### Key Design Patterns

| Pattern | Use Case |
|---------|----------|
| **Singleton** | One instance (DB connection) |
| **Factory** | Object creation |
| **Observer** | Event handling |
| **Strategy** | Interchangeable algorithms |
| **Decorator** | Add features dynamically |
| **Builder** | Complex object construction |

---

## Design Problems

### 1. Design a Parking Lot

**Requirements:**
- Multiple levels
- Multiple vehicle types (car, bike, truck)
- Find nearest available spot
- Track parking duration

**Classes:**
```go
type VehicleType int
const (
    Car VehicleType = iota
    Motorcycle
    Truck
)

type Vehicle struct {
    License string
    Type    VehicleType
}

type ParkingSpot struct {
    ID       string
    Level    int
    Type     VehicleType
    Occupied bool
}

type ParkingLot struct {
    Spots map[string]*ParkingSpot
}

func (p *ParkingLot) FindSpot(v Vehicle) *ParkingSpot {
    // Find nearest available spot for vehicle type
}
```

---

### 2. Design a Library Management System

**Requirements:**
- Add/remove books
- Borrow/return books
- Track members
- Overdue notifications

**Database Schema:**
```sql
-- Books table
CREATE TABLE books (
    id INT PRIMARY KEY,
    title VARCHAR(255),
    author VARCHAR(255),
    isbn VARCHAR(20) UNIQUE,
    quantity INT,
    available INT
);

-- Members table
CREATE TABLE members (
    id INT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255) UNIQUE,
    join_date DATE
);

-- Transactions table
CREATE TABLE transactions (
    id INT PRIMARY KEY,
    book_id INT,
    member_id INT,
    borrow_date DATE,
    due_date DATE,
    return_date DATE NULL,
    FOREIGN KEY (book_id) REFERENCES books(id),
    FOREIGN KEY (member_id) REFERENCES members(id)
);
```

---

### 3. Design an Elevator System

**Requirements:**
- Multiple elevators
- Floor requests
- Direction optimization
- Weight capacity

**Go Implementation:**
```go
type Direction int
const (
    Up Direction = iota
    Down
    Idle
)

type Elevator struct {
    ID          int
    CurrentFloor int
    Direction   Direction
    Capacity    int
    CurrentLoad int
    Requests    map[int]bool
}

func (e *Elevator) MoveToFloor(floor int) {
    // Algorithm to optimize stops
}

func (e *Elevator) HandleRequest(floor int, direction Direction) {
    e.Requests[floor] = true
    // Schedule optimization
}
```

---

### 4. Design a Rate Limiter

**Requirements:**
- Limit requests per user/IP
- Different limits for tiers
- Sliding window algorithm

**Go Implementation:**
```go
type RateLimiter struct {
    requests map[string][]time.Time
    limit    int
    window   time.Duration
}

func (r *RateLimiter) Allow(key string) bool {
    now := time.Now()
    windowStart := now.Add(-r.window)
    
    // Filter old requests
    var recent []time.Time
    for _, t := range r.requests[key] {
        if t.After(windowStart) {
            recent = append(recent, t)
        }
    }
    
    if len(recent) >= r.limit {
        return false
    }
    
    r.requests[key] = append(recent, now)
    return true
}
```

---

### 5. Design a Cache (LRU)

**Go Implementation:**
```go
type LRUCache struct {
    capacity int
    cache    map[int]*list.Element
    list     *list.List
}

type entry struct {
    key, value int
}

func Constructor(capacity int) LRUCache {
    return LRUCache{
        capacity: capacity,
        cache:    make(map[int]*list.Element),
        list:     list.New(),
    }
}

func (this *LRUCache) Get(key int) int {
    if elem, ok := this.cache[key]; ok {
        this.list.MoveToFront(elem)
        return elem.Value.(*entry).value
    }
    return -1
}

func (this *LRUCache) Put(key int, value int) {
    if elem, ok := this.cache[key]; ok {
        elem.Value.(*entry).value = value
        this.list.MoveToFront(elem)
    } else {
        elem := this.list.PushFront(&entry{key, value})
        this.cache[key] = elem
        
        if this.list.Len() > this.capacity {
            back := this.list.Back()
            this.list.Remove(back)
            delete(this.cache, back.Value.(*entry).key)
        }
    }
}
```

---

### 6. Design a File System

**Go Implementation:**
```go
type FileType int
const (
    FileType FileType = iota
    DirectoryType
)

type FileSystemNode struct {
    Name    string
    Type    FileType
    Parent  *FileSystemNode
    Content []byte
    Children map[string]*FileSystemNode
}

type FileSystem struct {
    Root *FileSystemNode
}

func (fs *FileSystem) Create(path string, fileType FileType) error {
    // Parse path and create nodes
}

func (fs *FileSystem) Delete(path string) error {
    // Find and delete node
}

func (fs *FileSystem) List(path string) []string {
    // List children
}
```

---

### 7. Design a Deck of Cards

**Go Implementation:**
```go
type Suit int
const (
    Hearts Suit = iota
    Diamonds
    Clubs
    Spades
)

type Rank int
const (
    Ace Rank = iota + 1
    Two, Three, Four, Five, Six, Seven, Eight, Nine, Ten
    Jack, Queen, King
)

type Card struct {
    Suit Suit
    Rank Rank
}

type Deck struct {
    cards []Card
}

func NewDeck() *Deck {
    deck := &Deck{cards: make([]Card, 0)}
    for s := Hearts; s <= Spades; s++ {
        for r := Ace; r <= King; r++ {
            deck.cards = append(deck.cards, Card{Suit: s, Rank: r})
        }
    }
    return deck
}

func (d *Deck) Shuffle() {
    rand.Shuffle(len(d.cards), func(i, j int) {
        d.cards[i], d.cards[j] = d.cards[j], d.cards[i]
    })
}

func (d *Deck) Deal() *Card {
    card := d.cards[0]
    d.cards = d.cards[1:]
    return &card
}
```

---

## Design Patterns in Code

### Singleton Pattern
```go
type Database struct {
    connection string
}

var db *Database
var once sync.Once

func GetDatabase() *Database {
    once.Do(func() {
        db = &Database{connection: "localhost"}
    })
    return db
}
```

### Factory Pattern
```go
type Notification interface {
    Send(message string)
}

type EmailNotification struct{}
func (e *EmailNotification) Send(msg string) { /* ... */ }

type SMSNotification struct{}
func (s *SMSNotification) Send(msg string) { /* ... */ }

func CreateNotification(t string) Notification {
    switch t {
    case "email": return &EmailNotification{}
    case "sms": return &SMSNotification{}
    }
    return nil
}
```

---

## Interview Tips

1. **Start with requirements**: Clarify what's needed
2. **Identify entities**: List main objects
3. **Define relationships**: How objects interact
4. **Consider scalability**: Would this work at scale?
5. **Handle edge cases**: What about errors?

---

## Next Topic

Continue to: [Behavioral Interview](./23-behavioral-interview.md)
