# 14. Complex pipelines
Master the art of combining Linux commands using pipes, redirection, and command substitution. Learn to build  complex pipelines, process substitution, tee command, xargs, and create efficient data processing workflows  essential for system administration and DevOps automation.
## Lab Summary
- Difficulty: expert
- Estimated time: 45 minutes
- Tasks: 12
- Validation checks: 3
- Interview questions: 5
- Topic: linux
- Skill Hubs: hub03-text-processing

---

## Theory Notes

Building Useful Pipelines

Linux commands are powerful on their own.

They become much more useful when you connect them. A pipeline lets one command produce output and another command process that output. This is one of the main reasons the Linux terminal is so effective for investigation and automation.

This lab focuses on combining commands safely and clearly.

---

What A Pipeline Does

A pipeline uses `|` to pass output from one command into another command.

The command on the left produces text. The command on the right receives that text as input.

For example, one command may list files, another filters the list, another sorts it, and another counts the result. Each command does one small job, and the pipeline turns those small jobs into a useful workflow.

---

Why Pipelines Matter

Real troubleshooting rarely happens in one command.

You inspect something, filter it, reshape it, count it, save it, and sometimes pass it into another command. Pipelines let you build that flow without writing a full script.

This is also good engineering practice. A readable pipeline shows how the answer was produced. Someone else can rerun it, adjust one step, or save the output as evidence.

---

Small Tools, Clear Jobs

The Linux philosophy behind pipelines is simple:

Use tools that do one job well.

Then combine them.

`grep` finds lines. `awk` works with fields. `sed` edits streams. `sort` orders lines. `uniq` removes or counts repeated lines. `wc` counts text. `tee` saves output while still showing it on screen.

Pipelines are how these tools work together.

---

Be Careful With Complexity

A pipeline should help you think, not hide what is happening.

If a pipeline becomes too long, split it into smaller steps, save intermediate output, or move the logic into a script. Good command-line work is not about writing the cleverest one-liner. It is about producing evidence that you and your team can trust.

---

What You Will Practice

In this lab, you will build basic pipelines, count words, inspect processes, save output with `tee`, handle command input with `xargs`, use command substitution, and work with here documents.

Takeaway:
Pipelines turn simple Linux commands into practical investigation workflows.

---

## Task Checklist

- [ ] Basic Pipeline
- [ ] Word Count Pipeline
- [ ] Process Pipeline
- [ ] Tee Command
- [ ] Error Handling
- [ ] Xargs Basics
- [ ] Parallel Processing
- [ ] Command Substitution
- [ ] Process Substitution
- [ ] Merge Streams
- [ ] Here Documents
- [ ] Complex Pipeline

---

## Interview Questions

### 1. How would you identify the top IPs generating the most 404 errors using a single pipeline?


I would chain multiple commands where each step processes the output of the previous one, starting with filtering 404 errors, then extracting IP addresses, grouping them, and finally sorting by frequency

For example using grep ' 404 ' access.log | awk '{print $1}' | sort | uniq -c | sort -nr which filters error lines, extracts IPs, counts occurrences, and ranks them.

### 2. How would you find the most frequently accessed endpoints from a log file?


I would build a pipeline that extracts the request path field and then groups and counts occurrences to identify frequency

For example using awk '{print $7}' access.log | sort | uniq -c | sort -nr which extracts endpoints and ranks them based on how often they are accessed.

### 3. How would you detect suspicious IPs making repeated failed login attempts using a pipeline?


I would combine filtering, extraction, grouping, and sorting into a single pipeline to identify repeated failures from the same IP

For example using grep ' 401 ' access.log | awk '{print $1}' | sort | uniq -c | sort -nr which isolates failed requests and highlights IPs with the highest number of failures.

### 4. How would you calculate the average response size only for successful requests?


I would filter the log to include only successful responses and then compute the average of the response size field

For example using awk '$9 == 200 {sum += $10; count++} END {print sum/count}' access.log which processes only successful requests and calculates the average size.

### 5. How would you remove noise such as health check logs and then analyze meaningful traffic?


I would first exclude irrelevant patterns and then continue processing the remaining data for analysis

For example using grep -v 'healthcheck' access.log | awk '{print $1}' | sort | uniq -c which removes noise and then analyzes traffic distribution based on IP addresses.
