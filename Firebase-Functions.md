# Custom Endpoints

All endpoints have JSON API.

## `registerEhrid`

Creates a new registration, saved to [`registrations` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#registrations).

Input:
* `platform` (string; android/ ios)
* `platformVersion` (string; system version, e.g. 10.0.4)
* `manufacturer` (string; phone manufacturer, e.g. Samsung)
* `model` (string; phone model, e.g. Galaxy S7)
* `locale` (string; phone language, e.g. cs_CZ)

Output:
* `ehrid` (string; created eHRID)

## `isEhridActive`

Checks if eHRID exists.

Input:
* `ehrid` (string; eHRID)

Output:
* `active` (boolean)

## `provideVerificationCode`

Generates a new verification code ([VC](https://github.com/covid19cz/erouska-backend/wiki#terminology)). Stores the VC, stores any provided diagnostic information as VS-metadata, and sends the VC back. Saved to [`verificationcodes` collection](https://github.com/covid19cz/erouska-backend/wiki/Database/#verificationcodes).

Input:
* `vsmetadata` (object; VS-metadata (diagnostic info): per https://developers.google.com/android/exposure-notifications/verification-system 

Output:
* `verificationCode` (string, [VC](https://github.com/covid19cz/erouska-backend/wiki#terminology))

## `registerNotification`

In the [`registrations` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#registrations), changes the value of `lastNotificationStatus` attribute to `sent` and the value of `lastNotificationUpdatedAt` attribute to `CURRENT_TIMESTAMP` for a given `eHRID`.

Input:
* `eHRID` (string; eHRID)
* `IP` (string; IP)

# Other Functions

## `increaseEhridAttemptsCount`

Following each [`registerNotification`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#registerNotification), increases by 1 the `attemptCount` attribute in the [`dailyNotificationAttemptsEhrid` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptsEhrid) for `date` = `TODAY` and `eHRID` = eHRID which requested the `registerNotification` function (`requestingEhrid`). If no entry where `date` = `TODAY` and `eHRID` = `requestingEhrid` exists, creates new entry where `date` = `TODAY`, `attemptCount` = 1, `eHrid` = `requestingEhrid`.

Input:
* `requesting eHRID` (string; eHRID)

## `increaseIPAttemptsCount`

Following each [`registerNotification`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#registerNotification), increases by 1 the `attemptCount` attribute in the [`dailyNotificationAttemptsIP` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptsIP) for `date` = `TODAY` and `IP` = IP which requested the `registerNotification` function (`requestingIP`). If no entry where `date` = `TODAY` and `IP` = `requestingIP` exists, creates new entry where `date` = `TODAY`, `attemptCount` = 1, `IP` = `requestingIP`.

Input:
* `requesting IP` (string; IP)

## `checkAttemptThresholds`

Following each [`increaseEhridAttemptCount`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#increaseEhridAttemptCount) and [`increaseIPAttemptCount`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#increaseIPAttemptsCount), checks whether both the conditions below apply:
* `attemptCount` = 1 in the [`dailyNotificationAttemptEhrid` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptEhrid) for `date` = `TODAY` and `eHRID` = `requestingEhrid`
* `attemptCount` < 100 in the [`dailyNotificationAttemptIP` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptIP) for `date` = `TODAY` and `IP` = `requestingIP`

Input:
* `requesting eHRID` (string; eHRID)
* `requesting IP` (string; IP)

Output:
* `thresholdsOK` (boolean)

## `increaseNotificationCounter`

Checks the result of [`checkAttemptThresholds`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#checkAttemptThresholds). If `thresholdsOK` = `TRUE`, increases by 1 the `notificationCount` attribute in the [`notificationCounters` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#notificationCounters) for `date` = `TODAY`. If no entry where `date` = `TODAY` exists, creates new entry where `date` = `TODAY`, `notificationCount` = 1.

Input:
* `thresholdsOK` (boolean)