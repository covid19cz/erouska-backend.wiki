# Firestore Collections

## `registrations`

Key: `eHRID`

Attributes:
* `platform` (string; android/ ios)
* `platformVersion` (string; system version, e.g. 10.0.4)
* `manufacturer` (string; phone manufacturer, e.g. Samsung)
* `model` (string; phone model, e.g. Galaxy S7)
* `locale` (string; phone language, e.g. cs_CZ)
* `createdAt` (timestamp of creation)
* `lastNotificationStatus` (string)
* `lastNotificationUpdatedAt` (timestamp)
* `pushRegistrationToken` (push token from Firebase Cloud Messaging)

## `verificationCodes`

Key: `verificationCode` (string; VC)

Attributes:
* `vsmetadata` (object; VS-metadata (diagnostic info): per https://developers.google.com/android/exposure-notifications/verification-system
* `issuedAt` (timestamp)

## `notificationCounters`

Key: `date` (DATE)

Attributes:
* `notificationCount` (Int)

## `dailyNotificationAttemptsEhrid`

Key: `eHRID`

Attributes:
* `date` (DATE)
* `attemptCount` (Int)

## `covidDataTotal`

Key: `date` (DATE)

Attributes:
* `testsTotal` (Int)
* `confirmedCasesTotal` (Int)
* `activeCasesTotal` (Int)
* `curedTotal` (Int)
* `deceasedTotal` (Int)
* `currentlyHospitalizedTotal` (Int)

## `covidDataIncrease`

Key: `date` (DATE)

Attributes:
* `testsIncrease` (Int)
* `confirmedCasesIncrease` (Int)
* `activeCasesIncrease` (Int)
* `curedIncrease` (Int)
* `deceasedIncrease` (Int)
* `currentlyHospitalizedIncrease` (Int)
