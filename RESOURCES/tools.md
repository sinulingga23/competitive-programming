# Development Tools

> Essential tools for competitive programming and development.

---

## IDEs & Editors

### For C

| Tool | Description | Link |
|------|-------------|------|
| **VS Code** | Popular, free | https://code.visualstudio.com |
| **CLion** | JetBrains, paid | https://www.jetbrains.com/clion |
| **Vim/Neovim** | Terminal-based | https://neovim.io |

### For Go

| Tool | Description | Link |
|------|-------------|------|
| **GoLand** | JetBrains, best for Go | https://www.jetbrains.com/goland |
| **VS Code** | With Go extension | https://code.visualstudio.com |
| **Vim/Neovim** | With vim-go | https://neovim.io |

---

## VS Code Extensions

### Must-Have

| Extension | Description |
|-----------|-------------|
| **LeetCode** | Solve LeetCode in VS Code |
| **Code Runner** | Run code in multiple languages |
| **Prettier** | Code formatting |
| **GitLens** | Git integration |
| **Error Lens** | Inline error display |

### Language-Specific

- C/C++: C/C++ Extension Pack
- Go: Go extension (official)

---

## Online IDEs

| Platform | Description | Link |
|----------|-------------|------|
| **GitHub Codespaces** | Cloud development | https://github.com/features/codespaces |
| **Replit** | Quick prototyping | https://replit.com |
| **CodePen** | Frontend sandbox | https://codepen.io |

---

## Version Control

### Git
```bash
# Initialize repo
git init

# Add files
git add .
git commit -m "Initial commit"

# Create branch
git checkout -b feature-branch

# Merge branch
git checkout main
git merge feature-branch
```

### GitHub
- Create repository
- Fork projects
- Pull requests
- GitHub Actions for CI/CD

---

## Debugging Tools

### For C

| Tool | Description |
|------|-------------|
| **GDB** | GNU Debugger |
| **Valgrind** | Memory debugging |
| **AddressSanitizer** | Memory errors |

### For Go

| Tool | Description |
|------|-------------|
| **Delve** | Go debugger |
| **pprof** | CPU/memory profiling |
| **race detector** | Race condition detection |

```bash
# Run with race detector
go run -race main.go

# Profile
go test -cpuprofile=cpu.prof
```

---

## Performance Tools

### C

```bash
# Compile with optimization
gcc -O2 -o program program.c

# Profile with gprof
gcc -pg -o program program.c
gprof program gmon.out

# Memory check
valgrind --leak-check=full ./program
```

### Go

```bash
# Benchmark
go test -bench=.

# CPU profile
go test -cpuprofile=cpu.prof

# Memory profile
go test -memprofile=mem.prof
```

---

## Fast I/O

### C
```c
// Fast input
scanf("%d", &n);

// For large input
#include <stdio.h>
#include <stdlib.h>

int main() {
    char buf[1 << 20];
    setvbuf(stdin, buf, _IOFBF, sizeof(buf));
    // ...
}
```

### Go
```go
// Fast input
reader := bufio.NewReader(os.Stdin)
fmt.Fscan(reader, &n)

// For very fast input
scanner := bufio.NewScanner(os.Stdin)
scanner.Split(bufio.ScanWords)
```

---

## Keyboard Shortcuts

### VS Code

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl + P` | Quick open |
| `Cmd/Ctrl + Shift + P` | Command palette |
| `Cmd/Ctrl + D` | Select next occurrence |
| `Cmd/Ctrl + /` | Toggle comment |
| `F5` | Debug |
| `Cmd/Ctrl + Shift + F` | Find in files |

---

## Environment Setup

### macOS (Go)

```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Go
brew install go

# Verify
go version
```

### Linux (C)

```bash
# Install GCC
sudo apt-get install build-essential

# Verify
gcc --version

# Install Go
sudo apt-get install golang
```

---

## Keyboard Layouts for Programmers

### Important Keys
- Home/End: Line start/end
- Page Up/Down: Navigate faster
- Tab: Indent
- Escape: Close menus

### Custom Keybindings
- Remap Caps Lock to Ctrl
- Consider vim-style bindings

---

## Summary

| Category | Tools |
|----------|-------|
| IDE | VS Code / GoLand |
| Version Control | Git + GitHub |
| Debugging | GDB / Delve |
| Profiling | gprof / pprof |
| Fast I/O | bufio (Go) / scanf (C) |
