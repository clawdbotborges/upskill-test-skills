# natural-language-to-cron

Convert human-readable schedules to cron expressions

## Instructions

# Natural Language to Cron Expression Conversion

## Overview
Convert natural language time descriptions into valid cron expressions (minute hour day month weekday).

## Steps

1. **Parse the time components**
   - Identify time (hour/minute)
   - Identify frequency (daily, weekly, monthly)
   - Identify specific days or dates

2. **Map to cron fields**
   - Minute (0-59)
   - Hour (0-23)
   - Day of month (1-31)
   - Month (1-12)
   - Day of week (0-7, where 0 and 7 are Sunday)

3. **Apply cron syntax**
   - Use `*` for "every"
   - Use `,` for multiple values
   - Use `-` for ranges
   - Use `*/n` for intervals

## Examples

### Example 1: "Every weekday at 9am"
- Time: 9:00 → minute=0, hour=9
- Weekday: Monday-Friday → 1-5
- Result: `0 9 * * 1-5`

### Example 2: "First Monday of each month at midnight"
- Time: midnight → minute=0, hour=0
- First Monday: day 1-7 AND Monday
- Result: `0 0 1-7 * 1`

### Example 3: "Every 30 minutes between 8am and 6pm"
- Every 30 min: `*/30`
- Hours: 8-18 (6pm = 18:00)
- Result: `*/30 8-18 * * *`

## Best Practices
- Validate the final expression
- Handle edge cases (e.g., "noon" = 12:00)
- Consider timezone implications
- Test with a cron expression validator