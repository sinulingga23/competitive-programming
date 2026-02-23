# System Design - High Level Design (HLD)

> Designing scalable systems for senior roles.

---

## Concept Explanation

### What is System Design?

**System Design** involves architecting software systems that are:
- Scalable
- Reliable
- Available
- Maintainable

### Key Principles

1. **Scalability**: Handle growth in users/data
2. **Relability**: Continue working despite failures
3. **Availability**: System is operational when needed
4. **Maintainability**: Easy to change and extend

---

## Common System Design Topics

| Topic | Description |
|-------|-------------|
| **Load Balancing** | Distribute traffic across servers |
| **Caching** | Store frequently accessed data |
| **Databases** | SQL vs NoSQL, Sharding, Replication |
| **CDN** | Content delivery networks |
| **Microservices** | Decompose monolith |
| **Message Queues** | Async communication |

---

## Design a URL Shortener

### Requirements

**Functional:**
- Shorten long URL to short URL
- Redirect short URL to long URL
- Custom short URLs (optional)

**Non-Functional:**
- High availability
- Low latency
- Unique short codes

### Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│ Load Balancer│────▶│  App Server │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                    ┌─────────────┐            │
                    │   Cache     │◀───────────┤
                    │  (Redis)    │            │
                    └─────────────┘            │
                                               │
                    ┌─────────────┐            │
                    │  Database   │◀───────────┘
                    │ (Key-Value) │
                    └─────────────┘
```

### Key Components

1. **Hash Function**: Generate unique short code
   - Use Base62 (a-z, A-Z, 0-9)
   - 6 characters = 62^6 = 56 billion URLs

2. **Database Schema**:
   ```
   Table: urls
   - id: BIGINT PRIMARY KEY
   - original_url: VARCHAR(2048)
   - short_code: VARCHAR(10) UNIQUE
   - created_at: TIMESTAMP
   - expires_at: TIMESTAMP
   ```

3. **API Endpoints**:
   - `POST /shorten` - Create short URL
   - `GET /{short_code}` - Redirect to original

---

## Design Twitter/Feed System

### Requirements

- Post tweets
- Feed generation
- Follow/unfollow users
- Timeline

### Architecture

```
┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   API Gateway│
└─────────────┘     └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Post Service│   │ User Service│   │ Feed Service│
└──────┬──────┘   └──────┬──────┘   └──────┬──────┘
       │                 │                 │
       ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│    Kafka    │   │   Database  │   │    Cache    │
└─────────────┘   └─────────────┘   └─────────────┘
```

### Feed Generation

1. **Pull Model**: Generate on-demand
2. **Push Model** (Fan-out): Push to followers
3. **Hybrid**: Push for active, pull for inactive

---

## Design YouTube/Video Streaming

### Components

1. **Upload Service**: Handle video upload
2. **Processing Service**: Transcode, create thumbnails
3. **CDN**: Deliver content globally
4. **Streaming**: HLS/DASH protocol

### Video Processing Pipeline

```
Upload → Transcode (multiple resolutions) → 
Thumbnail generation → CDN distribution
```

### Quality Levels
- 240p, 360p, 480p, 720p, 1080p, 4K

---

## Design Uber/Ride Matching

### Requirements

- Real-time driver-rider matching
- Trip tracking
- Pricing

### Architecture

```
┌─────────────┐     ┌─────────────┐
│   Rider    │────▶│  Matchmaker │
│   App      │     │  Service    │
└─────────────┘     └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│Trip Service │   │ Pricing     │   │ Location    │
│             │   │ Service     │   │ Service     │
└─────────────┘   └─────────────┘   └─────────────┘
```

---

## Design WhatsApp/Chat

### Requirements

- Real-time messaging
- Read receipts
- Groups
- Media sharing

### Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client   │────▶│  WebSocket  │────▶│  Chat       │
│            │     │  Gateway    │     │  Service    │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                    ┌─────────────┐            │
                    │   Message  │◀───────────┤
                    │   Queue    │            │
                    │  (Kafka)   │            │
                    └─────────────┘            │
                                               │
                    ┌─────────────┐            │
                    │  Database  │◀───────────┘
                    │(Cassandra) │
                    └─────────────┘
```

### Message Ordering
- Use vector clocks for consistency
- Or accept eventual consistency

---

## Design Amazon/Inventory

### Requirements

- Product catalog
- Inventory tracking
- Order placement

### Architecture

```
┌─────────────┐     ┌─────────────┐
│   Storefront│────▶│   Catalog   │
│   (Web)     │     │   Service   │
└─────────────┘     └──────┬──────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
        ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│   Search    │   │Inventory    │   │   Order     │
│   Service   │   │  Service    │   │   Service   │
└─────────────┘   └─────────────┘   └─────────────┘
```

---

## Key Concepts Summary

| Concept | Use Case |
|---------|----------|
| **Horizontal Scaling** | More servers |
| **Vertical Scaling** | More power per server |
| **Sharding** | Split data across DBs |
| **Replication** | Copy data for redundancy |
| **CAP Theorem** | Trade-offs in distributed systems |
| **ACID** | Database transactions |
| **BASE** | Eventually consistent systems |

---

## Interview Tips

1. **Clarify Requirements**: Ask about scale, features
2. **High-Level First**: Don't jump to details
3. **Trade-offs**: Explain pros/cons of choices
4. **Numbers**: Estimate scale (QPS, storage)
5. **Bottlenecks**: Identify and solve them

---

## Next Topic

Continue to: [System Design (LLD)](./22-system-design-lld.md)
