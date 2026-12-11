# 13. Data Organization - Sort and Uniq 
Master sorting and uniqueness operations in Linux. Learn sort command options, uniq for duplicate handling,  comm for file comparison, and practical data processing techniques. Essential for log analysis, data cleanup,  and report generation in DevOps environments.
## Lab Summary
- Difficulty: intermediate
- Estimated time: 45 minutes
- Tasks: 15
- Validation checks: 3
- Interview questions: 5
- Topic: linux
- Skill Hubs: hub03-text-processing

---

## Theory Notes

Organizing Text With sort And uniq

Finding lines is useful, but sometimes you need order.

You may need to sort values, remove duplicates, count repeated entries, find unique records, or organize output before sending it to another command. These are small actions, but they make reports much easier to read.

This lab focuses on `sort` and `uniq`.

---

What sort Does

`sort` rearranges lines into order.

It can sort alphabetically, numerically, in reverse order, by a selected field, or by human-readable sizes. Sorting is often the step that makes raw output understandable.

Without sorting, repeated values may be scattered across a file. With sorting, related values sit together.

---

What uniq Does

`uniq` works with neighboring lines.

That detail matters. `uniq` does not magically find duplicates anywhere in a file. It compares adjacent lines. This is why `sort | uniq` is such a common pattern: `sort` groups matching lines together, then `uniq` can remove or count them.

This is one of the most important text-processing habits in Linux.

---

Why This Matters In Operations

Engineers often need quick counts.

How many times did each error appear?

Which users appear in this file?

Which service names are repeated?

Which IP addresses are unique?

Which process is using the most space or memory?

`sort` and `uniq` help answer those questions without opening a spreadsheet.

---

Counting And Reporting

The `uniq -c` pattern is especially useful.

It turns repeated lines into counts. When combined with sorting, it becomes a simple reporting tool.

For example, a log file can become a list of error types with counts. A list of services can become a quick frequency report. A noisy data file can become a summary.

---

What You Will Practice

In this lab, you will sort numbers and text, reverse results, sort case-insensitively, remove duplicates, count repeated values, sort by columns, and use sorting with process-style output.

Takeaway:
`sort` organizes text, and `uniq` turns repeated text into useful summaries.

---

## Task Checklist

- [ ] Create Sample Data
- [ ] Basic Numeric Sort
- [ ] Reverse Sort
- [ ] Alphabetical Sort
- [ ] Case Insensitive Sort
- [ ] Sort with Unique
- [ ] Sort by Column
- [ ] Multi-Column Sort
- [ ] Remove Duplicates
- [ ] Count Duplicates
- [ ] Show Only Duplicates
- [ ] Show Only Unique
- [ ] Sort Process List
- [ ] Human Readable Sort
- [ ] Sort by Month

---

## Interview Questions

### 1. How would you sort a log file based on a specific column such as response size or timestamp?


I would first identify the column position that needs sorting and then apply column-based sorting to organize the data accordingly

For example using sort -k10 -n access.log to sort numerically by the 10th column such as response size or sort -k4 access.log to sort based on timestamp depending on the log structure.

### 2. How would you identify and count duplicate entries in a file?


I would group identical lines together and then count their occurrences to identify duplicates

For example using sort file.txt followed by uniq -c to count repeated entries and then optionally sorting the result to highlight the most frequent duplicates.

### 3. How would you remove duplicate lines from a file while keeping only unique entries?


I would first ensure that identical lines are grouped together and then filter out duplicates so that only one instance remains

For example using sort file.txt | uniq which returns only unique lines after sorting ensures duplicates are removed effectively.

### 4. How would you find the top repeated values in a dataset?


I would group identical values, count their occurrences, and then sort the results in descending order to identify the most frequent ones

For example using sort file.txt | uniq -c | sort -nr which counts occurrences and ranks them from highest to lowest frequency.

### 5. How would you sort data in reverse or descending order?


I would apply reverse sorting so that the highest or last values appear first

For example using sort -r file.txt for reverse alphabetical sorting or sort -nr file.txt for reverse numerical sorting which is commonly used when analyzing metrics or ranked data.


# Sorting & Uniq – Practice Lab

> `sort` and `uniq` only **show** the result; the original file doesn't change.
> To save the result: `sort file > sorted.txt`

---

## 1. Create sample files for sorting exercises

```bash
cd /tmp

cat > numbers.txt << 'EOF'
42
7
100
3
25
EOF

cat > names.txt << 'EOF'
charlie
Alice
bob
alice
Charlie
bob
EOF

cat > employees.csv << 'EOF'
John,IT,55000
Sara,HR,48000
Mike,IT,72000
Anna,Finance,65000
Tom,HR,51000
EOF

cat > duplicates.txt << 'EOF'
apple
apple
banana
apple
cherry
cherry
banana
EOF

cat > sizes.txt << 'EOF'
2M
1K
3G
500K
10M
EOF

cat > dates.txt << 'EOF'
15 Mar 2024
02 Jan 2024
28 Dec 2023
10 Mar 2024
EOF
```

---

## 2. Sort numbers in ascending order

```bash
sort -n numbers.txt
```

`-n` = numeric sort. Without it, `100` comes before `25` (sorted like text).

---

## 3. Sort numbers in descending order

```bash
sort -nr numbers.txt
```

`-r` = reverse (largest first).

---

## 4. Sort names alphabetically

```bash
sort names.txt
```

---

## 5. Sort ignoring uppercase/lowercase differences

```bash
sort -f names.txt
```

`-f` = fold case, so `Alice` and `alice` sort together.

---

## 6. Sort and keep only unique lines

```bash
sort -u names.txt
```

`-u` = unique: removes duplicate lines (`bob` appears once).

---

## 7. Sort CSV by third column (salary)

```bash
sort -t',' -k3,3n employees.csv
```

- `-t','` = columns are separated by commas
- `-k3,3n` = sort by column 3, as numbers

---

## 8. Sort by department, then by salary

```bash
sort -t',' -k2,2 -k3,3n employees.csv
```

First by column 2 (department); within the same department, by column 3 (salary).

---

## 9. Remove consecutive duplicate lines

```bash
uniq duplicates.txt
```

⚠️ `uniq` only removes duplicates that are **next to each other**. That's why it's usually used after `sort`.

---

## 10. Count how many times each line appears

```bash
sort duplicates.txt | uniq -c
```

Most frequent first:

```bash
sort duplicates.txt | uniq -c | sort -nr
```

---

## 11. Display only lines that appear more than once

```bash
sort duplicates.txt | uniq -d
```

`-d` = duplicates only.

---

## 12. Display only lines that appear exactly once

```bash
sort duplicates.txt | uniq -u
```

`-u` = unique only (lines with no duplicates).

---

## 13. Find top memory-consuming processes

```bash
ps aux --sort=-%mem | head
```

Or with `sort` (column 4 = %MEM):

```bash
ps aux | sort -k4 -nr | head
```

---

## 14. Sort file sizes like 1K, 2M, 3G

```bash
sort -h sizes.txt
```

`-h` = human-readable sizes. Common use: `du -sh * | sort -h`

---

## 15. Sort dates with month names

```bash
sort -k3,3n -k2,2M -k1,1n dates.txt
```

- `-k3,3n` = year
- `-k2,2M` = month name (`M` understands Jan, Feb, Mar…)
- `-k1,1n` = day

---

## Mac note

`sort` and `uniq` work the same on Mac, except task 13: `ps aux --sort` is Linux only. On Mac use:

```bash
ps aux | sort -k4 -nr | head
```
