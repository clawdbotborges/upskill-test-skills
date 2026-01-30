# generate-cron-expressions

Convert natural language time descriptions into valid cron expressions.

## Instructions

# Generate Cron Expressions from Natural Language

## Overview
Convert human-readable time descriptions into valid cron expressions using the format: `minute hour day month day-of-week`.

## Cron Format Reference
- **Minute**: 0-59
- **Hour**: 0-23 (24-hour format)
- **Day of month**: 1-31
- **Month**: 1-12
- **Day of week**: 0-7 (0 and 7 = Sunday)

## Step-by-Step Process

1. **Parse the time**: Extract hour and minute from phrases like "9am", "midnight", "noon"
   - 9am = hour 9, minute 0
   - midnight = hour 0, minute 0
   - noon = hour 12, minute 0

2. **Identify frequency pattern**: Look for keywords:
   - "every day" = `* * * * *`
   - "weekdays" = `* * * * 1-5`
   - "weekends" = `* * * * 0,6`
   - "Monday" = `* * * * 1`

3. **Handle special cases**:
   - "first Monday" = `* * 1-7 * 1` (day 1-7 AND Monday)
   - "last day of month" = `* * L * *` (if supported) or calculate

4. **Combine components**: Replace wildcards with parsed values

## Examples

**"Every weekday at 9am"**
- Time: 9am = minute 0, hour 9
- Pattern: weekdays = day-of-week 1-5
- Result: `0 9 * * 1-5`

**"First Monday of each month at midnight"**
- Time: midnight = minute 0, hour 0
- Pattern: first Monday = day 1-7, day-of-week 1
- Result: `0 0 1-7 * 1`

**"Every day at 2:30pm"**
- Time: 2:30pm = minute 30, hour 14
- Pattern: every day = all wildcards except time
- Result: `30 14 * * *`

## Validation
Always verify the generated cron expression makes logical sense for the given natural language input.