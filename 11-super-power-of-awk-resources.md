# 11. Super Power of awk
Master awk for powerful text processing and data extraction. Learn field manipulation, pattern matching,  variables, and scripting. Essential for log analysis, report generation, and data transformation in  system administration and DevOps automation.
## Lab Summary
- Difficulty: expert
- Estimated time: 45 minutes
- Tasks: 15
- Validation checks: 3
- Interview questions: 5
- Topic: linux
- Skill Hubs: hub03-text-processing

---

## Theory Notes

Reading Structured Text With awk

Some text is not just text.

Many files are made of fields: usernames separated by colons, CSV data separated by commas, logs separated by spaces, and reports separated by columns. When text has fields, you often need to pull out one part, compare values, count records, or calculate a small summary.

That is where `awk` fits.

---

What awk Does

`awk` reads input line by line.

For each line, it can split the line into fields and let you work with those fields. The first field is `$1`, the second field is `$2`, and so on. The full line is `$0`.

This makes `awk` useful when you do not want the whole line. You want a specific column or a simple calculation based on columns.

---

Why awk Matters In Engineering

Operations work often starts with command output.

You might have a list of processes, disk usage, services, users, CSV records, or log entries. The useful answer is often hidden inside one column.

For example:

Which service name is in the second field?

Which rows have a number greater than a threshold?

How many records belong to each category?

What is the total value of this column?

`awk` is strong because it can answer those questions directly from the terminal.

---

Fields And Separators

By default, `awk` treats spaces as field separators.

That works well for many command outputs, but not every file uses spaces. CSV files use commas. `/etc/passwd` uses colons. Some logs use pipes or tabs.

The `-F` option tells `awk` what separates fields. Once the separator is correct, the rest of the command becomes easier to understand.

This is the mental model:

First decide how the line is split.

Then decide which fields you need.

---

awk As A Small Reporting Tool

`awk` can print selected fields, match patterns, compare numbers, count rows, and calculate totals or averages.

That does not mean every report should be built with `awk`. Larger programs may belong in Python or another language. But for quick terminal work, `awk` is one of the fastest ways to turn structured text into a useful answer.

---

What You Will Practice

In this lab, you will extract fields, print multiple values, filter rows, compare numbers, use custom separators, calculate sums and averages, count categories, and format output.

Takeaway:
`awk` is for structured text. If a line has fields, `awk` helps you work with them.

---

## Task Checklist

- [ ] Create Sample Data
- [ ] Extract First Field
- [ ] Extract Last Field
- [ ] Print Multiple Fields
- [ ] Pattern Matching
- [ ] Numeric Comparison
- [ ] Add Line Numbers
- [ ] Custom Field Separator
- [ ] Calculate Sum
- [ ] Calculate Average
- [ ] Count by Category
- [ ] Find Maximum
- [ ] Formatted Output
- [ ] String Length
- [ ] CSV Output

---

## Interview Questions

### 1. How would you extract a specific column from a structured log file?


I would identify the position of the required field in the structured log and then use field-based processing to extract only that column

For example using awk '{print $1}' access.log to extract the first column such as IP address or awk '{print $7}' access.log to extract the request path depending on the log format.

### 2. How would you filter log entries based on a condition such as HTTP status code?


I would apply a condition on the specific field that represents the status code and print only matching entries

For example using awk '$9 == 404' access.log to filter all requests with 404 status or awk '$9 >= 500' access.log to identify server-side errors.

### 3. How would you count the number of occurrences of a specific pattern using awk?


I would iterate through each line, apply a condition to match the pattern, and maintain a counter that increments whenever the condition is true

For example using awk '/error/ {count++} END {print count}' access.log to count how many times the word error appears in the file.

### 4. How would you calculate the average of a numeric field in a file?


I would accumulate the total of the numeric field while counting the number of records and then compute the average at the end

For example using awk '{sum += $10; count++} END {print sum/count}' access.log to calculate the average response size assuming it is in the 10th column.

### 5. How would you print multiple columns or format output using awk?


I would explicitly specify the fields to print and control formatting as needed

For example using awk '{print $1, $7, $9}' access.log to print IP, request path, and status code or awk '{print "IP:", $1, "Status:", $9}' access.log to produce labeled output for better readability.





# awk Practice

## Key ideas

| Item | Meaning |
|---|---|
| `$1`, `$2`, … | Field 1, field 2, … (split on spaces by default) |
| `$0` | The whole line |
| `$NF` | The last field |
| `NR` | Line number (in `END`: the total number of lines) |
| `-F':'` or `BEGIN {FS=":"}` | Use a different field separator |
| `BEGIN {...}` | Runs **once, before** reading the file |
| `END {...}` | Runs **once, after** reading the file |
| `pattern {action}` | Runs the action only on lines that match the pattern |

