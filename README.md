# Go Calculator

A simple REST API calculator built using Go (Golang). This project performs basic arithmetic operations such as addition, subtraction, multiplication, and division through HTTP requests.

## Features

- Addition
- Subtraction
- Multiplication
- Division
- JSON request and response
- Error handling for invalid operations and division by zero

## Technologies Used

- Go (Golang)
- net/http
- encoding/json

## Project Structure

```
calculator/
├── main.go
├── go.mod
├── go.sum
└── README.md
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/calculator.git
```

2. Navigate to the project directory:

```bash
cd calculator
```

3. Run the application:

```bash
go run main.go
```

The server will start on:

```
http://localhost:8080
```

## API Endpoint

**POST** `/calculate`

### Request Body

```json
{
  "num1": 10,
  "num2": 5,
  "operation": "add"
}
```

### Supported Operations

- `add`
- `subtract`
- `multiply`
- `divide`

### Example Response

```json
{
  "result": 15
}
```

### Error Response

```json
{
  "error": "division by zero"
}
```

## Example Using cURL

```bash
curl -X POST http://localhost:8080/calculate \
-H "Content-Type: application/json" \
-d '{"num1":10,"num2":5,"operation":"multiply"}'
```

## Author

Olivia Thommana
# calculator-service
