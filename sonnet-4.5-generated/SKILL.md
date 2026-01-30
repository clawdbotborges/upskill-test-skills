# generate-cron-expressions

Convert natural language time descriptions into valid cron expression syntax.

## Instructions

# Generating Cron Expressions from Natural Language

## Cron Expression Format

Cron expressions use 5 fields: `minute hour day month day-of-week`
- Minute: 0-59
- Hour: 0-23 (24-hour format)
- Day of month: 1-31
- Month: 1-12
- Day of week: 0-7 (0 and 7 are Sunday)

Special characters:
- `*` = any value
- `,` = list of values
- `-` = range of values
- `/` = step values

## Translation Steps

1. **Parse the frequency**: Identify if it's daily, weekly, monthly, yearly, or interval-based
2. **Extract the time**: Convert 12-hour to 24-hour format if needed
3. **Identify day constraints**: Weekdays, specific days, or day-of-week
4. **Map to cron fields**: Fill in each position based on the constraints
5. **Validate**: Ensure the expression is syntactically correct

## Common Patterns

**Every weekday at 9am**
- Time: 9:00 → hour=9, minute=0
- Weekdays: Monday-Friday → day-of-week=1-5
- Result: `0 9 * * 1-5`

**First Monday of each month at midnight**
- Time: midnight → hour=0, minute=0
- First Monday: Use day 1-7 with Monday constraint
- Result: `0 0 1-7 * 1` (runs on Monday within first 7 days)

**Every 15 minutes**
- Interval: */15 in minute field
- Result: `*/15 * * * *`

**Last day of month at 11:30pm**
- Time: 23:30
- Last day: Use `L` in day field (if supported) or day 28-31
- Result: `30 23 28-31 * *`

## Edge Cases

- "Noon" = hour 12, "midnight" = hour 0
- "Weekends" = Saturday and Sunday = `0,6` or `6,0`
- "Every other hour" = `0 */2 * * *`
- "Quarterly" = `0 0 1 */3 *` (first day of every 3rd month)

## Validation Checklist

- All five fields are present
- Values are within valid ranges
- Special characters are used correctly
- Expression matches the intended schedule meaning