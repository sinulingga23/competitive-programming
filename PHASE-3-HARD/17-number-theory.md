# Number Theory

> Mathematical algorithms for prime numbers, modular arithmetic, combinatorics.

---

## Concept Explanation

### Key Topics

| Topic | Use Case |
|-------|----------|
| **Prime Numbers** | Sieve, factorization |
| **Modular Arithmetic** | Large number computations |
| **GCD/LCM** | Euclidean algorithm |
| **Combinatorics** | Permutations, combinations |
| **Exponentiation** | Fast power (a^b mod n) |

---

## Essential Algorithms

### 1. Sieve of Eratosthenes

**Go:**
```go
func sieve(n int) []bool {
    isPrime := make([]bool, n+1)
    for i := 2; i <= n; i++ {
        isPrime[i] = true
    }
    
    for i := 2; i*i <= n; i++ {
        if isPrime[i] {
            for j := i * i; j <= n; j += i {
                isPrime[j] = false
            }
        }
    }
    
    return isPrime
}
```

### 2. Fast Power (Exponentiation by Squaring)

**Go:**
```go
func fastPower(base, exp, mod int64) int64 {
    result := int64(1)
    base = base % mod
    
    for exp > 0 {
        if exp%2 == 1 {
            result = (result * base) % mod
        }
        base = (base * base) % mod
        exp /= 2
    }
    
    return result
}
```

### 3. GCD (Euclidean Algorithm)

**Go:**
```go
func gcd(a, b int) int {
    for b != 0 {
        a, b = b, a%b
    }
    return a
}

func lcm(a, b int) int {
    return a * b / gcd(a, b)
}
```

---

## Practice Problems

| # | Problem | Platform | Difficulty | Link |
|---|---------|----------|------------|------|
| 1 | Count Primes | LeetCode | Medium | [Link](https://leetcode.com/problems/count-primes/) |
| 2 | Ugly Number | LeetCode | Easy | [Link](https://leetcode.com/problems/ugly-number/) |
| 3 | Perfect Number | LeetCode | Easy | [Link](https://leetcode.com/problems/perfect-number/) |
| 4 | Integer Break | LeetCode | Medium | [Link](https://leetcode.com/problems/integer-break/) |
| 5 | Super Ugly Number | LeetCode | Medium | [Link](https://leetcode.com/problems/super-ugly-number/) |
| 6 | Fraction to Recurring Decimal | LeetCode | Medium | [Link](https://leetcode.com/problems/fraction-to-recurring-decimal/) |

---

## Problem Solutions

### 1. Count Primes

**Go Solution:**
```go
func countPrimes(n int) int {
    if n <= 2 {
        return 0
    }
    
    isPrime := make([]bool, n)
    for i := 2; i < n; i++ {
        isPrime[i] = true
    }
    
    count := 0
    for i := 2; i < n; i++ {
        if isPrime[i] {
            count++
            // Mark multiples as not prime
            if int64(i)*int64(i) < int64(n) {
                for j := i * i; j < n; j += i {
                    isPrime[j] = false
                }
            }
        }
    }
    
    return count
}
```

---

### 2. Integer Break

**Description:** Break n into sum of at least two integers, maximize product.

**Go Solution:**
```go
func integerBreak(n int) int {
    if n == 2 {
        return 1
    }
    if n == 3 {
        return 2
    }
    
    product := 1
    
    // Use as many 3s as possible
    for n > 4 {
        product *= 3
        n -= 3
    }
    
    // Multiply remaining
    product *= n
    
    return product
}
```

---

### 3. Super Ugly Number

**Description:** Find nth super ugly number (prime factors from given primes).

**Go Solution:**
```go
func nthSuperUglyNumber(n int, primes []int) int {
    dp := make([]int, n)
    dp[0] = 1
    
    idx := make([]int, len(primes))
    
    for i := 1; i < n; i++ {
        minVal := math.MaxInt64
        
        for j := 0; j < len(primes); j++ {
            minVal = min(minVal, primes[j]*dp[idx[j]])
        }
        
        dp[i] = minVal
        
        for j := 0; j < len(primes); j++ {
            if primes[j]*dp[idx[j]] == minVal {
                idx[j]++
            }
        }
    }
    
    return dp[n-1]
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}
```

---

### 4. Fraction to Recurring Decimal

**Go Solution:**
```go
func fractionToDecimal(numerator, denominator int64) string {
    if numerator == 0 {
        return "0"
    }
    
    sign := ""
    if (numerator < 0) != (denominator < 0) {
        sign = "-"
    }
    
    n := abs(numerator)
    d := abs(denominator)
    
    integerPart := n / d
    remainder := n % d
    
    if remainder == 0 {
        return sign + fmt.Sprintf("%d", integerPart)
    }
    
    // Fractional part
    fraction := ""
    seen := make(map[int64]int)
    
    pos := 0
    for remainder != 0 {
        if idx, ok := seen[remainder]; ok {
            // Recurring
            return sign + fmt.Sprintf("%d.%s(%s)", 
                integerPart, 
                fraction[:idx], 
                fraction[idx:])
        }
        
        seen[remainder] = pos
        remainder *= 10
        fraction += fmt.Sprintf("%d", remainder/d)
        remainder %= d
        pos++
    }
    
    return sign + fmt.Sprintf("%d.%s", integerPart, fraction)
}

func abs(x int64) int64 {
    if x < 0 {
        return -x
    }
    return x
}
```

---

## Key Takeaways

- [ ] Sieve: O(n log log n) for primes up to n
- [ ] Fast power: O(log exp) for modular exponentiation
- [ ] GCD: O(log min(a,b)) Euclidean algorithm
- [ ] For large numbers: always use modular arithmetic

---

## Complexity Summary

| Operation | Time |
|-----------|------|
| Sieve | O(n log log n) |
| Prime Factorization | O(sqrt(n)) |
| GCD | O(log n) |
| Fast Power | O(log exp) |

---

## Next Topic

Continue to: [String Algorithms](./18-string-algorithms.md)
