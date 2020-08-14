# Custom Endpoints

All endpoints have JSON API.  
As is requested/done implicitly by the Firebase SDK, body of the request is expected to be wrapped in `data` field, e.g. `{"data": { "ehrid": "..."}}`. There exists a way how to send _unwrapped_ request (mainly for testing purposes): just add `X-Erouska-Wrapped: false` header to the request.

# App Functions

## `registerEhrid`

Creates a new registration, saved to [`registrations` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#registrations).

Input:
* `platform` (string; android/ ios)
* `platformVersion` (string; system version, e.g. 10.0.4)
* `manufacturer` (string; phone manufacturer, e.g. Samsung)
* `model` (string; phone model, e.g. Galaxy S7)
* `locale` (string; phone language, e.g. cs_CZ)
* `pushRegistrationToken` (string; push token from Firebase Cloud Messaging)

Output:
* `ehrid` (string; created eHRID)

## `registerNotification`

In the [`registrations` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#registrations), changes the value of `lastNotificationStatus` attribute to `sent` and the value of `lastNotificationUpdatedAt` attribute to `CURRENT_TIMESTAMP` for a given `eHRID`.

Input:
* `eHRID` (string; eHRID)
* `IP` (string; IP)

## `changePushToken`

Changes push token for `eHRID`.

Input

* `eHRID` (string; eHRID)
* `pushRegistrationToken` (string)

# Server Functions

## `increaseEhridAttemptsCount`

Following each [`registerNotification`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#registerNotification), increases by 1 the `attemptCount` attribute in the [`dailyNotificationAttemptsEhrid` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptsEhrid) for `date` = `TODAY` and `eHRID` = eHRID which requested the `registerNotification` function (`requestingEhrid`). If no entry where `eHRID` = `ehrid` and `date` = `TODAY` exists, creates one.

Input:
* `ehrid` (string; eHRID)

## `increaseIPAttemptsCount`

Following each [`registerNotification`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#registerNotification), increases by 1 the `attemptCount` attribute in the [`dailyNotificationAttemptsIP` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptsIP) for `date` = `TODAY` and `IP` = IP which requested the `registerNotification` function (`requestingIP`). If no entry where `ip` = `ip` and `date` = `TODAY` exists, creates one.

Input:
* `ip` (string; IP)

## `checkAttemptsThresholds`

Following each [`increaseEhridAttemptCount`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#increaseEhridAttemptCount) and [`increaseIPAttemptCount`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#increaseIPAttemptsCount), checks whether both the conditions below apply:
* attempts count = 1 in the [`dailyNotificationAttemptEhrid` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptEhrid) for `eHRID` = `ehrid` and `date` = `TODAY`
* attempts count< 100 in the [`dailyNotificationAttemptIP` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptIP) for `IP` = `ip` and `date` = `TODAY`

Input:
* `ehrid` (string; eHRID)
* `ip` (string; IP)

Output:
* `thresholdsOK` (boolean)

## `increaseNotificationsCounter`

Checks the result of [`checkAttemptsThresholds`](https://github.com/covid19cz/erouska-backend/wiki/custom-endpoints#checkAttemptsThresholds). If `thresholdsOK` = `TRUE`, increases by 1 the `notificationsCount` attribute in the [`notificationCounters` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#notificationCounters) for `date` = `TODAY`. If no entry where `date` = `TODAY` exists, creates new entry where `date` = `TODAY`, `notificationsCount` = 1.

Input:
* `thresholdsOK` (boolean)

# Other Functions

## `provideVerificationCode`

Generates a new verification code ([VC](https://github.com/covid19cz/erouska-backend/wiki#terminology)). Stores the VC, stores any provided diagnostic information as VS-metadata, and sends the VC back. Saved to [`verificationcodes` collection](https://github.com/covid19cz/erouska-backend/wiki/Database/#verificationcodes).

Input:
* `vsMetadata` (object; VS-metadata (diagnostic info): per https://developers.google.com/android/exposure-notifications/verification-system 

Output:
* `verificationCode` (string, [VC](https://github.com/covid19cz/erouska-backend/wiki#terminology))

## `isEhridActive`

Checks if eHRID exists.

Input:
* `ehrid` (string; eHRID)

Output:
* `active` (boolean)