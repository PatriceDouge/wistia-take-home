# Duration Discrepancy Fix - Event Analytics Pages

## Issue Summary

The Registration, Webinar Recap, and Audience pages display different durations for the same event:

**Example 1:**
- Registration: 44:50
- Webinar Recap: 44:48
- Audience: 44:47
- Expected: 45:00 (based on 9:30 AM - 10:15 AM)

**Example 2:**
- Registration: 51:56
- Recap: 47:10
- Audience: 47:09

## Root Causes

### 1. Inconsistent Data Sources
Different pages are likely calculating duration from different data sources:
- **Registration page**: May use `event.scheduled_duration` or `event.ended_at - event.started_at`
- **Webinar Recap**: May use `recording.duration` from the media file
- **Audience page**: May use aggregated engagement data (`MAX(engagement.timestamp) - MIN(engagement.timestamp)`)

### 2. Rounding Inconsistencies
The `formatTime` utility function applies rounding, but if different pages:
- Round at different stages (before vs after calculations)
- Use different rounding methods (floor vs round vs ceil)
- Apply rounding to different precision levels (seconds vs milliseconds)

This creates cumulative errors of 2-3 seconds.

### 3. Timezone or Boundary Issues
Some calculations may be:
- Using inclusive vs exclusive time boundaries
- Handling timezone conversions inconsistently
- Including/excluding pre-event or post-event buffers

## Recommended Solution

### Step 1: Create a Single Source of Truth

Create a centralized duration calculation service/utility:

```javascript
// services/eventDurationService.js

/**
 * Calculates the canonical event duration
 * @param {Object} event - Event object with timing data
 * @returns {number} Duration in seconds (unrounded)
 */
export function getEventDuration(event) {
  // Use scheduled times as the source of truth
  // These should be stored in UTC and be consistent across all pages
  const startTime = new Date(event.scheduled_start_at);
  const endTime = new Date(event.scheduled_end_at);
  
  // Return duration in seconds (as a float, don't round yet)
  return (endTime - startTime) / 1000;
}

/**
 * Formats duration consistently across all pages
 * @param {number} totalSeconds - Duration in seconds (can be float)
 * @returns {string} Formatted duration as "MM:SS"
 */
export function formatEventDuration(totalSeconds) {
  // Round ONCE at the end, not during intermediate calculations
  const roundedSeconds = Math.round(totalSeconds);
  
  const minutes = Math.floor(roundedSeconds / 60);
  const seconds = roundedSeconds % 60;
  
  return `${minutes}:${String(seconds).padStart(2, '0')}`;
}

/**
 * Gets formatted event duration - use this everywhere
 * @param {Object} event - Event object
 * @returns {string} Formatted duration as "MM:SS"
 */
export function getFormattedEventDuration(event) {
  const durationInSeconds = getEventDuration(event);
  return formatEventDuration(durationInSeconds);
}
```

### Step 2: Update All Three Pages

Replace the existing duration calculation in each page with the centralized utility:

#### Registration Page
```javascript
// Before:
const duration = formatTime(event.duration); // ❌ Wrong source

// After:
import { getFormattedEventDuration } from '@/services/eventDurationService';
const duration = getFormattedEventDuration(event); // ✅ Consistent
```

#### Webinar Recap Page
```javascript
// Before:
const duration = formatTime(recording.length); // ❌ Wrong source

// After:
import { getFormattedEventDuration } from '@/services/eventDurationService';
const duration = getFormattedEventDuration(event); // ✅ Consistent
```

#### Audience Page
```javascript
// Before:
const duration = formatTime(analytics.totalDuration); // ❌ Wrong source

// After:
import { getFormattedEventDuration } from '@/services/eventDurationService';
const duration = getFormattedEventDuration(event); // ✅ Consistent
```

### Step 3: Ensure Data Consistency

Make sure all three pages receive the same `event` object with:
- `scheduled_start_at` (ISO 8601 UTC timestamp)
- `scheduled_end_at` (ISO 8601 UTC timestamp)

If using GraphQL, ensure all three pages query the same fields:

```graphql
fragment EventDurationFields on Event {
  id
  scheduled_start_at
  scheduled_end_at
}
```

### Step 4: Update Tests

Add tests to ensure consistency:

```javascript
describe('Event Duration Consistency', () => {
  const mockEvent = {
    scheduled_start_at: '2026-03-26T09:30:00Z',
    scheduled_end_at: '2026-03-26T10:15:00Z',
  };

  it('should calculate duration as 45:00', () => {
    const duration = getFormattedEventDuration(mockEvent);
    expect(duration).toBe('45:00');
  });

  it('should round 44.4 seconds to 44 seconds', () => {
    const formatted = formatEventDuration(44.4);
    expect(formatted).toBe('0:44');
  });

  it('should round 44.5 seconds to 45 seconds', () => {
    const formatted = formatEventDuration(44.5);
    expect(formatted).toBe('0:45');
  });

  it('should round 44.6 seconds to 45 seconds', () => {
    const formatted = formatEventDuration(44.6);
    expect(formatted).toBe('0:45');
  });
});
```

## Alternative: If You Need Different Durations

If the three pages **intentionally** need to show different types of duration:

1. **Make it explicit in the UI**:
   - Registration: "Scheduled Duration: 45:00"
   - Recap: "Recording Duration: 44:48"
   - Audience: "Active Engagement: 44:47"

2. **Use different utility functions**:
   ```javascript
   getScheduledDuration(event)  // For Registration
   getRecordingDuration(event)  // For Recap
   getEngagementDuration(event) // For Audience
   ```

3. **Document why they differ** in code comments and user tooltips

## Implementation Checklist

- [ ] Create `eventDurationService.js` with centralized calculation
- [ ] Update Registration page to use new service
- [ ] Update Webinar Recap page to use new service
- [ ] Update Audience page to use new service
- [ ] Ensure all pages query the same event fields
- [ ] Add unit tests for duration calculation
- [ ] Add integration tests across all three pages
- [ ] Update GraphQL schema/resolvers if needed
- [ ] Deploy and verify on staging with test events
- [ ] Monitor production for consistency

## Files to Investigate in Your Codebase

Look for these patterns in your actual `home.wistia.com` codebase:

1. **Routes/Components**:
   - `**/event-analytics/registration*`
   - `**/event-analytics/recap*` or `**/webinar-recap*`
   - `**/event-analytics/audience*`

2. **Duration calculations**:
   - Search for: `duration`, `formatTime`, `runtime`, `length`
   - Look for: `Math.round`, `Math.floor`, `Math.ceil`

3. **GraphQL queries**:
   - Search for queries that fetch event data
   - Look for fields like: `duration`, `startedAt`, `endedAt`, `scheduledStart`, `scheduledEnd`

4. **API endpoints**:
   - `/api/events/:id/analytics`
   - `/api/events/:id/registration`
   - `/api/events/:id/recap`

## Testing the Fix

After implementing, test with these events:
- Event ID: `z6q65z249r` (small discrepancy case)
- Event ID: `4scv9mevbk` (large discrepancy case)

Verify all three pages show identical durations.
