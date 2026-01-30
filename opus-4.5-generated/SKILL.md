# generate-cron-expressions

Convert natural language scheduling descriptions into valid cron expressions

## Instructions

# Generating Cron Expressions from Natural Language

This skill teaches you to translate human-readable schedule descriptions into valid cron syntax.

## Cron Format Overview

A cron expression has 5 fields:
```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, Sunday=0)
│ │ │ │ │
* * * * *
```

## Key Symbols

- `*` = any value
- `,` = list separator (1,3,5)
- `-` = range (1-5)
- `/` = step values (*/15 = every 15)

## Step-by-Step Process

1. **Identify the time** - Extract hour and minute from the description
2. **Identify frequency** - Daily, weekly, monthly, or specific intervals
3. **Identify constraints** - Specific days, weekdays only, particular dates
4. **Map to fields** - Translate each component to the correct cron field

## Common Patterns

| Natural Language | Cron Expression |
|------------------|------------------|
| Every minute | `* * * * *` |
| Every hour | `0 * * * *` |
| Every day at midnight | `0 0 * * *` |
| Every weekday (Mon-Fri) | `0 0 * * 1-5` |
| Every weekend | `0 0 * * 0,6` |

## Examples

**Example 1:** "Every weekday at 9am"
- Time: 9:00 AM → minute=0, hour=9
- Constraint: weekdays → day of week=1-5
- Result: `0 9 * * 1-5`

**Example 2:** "First Monday of each month at midnight"
- Time: midnight → minute=0, hour=0
- Day: first 7 days AND Monday → day=1-7, dow=1
- Result: `0 0 1-7 * 1`

**Example 3:** "Every 15 minutes during business hours"
- Time: every 15 min → minute=*/15
- Hours: 9am-5pm → hour=9-17
- Result: `*/15 9-17 * * *`

## Validation Tips

- Ensure hours use 24-hour format (0-23)
- Remember Sunday can be 0 or 7 depending on system
- For "first X of month" patterns, combine day-of-month range with day-of-week
- Test edge cases like month boundaries and leap years