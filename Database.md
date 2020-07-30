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

## `verificationCodes`

Key: `eHRID`

Attributes:
* `verificationCode` (string; VC)
* `issued` (timestamp)

## `authenticationTokens`

Key: `eHRID`

Attributes:
* `token` (string; authentication token for upload)
* `issued` (timestamp)

## `notificationCounter`

Key: `eHRID`

Attributes:
* `date` (timestamp)
* `notificationCount` (Int)

## `dailyNotificationAttemptEhrid`

Key: `eHRID`

Attributes:
* `date` (DATE)
* `attemptCount` (Int)

## `dailyNotificationAttemptIP`

Key: `IP` (string)

Attributes:
* `date` (DATE)
* `attemptCount` (Int)

