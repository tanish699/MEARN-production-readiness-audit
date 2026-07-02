# React — Development Mode Audit & Responsiveness Checklist

Use this checklist **while the app is running locally in development mode** (`npm run dev` / `yarn dev`), before any build or deployment. The goal is to catch bugs, console noise, layout breaks, and dev-only issues early — while they're cheapest to fix.

For every item found, record:

- What the issue is
- Severity (Critical / High / Medium / Low)
- File / component location
- Steps to reproduce
- Recommended fix

---

## 1. Dev Server & Console Health

Check:

- App boots with zero errors in terminal
- App boots with zero errors in browser console
- No unhandled warnings (React key warnings, prop-type warnings, deprecation notices)
- No repeated/duplicate console warnings on every render
- React DevTools shows no unexpected re-render storms
- Fast Refresh / HMR works without full page reloads on every save
- No "Maximum update depth exceeded" or infinite loop warnings
- No React Strict Mode double-invocation side effects (e.g., duplicate API calls, duplicate state updates)
- No hydration mismatch warnings (if using SSR/SSG frameworks)

---

## 2. Responsive & Cross-Device Testing

Test at minimum these breakpoints (adjust to your design system):

- Mobile small: 320px–375px
- Mobile large: 390px–428px
- Tablet portrait: 768px
- Tablet landscape: 1024px
- Laptop: 1280px–1440px
- Desktop large: 1920px+

Check at each breakpoint:

- No horizontal scroll / overflow
- No text truncation or overlap
- No broken or overlapping components
- Touch targets ≥ 44x44px on mobile
- Navigation collapses/expands correctly (hamburger menu, drawers)
- Images scale correctly, no distortion or cropping issues
- Forms remain usable (inputs not cut off, buttons reachable)
- Tables/grids either scroll horizontally or reflow on small screens
- Modals/dialogs fit within viewport on mobile
- Sticky/fixed elements don't overlap content or the keyboard on mobile
- Orientation change (portrait ↔ landscape) doesn't break layout
- Safe-area insets respected on notched devices (iOS)
- Font sizes remain legible without manual zoom

Also check:

- Browser zoom 50%–200% doesn't break layout
- Windows resizing (drag browser edge) doesn't cause layout thrashing

---

## 3. Component Behavior in Dev Mode

Check:

- Components render correctly on first load (no flash of unstyled/wrong content)
- Conditional rendering logic behaves correctly across all states (loading, empty, error, success)
- Props drilling doesn't cause stale or undefined values
- Default props / fallback values behave correctly when data is missing
- Dynamic lists render with stable, unique keys (not array index where order can change)
- Controlled inputs don't lose focus or cursor position on re-render
- Nested routes/layouts render correctly without flicker

---

## 4. State & Data Debugging

Check:

- Redux DevTools / React Query DevTools show expected action flow and cache state
- No stale state left over after navigating away and back
- Local component state resets correctly when it should (e.g., form reset after submit)
- Global state doesn't leak between unrelated views/users
- API loading/error/success states all visually verified by triggering each manually (throttle network, force errors)
- Optimistic updates roll back correctly on failure

---

## 5. Network Tab Review (Dev)

Check:

- No duplicate API calls firing on mount
- No unnecessary re-fetching on every keystroke (missing debounce)
- No requests firing before required auth/session state is ready
- No requests left pending indefinitely (missing timeout/cancellation)
- Correct API base URL is used for the dev environment (not accidentally pointing to production)
- No mixed content warnings (HTTP calls from HTTPS dev tunnel, etc.)

---

## 6. Interaction & Form Testing

Check:

- All buttons are clickable and provide feedback (hover/active/disabled states)
- Form validation triggers correctly on blur/submit
- Error messages are clear and tied to the correct field
- Double-clicking submit doesn't cause duplicate submissions
- Keyboard-only navigation works (Tab, Enter, Escape, Arrow keys where relevant)
- Copy/paste works correctly in inputs
- Autofill doesn't break styling or validation
- File upload inputs show progress/errors correctly

---

## 7. Visual & Layout Bugs

Check:

- No layout shift (CLS) when images/fonts load
- No flash of unstyled content (FOUC)
- Z-index stacking is correct across modals, tooltips, dropdowns, toasts
- Animations/transitions run smoothly, no jank
- Dark mode (if supported) renders correctly across all components
- Loading skeletons match final content dimensions (no jump on load)

---

## 8. Memory Leak Detection (Dev Tools Profiler)

Check using React DevTools Profiler + Chrome Memory tab:

- Navigating between pages repeatedly doesn't cause memory usage to climb indefinitely
- Event listeners are removed on component unmount
- Timers/intervals are cleared on component unmount
- Subscriptions (WebSocket, RxJS, observers) are cleaned up on unmount
- No "setState on unmounted component" warnings
- Detached DOM nodes don't accumulate after repeated mount/unmount cycles

---

## 9. Accessibility Quick Pass (Dev)

Check:

- Tab order follows a logical visual sequence
- All interactive elements are reachable via keyboard
- Screen reader announces page changes/route transitions (via axe DevTools or similar)
- Color contrast passes on all text/background combinations
- Images have meaningful `alt` text (or empty `alt=""` for decorative images)
- Form inputs have associated `<label>` elements

---

## 10. Development Mode Report

Summarize findings:

### Console/Runtime Issues Found
List all warnings/errors with location and fix.

### Responsive Issues Found
List all breakpoint-specific bugs with screenshots/description.

### Memory Leak Issues Found
List any leak sources identified.

### Blocking Issues (must fix before moving to build/QA)


### Non-Blocking Issues (can be tracked for later)


### Dev-Mode Readiness Score
Rate out of 10 with justification — is this build stable enough to proceed to a production audit?
