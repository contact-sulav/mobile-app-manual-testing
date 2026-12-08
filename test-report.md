# QA Test Report — ConnQ Mobile Application

## 1. Project information

- **Application:** ConnQ Mobile Application
- **Tester:** Sulav Chaudhary
- **Testing date recorded in source:** 22 June 2026
- **Testing types:** Functional, smoke, positive, negative, and UI/UX testing

## 2. Test scope

The objective was to validate core application functionality and identify functional defects, validation issues, navigation problems, and UI/UX inconsistencies. The recorded scope includes Authentication, Wallet Management, Card Management, Profile Management, Notifications, Feedback, Referral and Rewards, and Billing/Payment Upload.

## 3. Test environment

| Item | Environment |
|---|---|
| Device | Redmi Note 13 Pro |
| OS | Android 16 |
| App version | 1.0.5 |
| Network | Wi-Fi |

## 4. Test execution summary

The original summary report states:

| Metric | Count |
|---|---:|
| Test cases designed | 62 |
| Test cases executed | 62 |
| Passed | 47 |
| Failed | 15 |
| Pass percentage | 75.8% |
| Fail percentage | 24.2% |

**Data-quality note:** The detailed test-case sheet currently contains 45 rows explicitly marked Pass, 15 marked Fail, and 2 rows with no status (TC_052 and TC_056). The summary's 47-pass total appears to count the two blank-status rows as passed, but that is not confirmed by the source. Verify the original execution record and update the statuses before presenting the figures as final.

## 5. Defect summary

| Severity | Number of defects |
|---|---:|
| High | 7 |
| Medium | 8 |
| Low | 0 |
| **Total** | **15** |

## 6. Major observations

- Invalid email input can advance to the OTP screen, and a raw backend error may be displayed.
- A deleted account can reportedly sign in again using its associated Google account.
- Website links fail to open from the card.
- Edit Card accepts invalid values without appropriate validation.
- The OTP/account-creation flow reportedly completes without tapping Verify Code.
- Wallet changes are not always reflected immediately.
- The Field of Interest / Work value is not persisted after reopening the card.

## 7. Suggestions for improvement

- Add clear validation for sign-up and Edit Card fields.
- Validate social URLs against the selected platform and enforce the configured maximum number of links.
- Ensure deleted accounts cannot authenticate again where account-deletion rules require revocation.
- Refresh wallet/card state immediately after changes.
- Persist all edited card fields consistently.
- Provide clear success and failure feedback.
- Keep feedback submission within the intended in-app flow.
- Correct OTP verification and back-navigation behaviour.
- Run regression testing after fixes, especially on Authentication, Edit Card, and Wallet modules.

## 8. Overall assessment

The recorded testing identified defects affecting authentication, input validation, navigation, card management, and user feedback. The source report highlights Edit Card and Sign-Up for further attention. A regression cycle is recommended after fixes.

## 9. Attachments

- Test cases: `../ConnQ-Mobile-App/test-cases.csv`
- Defect register: `../ConnQ-Mobile-App/bug-report.csv`
