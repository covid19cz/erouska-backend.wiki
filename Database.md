# Firestore Collections

## `registrations`

Key: `eHRID`

Attributes:
* `platform` (android/ ios)
* `platformVersion` (system version, e.g. 10.0.4)
* `manufacturer` (phone manufacturer, e.g. Samsung)
* `model` (phone model, e.g. Galaxy S7)
* `locale` (phone language, e.g. cs_CZ)
* `createdAt` (timestamp of creation)
* `lastNotificationStatus` (string)
* `lastNotificationUpdatedAt` (timestamp)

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