```
Fields:  John  Doe  35  Engineering  75000
          $1   $2   $3      $4       $5 = $NF
```

---

## 1. Create the data file

```bash
cat > /tmp/data.txt << 'EOF'
John Doe 35 Engineering 75000
Jane Smith 28 Marketing 65000
Bob Johnson 42 Sales 80000
Alice Brown 31 Engineering 72000
Charlie Wilson 39 HR 60000
EOF
```

## 2. First names only

```bash
awk '{print $1}' /tmp/data.txt
```
```
John
Jane
Bob
Alice
Charlie
```

## 3. Salary (last field)

```bash
awk '{print $NF}' /tmp/data.txt
```
```
75000
65000
80000
72000
60000
```

## 4. First name + salary

```bash
awk '{print $1, $NF}' /tmp/data.txt
```
```
John 75000
Jane 65000
...
```
(The comma prints a space between the fields.)

## 5. Engineering department only

```bash
awk '$4 == "Engineering"' /tmp/data.txt
```
```
John Doe 35 Engineering 75000
Alice Brown 31 Engineering 72000
```
(With only a pattern and no `{action}`, awk prints the whole line.)

## 6. Salary greater than 70000

```bash
awk '$NF > 70000' /tmp/data.txt
```
```
John Doe 35 Engineering 75000
Bob Johnson 42 Sales 80000
Alice Brown 31 Engineering 72000
```

## 7. Line numbers (`NR`)

```bash
awk '{print NR, $0}' /tmp/data.txt
```
```
1 John Doe 35 Engineering 75000
2 Jane Smith 28 Marketing 65000
...
```

## 8. Usernames from `/etc/passwd` (field separator)

```bash
awk -F':' '{print $1}' /etc/passwd | head -10
```
```
root
daemon
bin
...
```
- `/etc/passwd` uses `:` between fields, so set the separator with `-F':'` or `BEGIN {FS=":"}`.
- `| head -10` shows only the first 10 lines.

## 9. Total of all salaries (sum)

```bash
awk '{sum += $NF} END {print "Total", sum}' /tmp/data.txt
```
```
Total 352000
```
- `sum += $NF` runs on every line. Variables start at 0 automatically.
- `END` prints the result once, after the last line.

## 10. Average salary

```bash
awk '{sum += $NF} END {print "Average", sum/NR}' /tmp/data.txt
```
```
Average 70400
```
In `END`, `NR` = the total number of lines. In real scripts, guard against division by zero: `END {if (NR > 0) print sum/NR}`.

## 11. Count employees per department (arrays)

```bash
awk '{count[$4]++} END {for (dept in count) print dept, count[dept]}' /tmp/data.txt
```
```
Marketing 1
Engineering 2
Sales 1
HR 1
```
- `count[$4]++` uses the department as a key and adds 1 for each line.
- `for (dept in count)` loops over all the keys. The order can vary.
- DevOps use: count errors by type, requests per IP, processes per user.

## 12. Highest salary (max)

```bash
awk 'BEGIN {max=0} {if ($NF > max) max=$NF} END {print "Max", max}' /tmp/data.txt
```
```
Max 80000
```
To keep the whole line too: `{if ($NF > max) {max=$NF; record=$0}}`

## 13. Aligned columns (`printf`)

```bash
awk '{printf "%-15s %-15s $%d\n", $1, $2, $NF}' /tmp/data.txt
```
```
John            Doe             $75000
Jane            Smith           $65000
Bob             Johnson         $80000
```

| Format | Meaning |
|---|---|
| `%-15s` | Text, left-aligned, 15 characters wide |
| `%5d` | Whole number, right-aligned, 5 wide |
| `%8.2f` | Decimal, 8 wide, 2 decimal places |
| `\n` | New line (`printf` doesn't add one itself) |

## 14. Names longer than 4 characters (`length`)

```bash
awk 'length($1) > 4 {print $1, length($1)}' /tmp/data.txt
```
```
Alice 5
Charlie 7
```
Other string functions: `substr()`, `index()`, `toupper()`, `tolower()`, `gsub()`.

## 15. Convert to CSV with a header

```bash
awk 'BEGIN {print "Name,Department,Salary"} {print $1 "," $4 "," $NF}' /tmp/data.txt
```
```
Name,Department,Salary
John,Engineering,75000
Jane,Marketing,65000
...
```
Placing strings next to each other joins them: `$1 "," $4`.

---

> 💡 Tasks 13–15 show what awk can do. Most challenges are based on **tasks 1–12**.