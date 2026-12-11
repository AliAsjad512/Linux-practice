# 12. Stream Editor - sed
Master sed for powerful stream editing and text transformation. Learn substitution, deletion, insertion,  and advanced sed scripting. Essential for automated file modifications, configuration management, and  batch text processing in DevOps workflows.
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

Editing Streams With sed

Searching text is only one part of the job.

Sometimes you need to transform text: replace an old value, delete noisy lines, print a specific range, or update configuration carefully. You could open a file in an editor, but automation often needs the change to be repeatable.

That is where `sed` helps.

---

What sed Does

`sed` is a stream editor.

It reads text, applies editing instructions, and prints the result. The original file is not changed unless you explicitly ask for in-place editing.

This makes `sed` useful for safe practice because you can preview a change before modifying a file.

---

Why sed Matters In Real Work

Configuration changes are common in engineering.

A team may need to replace an old hostname, update a port, remove a deprecated setting, or adjust a value across many similar files. Doing that by hand is slow and easy to get wrong.

`sed` lets you describe the change as a command.

That command can be reviewed, repeated, tested, and saved in documentation or scripts.

---

The Basic Mental Model

The most common `sed` pattern is substitution.

You tell `sed`: find this text, replace it with that text.

For example, the shape is usually:

`s/old/new/`

The `s` means substitute. The first part is what to find. The second part is what to replace it with. Extra flags can change how the substitution behaves.

---

Delete, Print, Insert, And Replace

`sed` can do more than substitute.

It can delete lines, print only selected lines, insert text before a line, append text after a line, and replace full lines. These actions are useful when you are preparing clean input for another command or making controlled changes to configuration-like files.

The safe habit is simple:

Preview first.

Edit in place only after the output looks correct.

---

What You Will Practice

In this lab, you will create sample files, replace text, delete lines, print selected lines, insert and append text, edit files in place, and use regular expressions in substitutions.

Takeaway:
`sed` helps you make repeatable text changes without manually editing every file.

---

## Task Checklist

- [ ] Create Sample File
- [ ] Basic Substitution
- [ ] Global Substitution
- [ ] Case Insensitive Replace
- [ ] Delete Specific Line
- [ ] Delete by Pattern
- [ ] Delete Range
- [ ] Print Specific Line
- [ ] Print Matching Lines
- [ ] Insert Before Line
- [ ] Append After Line
- [ ] Replace Entire Line
- [ ] In-place Editing
- [ ] Multiple Commands
- [ ] Regex Substitution

---

## Interview Questions

### 1. How would you replace a word across an entire file without modifying the original file?


I would use a substitution approach to replace the target word in the output stream while keeping the original file unchanged

For example using sed 's/error/ERROR/g' file.txt which replaces all occurrences of error with ERROR in the output while leaving the original file intact.

### 2. How would you perform a case-insensitive replacement in a file?


I would apply substitution with a case-insensitive flag so that all variations of the word are replaced regardless of capitalization

For example using sed 's/error/ERROR/gi' file.txt which replaces error, Error, and ERROR consistently across the output.

### 3.  How would you modify a file in place using sed?


I would use in-place editing to apply changes directly to the file while being cautious to avoid data loss

For example using sed -i 's/oldvalue/newvalue/g' config.txt which updates all occurrences within the file and in production scenarios I would typically create a backup before applying such changes.

### 4. How would you delete lines matching a specific pattern from a file?


I would identify the unwanted pattern and remove all lines that match it using deletion logic

For example using sed '/DEBUG/d' app.log which removes all lines containing DEBUG from the output stream or from the file if used with in-place editing.

### 5. How would you print only lines that match a specific pattern using sed?


I would suppress default output and explicitly print only matching lines using pattern-based selection

For example using sed -n '/error/p' app.log which prints only lines containing error and ignores all other lines, making it useful for focused log analysis.





# 12. Stream Editor – sed

> Commands below are for **Linux**. On a Mac, see the note at the end.
> Without `-i`, sed only **shows** the result; the file doesn't change.

---

## 1. Create a sample file for sed practice

```bash
cat > /tmp/sedtest.txt << 'EOF'
Hello World
This is line 2
Testing sed commands
Line 4 contains numbers: 12345
Error: File not found
Warning: Low memory
This is line 7
Last line here
EOF
```

---

## 2. Replace first occurrence of 'line' with 'LINE'

```bash
sed 's/line/LINE/' /tmp/sedtest.txt
```

Replaces only the **first** match on each line.

---

## 3. Replace all occurrences of 'line' with 'LINE'

```bash
sed 's/line/LINE/g' /tmp/sedtest.txt
```

`g` = global: replaces **every** match on each line.

---

## 4. Replace 'error' regardless of case

```bash
sed 's/error/ERROR/I' /tmp/sedtest.txt
```

`I` = ignore case, so `Error`, `error` and `ERROR` all match.

---

## 5. Delete line 3 from the output

```bash
sed '3d' /tmp/sedtest.txt
```

---

## 6. Delete lines containing 'Error'

```bash
sed '/Error/d' /tmp/sedtest.txt
```

---

## 7. Delete lines 2 to 4

```bash
sed '2,4d' /tmp/sedtest.txt
```

---

## 8. Print only line 3

```bash
sed -n '3p' /tmp/sedtest.txt
```

`-n` stops sed from printing every line; `p` prints only the chosen one.

---

## 9. Print lines containing 'numbers'

```bash
sed -n '/numbers/p' /tmp/sedtest.txt
```

Works like `grep numbers`.

---

## 10. Insert text before line 2

```bash
sed '2i\Inserted text' /tmp/sedtest.txt
```

`i` = insert **before** the line.

---

## 11. Append text after line 3

```bash
sed '3a\Appended text' /tmp/sedtest.txt
```

`a` = append **after** the line.

---

## 12. Replace line 5 with new text

```bash
sed '5c\This is the new line 5' /tmp/sedtest.txt
```

`c` = change (replace) the whole line.

---

## 13. Modify file in-place with backup

```bash
sed -i.bak 's/line/LINE/g' /tmp/sedtest.txt
ls /tmp/sedtest.txt*
```

Changes the file for real and saves the original as `sedtest.txt.bak`.

---

## 14. Apply multiple sed commands

```bash
sed -e 's/line/LINE/g' -e 's/Error/ERROR/' /tmp/sedtest.txt
```

Or with `;`:

```bash
sed 's/line/LINE/g; s/Error/ERROR/' /tmp/sedtest.txt
```

---

## 15. Replace all numbers with 'X'

```bash
sed 's/[0-9]/X/g' /tmp/sedtest.txt
```

`[0-9]` = any digit, so `12345` becomes `XXXXX`.

---

## Mac note

| Task | Linux | Mac |
|---|---|---|
| In-place edit | `sed -i 's/a/b/' file` | `sed -i '' 's/a/b/' file` |
| Ignore case (`I`) | Works | Not supported |
| `i\`, `a\`, `c\` | Text on the same line | Text must go on the next line |

Or install the Linux version on Mac: `brew install gnu-sed`, then use `gsed`.
