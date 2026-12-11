# HCMUT Toolkit (v2.0.3)

Chrome Manifest V3 toolkit for HCMUT students: MyBK course registration queue, smart timetable planner, dual SSO session keep-alive, and opt-in BK-LMS enhancements.

## Key Features

- **MyBK Registration Queue & Nested `+ Hoặc` Alternatives:** Supports new registration, group switching, cancel-and-register, and course cancellation with staggered retries, configurable concurrency (`1–50`), and symmetric OR-group fallback trees where the first completed alternative skips the rest.
- **Smart Schedule Planner & Course Lookup:** Interactive weekly timetable grid with a built-in + additive course dictionary, live MyBK course/group search, week-mask conflict checks, candidate group previews, and one-click queue insertion.
- **Opt-In BK-LMS Enhancements (`lms.hcmut.edu.vn`):** Multi-layer charcoal dark mode with distinct element contrast and Filepicker/CodeRunner table coverage, homepage redirect to `/my/courses.php`, optional `My courses` tab hiding, VS Code-styled question code highlighting, silent on-visit CAS session sync, single-page quiz merging, and `theme_academi` message drawer reliability fixes (all 5 BK-LMS enhancement toggles default **OFF**).
- **Dual Keep-Alive & Zero-Click Auto-Login:** Optional 4-minute background session keep-alive for MyBK (`dangKyMonHocForm.action`) and BK-LMS (`/my/courses.php`), single-flight CAS SSO synchronization, optional local auto-login with instant `/app/login` bypass, save-time background login warmup, 1-failure lockout guard, desktop notifications, popout window mode, smooth View Transition dark/light themes, and **zero webpage script injection on `mybk.hcmut.edu.vn/dkmh/*`**.

## Privacy & License

All user data stays locally in your browser (`chrome.storage.local`) with zero third-party data collection, analytics, `chrome.cookies` API access, or external tracking. Released under the MIT License.

- Privacy Policy: https://oxazite.github.io/hcmut-toolkit/privacy.html
