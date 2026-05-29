# gzh

A Go project following the standard Go project layout.

## Project Structure

```
.
├── cmd/            # Application entry points
│   └── main.go     # Main application entry point
├── internal/       # Private application and library code
├── pkg/            # Public library code safe for external use
├── go.mod          # Go module definition
└── README.md
```

## Getting Started

### Prerequisites

- Go 1.21 or later

### Running the application

```bash
go run cmd/main.go
```

### Building the application

```bash
go build -o bin/gzh cmd/main.go
```
