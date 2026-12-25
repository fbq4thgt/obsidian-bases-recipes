# Obsidian Bases formula recipes

Copy-paste formulas and filters for Obsidian's core **Bases** plugin: dates, numbers, text, lists and filters, plus the pitfalls that silently break a view. No community plugins.

Every formula below was run on sample notes in Obsidian 1.15.1 (December 2026) and compared with the expected result.

> The full cookbook vault (live demo tables for every recipe, sample data, two templates) is a free download: [Bases Formula Cookbook](https://maxpaxel.gumroad.com/l/rhqyyq?utm_source=github&utm_medium=readme&utm_campaign=OBS-109-github).

## How to use a formula

1. Open your base, click **Properties** → **Add formula**.
2. Paste the formula and replace the property names (`start`, `due`, `price` …) with yours.
3. Name the column and save.

## Dates

### Date plus 30 days

```
(date(start) + "30d").format("YYYY-MM-DD")
```

Add durations as strings: "30d", "2w", "1M".

### Days between two date properties

```
((number(date(end)) - number(date(start))) / 86400000).round(0)
```

Works for any two dates on the same note.

### Days since a date (short form)

```
(today() - date(start)).days.round(0)
```

Subtracting dates gives a Duration; .days then .round(0). Without round() you get decimals across a daylight-saving change.

### Days since a date

```
((number(today()) - number(date(start))) / 86400000).round(0)
```

number() turns a date into milliseconds; divide by 86,400,000 for days.

### Days until a deadline

```
((number(date(due)) - number(today())) / 86400000).round(0)
```

Negative means the deadline has passed.

### Last modified date of the note

```
file.mtime.format("YYYY-MM-DD")
```

file.ctime works the same way for the creation date.

### Month and year label

```
date(start).format("MMMM YYYY")
```

format() uses Moment.js tokens.

### Overdue label

```
if(date(due) < today() && status != "done", "overdue", "")
```

Combine a date test and a status test with &&.

### Weekday name

```
date(start).format("dddd")
```

dddd = full weekday name, ddd = short.

### Year of a date

```
date(start).format("YYYY")
```

format("YYYY") gives the year as text.

## Numbers

### Price band

```
if(price >= 10, "premium", if(price > 0, "standard", "free"))
```

Nest if() for more than two cases.

### Price times quantity, 2 decimals

```
(price * qty).toFixed(2)
```

toFixed(2) always shows two decimals.

### Progress in percent

```
if(total > 0, (done / total * 100).round(0) + "%", "-")
```

The if() guards against dividing by zero.

### Star rating

```
if(rating, "★".repeat(rating), "unrated")
```

A missing property counts as false in if().

### Text progress bar

```
"■".repeat(if(total > 0, (done / total * 10).round(0), 0)) + "□".repeat(10 - if(total > 0, (done / total * 10).round(0), 0))
```

repeat() builds a 10-step bar.

## Text and lists

### Capitalised status

```
status.title()
```

title() capitalises each word.

### Does a list contain a value

```
if(authors.contains("Ana"), "yes", "no")
```

contains() checks one exact value in a list.

### Does the note have a tag

```
if(file.hasTag("book"), "yes", "no")
```

hasTag() checks the tags of the note.

### Folder of the note

```
file.folder
```

Handy for grouping across folders.

### Length of the file name

```
file.name.length
```

file.name is the note name without the .md extension.

### List as text

```
authors.join(", ")
```

join() turns a list property into one string.

### Number of list items

```
authors.length
```

length works on lists and strings.

## Filter recipes

### Due in the next 30 days

```yaml
filters:
  and:
    - 'date(due) >= today()'
    - 'date(due) <= today() + "30d"'
```

Two conditions in an and-list.


### Either condition (or)

```yaml
filters:
  or:
    - 'status == "waiting"'
    - 'rating >= 5'
```

An or-list matches if any line is true.


### Missing or below a value

```yaml
filters:
  or:
    - 'rating.isEmpty()'
    - 'rating < 5'
```

Use isEmpty() in an or-list instead of !property.


### Notes with a tag

```yaml
filters:
  and:
    - 'file.hasTag("book")'
```

Tag filters need no folder.


### Overdue and not done

```yaml
filters:
  and:
    - 'date(due) < today()'
    - 'status != "done"'
```

The classic task-list filter.


### Property missing or empty

```yaml
filters:
  and:
    - 'rating.isEmpty()'
```

isEmpty() is true for missing properties too.


### Started this year

```yaml
filters:
  and:
    - 'date(start).year == today().year'
```

Compare parts of dates with .year / .month.


## Pitfalls

### !property drops notes without the property

```
filters: {"and": ["!rating || rating < 5"]}
```

**What happens.** The note without a rating is missing from the result.

What we saw in the test run (Verified in Obsidian 1.15.1 on 2026-12-17):


**Fix:** use Missing or below a value instead.

This trap is reproduced by the cookbook's own test on every release, so if a future Obsidian version fixes it, this note will be updated.

### Day counts with decimals

```
(today() - date(start)).days
```

**What happens.** Across a daylight-saving change one day is 23 or 25 hours, so you get values like 184.04.

What we saw in the test run (Verified in Obsidian 1.15.1 on 2026-12-17):

| Note | Result |
|---|---|
| Alpha | 46 |
| Beta | 185.04166666666666 |
| Gamma | 351 |

**Fix:** use Days since a date (short form) instead.

This trap is reproduced by the cookbook's own test on every release, so if a future Obsidian version fixes it, this note will be updated.

### round() directly on a date difference

```
(today() - date(start)).round(0)
```

**What happens.** Error: Cannot find function "round" on type Duration.

What we saw in the test run (Verified in Obsidian 1.15.1 on 2026-12-17):

| Note | Result |
|---|---|
| Alpha | Cannot find function "round" on type Duration |
| Beta | Cannot find function "round" on type Duration |
| Gamma | Cannot find function "round" on type Duration |

**Fix:** use Days since a date (short form) instead.

This trap is reproduced by the cookbook's own test on every release, so if a future Obsidian version fixes it, this note will be updated.

## More

- Free: [Bases Formula Cookbook vault](https://maxpaxel.gumroad.com/l/rhqyyq?utm_source=github&utm_medium=readme&utm_campaign=OBS-109-github) – every recipe with a live demo table.
- Free: [Year Planner 2027](https://maxpaxel.gumroad.com/l/dxblct?utm_source=github&utm_medium=readme&utm_campaign=OBS-106-github) – year review, goals by quarter, habit counts, built on Bases.
- Paid vaults that use these formulas in complete systems (second brain, study, freelance, money, creator): [Hektars Obsidian vaults](https://maxpaxel.gumroad.com/?utm_source=github&utm_medium=readme&utm_campaign=hektars-github).

Disclosure: the links above are my own products. The recipes in this README are MIT-licensed (see LICENSE). Text written with AI assistance; formulas verified in Obsidian.
