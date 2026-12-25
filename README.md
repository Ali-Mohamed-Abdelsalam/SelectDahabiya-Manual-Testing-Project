# Select Dahabiya – Manual Testing Project

### Project Overview

This repository documents the manual QA testing performed on **Select Dahabiya**, a multilingual (six languages) booking-request website for Nile dahabiya cruises, with customer accounts and an administration dashboard for managing bookings, finance and website content.

The project focused on evaluating the website's core functionality and user experience through structured test case design, manual execution, and bug reporting.

**Project Details**

| Information | Details |
|---|---|
| Website | [Select Dahabiya](https://selectdahabiya.com/) |
| Developed By | [Deviora Studio](https://deviorastudio.com/) |
| Tested By | Ali Mohamed Abdelsalam |
| Testing Type | Manual Testing |
| Date | December 2026 |

---

## 1. Testing Scope

The testing process covered the main website modules and user interactions to validate their functionality against expected behavior.

| Testing Area | Coverage |
|---|---|
| Navigation & Languages | Header, footer and page links, WhatsApp links, 404 page, and the six languages, including Arabic right to left |
| Journeys & Content | Home page, trip filters and comparison, journey pages, photos and data, gallery, About, and Guest Assistance |
| Booking & Contact | The four-step booking request and the contact form, including input validation |
| Customer Account | Registration, email confirmation, sign in, password reset, profile, booking requests, quotations, and change requests |
| Dashboard – Bookings & Operations | Sign in, bookings, approvals, quotations, customers, partners, boats, trips, and schedules |
| Dashboard – Finance & Documents | Currencies, transactions, expenses, payment schedules, financial reports, and documents |
| Dashboard – Website & System | Email Center, website content, Guest Assistance FAQ, staff accounts, roles, and settings |

---

## 2. Test Execution Summary

A total of **205 manual test cases** were documented and executed. Three bugs were found in the first run. After they were fixed, the failed test cases were executed again.

| Metric | First Run | After Retest |
|---|---:|---:|
| Total Test Cases | 205 | 205 |
| Executed | 205 | 205 |
| Passed | 202 | **205** |
| Failed | 3 | **0** |
| Not Executed | 0 | 0 |
| Execution Rate | 100% | 100% |
| Pass Rate | 98.54% | **100%** |
| Fail Rate | 1.46% | **0%** |

*In the retest, the 3 failed test cases were executed again and the main pages were checked; the other 202 test cases keep their first-run result.*

**Overall Result:** The first run found 3 bugs (202 of 205 passed). The bugs were fixed, and after the retest **all 205 test cases passed, giving a 100% pass rate**.

---

## 3. Bug Reporting & Key Findings

The testing process recorded **3 failed test cases**, documented separately in the Bug Report with their screenshots in the Bug Evidence folder.

| Bug ID | Area | Reported Finding | Status |
|---|---|---|---|
| BUG_001 | Booking Form | An empty phone number shows "Please enter a valid phone number." instead of "Please complete this field." | ✅ Fixed |
| BUG_002 | Dashboard – Currencies | Adding a currency that already exists shows the code text "err.currency_exists" instead of a clear message | ✅ Fixed |
| BUG_003 | Dashboard – Guest Assistance FAQ | The questions don't appear under their categories, and a new question can't be completed | ✅ Fixed |

---

## 4. Retesting

After the development team fixed the three bugs, the failed test cases were executed again to confirm the fixes, and the main pages were checked to make sure nothing else broke. The results are in the Retest folder, the screenshots are in the Retest Evidence folder, and the summary is in the Retest Report (PDF).

| Bug ID | Test Case | First Run | Retest |
|---|---|---|---|
| BUG_001 | TC_070 | Fail | Pass |
| BUG_002 | TC_169 | Fail | Pass |
| BUG_003 | TC_188 | Fail | Pass |

**Retest Result:** All three bugs are fixed. Empty fields in the booking form now show "Please complete this field.", adding an existing currency shows a clear message, and the Guest Assistance FAQ page lists every question under its category. **205 out of 205 test cases passed (100%)**, with no open bugs.

---

## 5. Project Deliverables

The repository contains the following testing documents:

| Folder | Document | Description |
|---|---|---|
| Test-Cases | Test Cases (Excel) | Documented test scenarios, expected results, and execution status |
| Bug-Reports | Bug Report (Excel) | Reported failures, reproduction details, and testing observations |
| Bug-Evidence | Screenshots | Screenshots of the reported bugs |
| Final-Report | Final QA Report (PDF) | Project overview, testing metrics, key findings, and final conclusion |
| Retest | Retest Test Cases (Excel) | Test cases executed again after the reported bugs were fixed |
| Retest-Evidence | Screenshots | Screenshots of the retested cases after the fixes |
| Retest-Report | Retest Report (PDF) | Retest summary: the fixed bugs, first run vs retest results, and the 100% final pass rate |

These documents provide a complete record of the manual testing activities performed during the project.

---

## 6. Testing Techniques & Tools

**Testing Techniques**
- Functional Testing
- UI Testing
- Input Validation Testing
- Positive & Negative Testing
- Test Case Design & Execution
- Bug Reporting
- Retesting

**Tools Used**
- Microsoft Excel – Test case management and bug documentation
- PDF – Final testing report and retest report

---

## 7. Conclusion

Manual testing was completed with **205 executed test cases** and a **100% execution rate**.

The first run found **3 bugs**: the empty phone number message in the booking form, the code text in the dashboard Currencies page, and the missing questions in the dashboard Guest Assistance FAQ page (98.54% pass rate). The bugs were reported, **fixed by the development team, and confirmed in the retest**. The final result is **205 of 205 test cases passed: a 100% pass rate with no open bugs**. All findings and results are documented in the attached testing deliverables.

---

### Tested By

**Ali Mohamed Abdelsalam**

Junior Software Tester | CS & AI Student – Capital University (formerly Helwan University)

[LinkedIn](https://www.linkedin.com/in/ali-mohamed-abdelsalam/) | [GitHub](https://github.com/Ali-Mohamed-Abdelsalam)

*December 2026*
