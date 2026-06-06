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
`
