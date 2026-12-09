# HCMUT Toolkit

Chrome Manifest V3 toolkit for HCMUT students: MyBK course registration queue, smart timetable planner, dual SSO session keep-alive, and BK-LMS enhancements.

## Key Features

- **MyBK Registration Queue & Nested `+ Hoặc` Alternatives:** Supports new registration, group switching, cancel-and-register, and course cancellation with staggered retries, configurable concurrency (`1–50`), and symmetric OR-group fallback trees where the first completed alternative skips the rest.
- **Smart Schedule Planner & Course Lookup:** Interactive weekly timetable grid with a built-in + additive course dictionary, live MyBK course/group search, week-mask conflict checks, candidate group previews, and one-click queue insertion.
- **BK-LMS Enhancements (`lms.hcmut.edu.vn`):** Clean CSS-variable dark mode, direct redirect from `/` to `/my/courses.php`, optional `My courses` tab hiding, Ace/VS Code question code syntax highlighting, silent on-visit CAS session sync, and opt-in all-questions-on-one-page quiz mode.
- **Dual Keep-Alive & Lockout-Safe CAS Auto-Login:** Optional 4-minute background session keep-alive for both MyBK `/dkmh` and BK-LMS, single-flight CAS SSO synchronization, optional local auto-login with a 1-failure lockout guard, desktop notifications, popout window mode, and **zero webpage script injection on `mybk.hcmut.edu.vn`**.

## Privacy Policy

All user data stays locally in your browser (`chrome.storage.local`) with zero third-party data collection, analytics, cookies API access, or external tracking.

- Privacy Policy: https://oxazite.github.io/hcmut-toolkit/privacy.html
