# Big Bang Generator

A script that simulates when the next Big Bang will happen by iterating through numbers 1–100 and replacing multiples of the two prime numbers (3 and 5) with special words.

## Rules

- Divisible by **3** → `"BIG"`
- Divisible by **5** → `"BANG"`
- Divisible by **3 and 5** → `"BIGBANG"`
- Otherwise → the number as a string

## Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher)

Verify your installation:

```bash
node --version
```

## How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/DennisHengShuYi/Challenge-Big-Bang.git
   cd Challenge-Big-Bang
   ```

2. **Run the script**

   ```bash
   node big_bang.js
   ```

3. **Check the output**

   The script generates `output.json` in the same directory.

   ```bash
   # View the full output
   cat output.json

   # Pretty-print with Node.js
   node -e "console.log(JSON.stringify(require('./output.json'), null, 2))"
   ```

## Expected Output (first 20 elements)

```json
["1","2","BIG","4","BANG","BIG","7","8","BIG","BANG","11","BIG","13","14","BIGBANG","16","17","BIG","19","BANG", ...]
```

## File Structure

```
.
├── big_bang.js    # Main script
├── output.json    # Generated output (created on run)
└── README.md      # This file
```
