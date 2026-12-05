# 10. Regular Expressions - Grep
Master grep and regular expressions for powerful text searching. Learn pattern matching, regex syntax,  practical grep options, and how to efficiently search through logs and files. Essential skill for  troubleshooting and data extraction in DevOps environments.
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

Searching Text With grep

Engineers spend a lot of time looking through text.

Logs, configuration files, command output, build reports, audit records, and service messages are usually plain text. When something fails, the first useful skill is often not writing new code. It is finding the right line in a large amount of text.

This is where `grep` becomes important.

---

What grep Does

`grep` searches text and prints the lines that match a pattern.

The simple version is easy to understand: give `grep` a word, give it a file, and it shows the matching lines.

That simple idea becomes powerful because the pattern can be exact text or a regular expression. A regular expression is a compact way to describe a search pattern, such as lines that start with a word, end with a value, contain a number, or match one of several possible terms.

---

Why grep Matters In Real Work

In real systems, you rarely read logs from top to bottom.

You search for errors, warnings, request IDs, usernames, ports, service names, timestamps, or configuration values. `grep` lets you reduce a noisy file to the few lines that matter.

For example, instead of reading a thousand log lines, you can ask:

Show me only lines with `ERROR`.

Show me lines that do not contain `healthcheck`.

Show me the line number where this setting appears.

Show me a few lines before and after a failure.

That is the difference between browsing and investigating.

---

Fixed Text And Patterns

Sometimes you search for exact text, such as a service name or an IP address.

Other times you search for a pattern. For example, you may not know the exact timestamp, but you know the line starts with a date. You may not know the exact error number, but you know it contains digits.

This is the mental model:

Use simple text when you know the exact value.

Use regular expressions when you know the shape of the value.

---

Useful grep Habits

Good `grep` usage is careful.

Case-insensitive search helps when logs are inconsistent. Line numbers help when you need to discuss evidence with another person. Context lines help when the matching line alone is not enough. Inverted search helps remove noise.

These are not tricks. They are investigation habits.

---

What You Will Practice

In this lab, you will create sample text, search for exact values, use case-insensitive matching, match starts and ends of lines, count results, show line numbers, and use context around matches.

Takeaway:
`grep` helps you turn a wall of text into useful evidence.

---

## Task Checklist

- [ ] Create Sample Data
- [ ] Basic Pattern Search
- [ ] Case Insensitive Search
- [ ] Match Line Beginning
- [ ] Match Line Ending
- [ ] Match Time Pattern
- [ ] Use Extended Regex
- [ ] Exclude Pattern
- [ ] Count Matches
- [ ] Show Line Numbers
- [ ] Context Lines
- [ ] Match Any Character
- [ ] Match with Wildcard
- [ ] Word Boundaries
- [ ] Recursive Search

---

## Interview Questions

### 1. How would you extract all lines containing failed login attempts from a log file?

I would identify patterns that represent failed logins such as keywords like failed or invalid and then filter the log using pattern matching

For example using grep 'failed' access.log or grep -E 'failed|invalid' access.log to extract only relevant lines while ensuring the pattern correctly represents failure cases.

### 2. How would you identify IP addresses making repeated requests to a specific endpoint?


I would first filter requests targeting the endpoint and then extract and count IP addresses to find repetition

For example using grep '/login' access.log to filter endpoint traffic and then piping it to awk '{print $1}' followed by sort and uniq -c to group and count IP occurrences and identify high-frequency IPs.

### 3. How would you match multiple patterns such as error, warning, and failed in a single search?


I would combine multiple patterns into a single expression so that any matching line is returned 

For example using grep -E 'error|warning|failed' access.log which allows matching multiple keywords in one pass instead of running separate searches.

### 4. How would you perform a case-insensitive search in a log file?


I would use case-insensitive matching so that variations in capitalization do not affect the results

For example using grep -i 'error' access.log which will match error, Error, and ERROR ensuring complete coverage of all relevant entries.

### 5. How would you exclude specific patterns while searching a log file?


I would filter out unwanted patterns by inverting the match condition so only relevant lines are returned

For example using grep -v 'healthcheck' access.log which excludes all lines containing the word healthcheck and helps reduce noise in log analysis.
