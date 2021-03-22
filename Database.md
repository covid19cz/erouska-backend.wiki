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

## `notificationCounters`

Key: `date` (YYYYMMDD DATE) and `total`

Attributes:
* `notificationCount` (Int)

## `dailyNotificationAttemptsEhrid`

Key: `eHRID`

Attributes:
* `date` (DATE)
* `attemptCount` (Int)

## `covidDataTotal`

Key: `date` (YYYYMMDD DATE)

Attributes:
* `pcrTestsTotal` (Int)
* `pcrTestsIncrease` (Int)
* `antigenTestsTotal` (Int)
* `antigenTestsIncrease` (Int)
* `confirmedCasesTotal` (Int)
* `confirmedCasesIncrease` (Int)
* `vaccinationsTotal` (Int)
* `vaccinationsIncrease` (Int)
* `activeCasesTotal` (Int)
* `curedTotal` (Int)
* `deceasedTotal` (Int)
* `currentlyHospitalizedTotal` (Int)
* `pcrTestsIncreaseDate` (DATE)
* `antigenTestsIncreaseDate` (DATE)
* `confirmedCasesIncreaseDate` (DATE)
* `vaccinationsIncreaseDate` (DATE)

## `metrics`

Key: `date` (YYYYMMDD DATE - date of today!)

Attributes:
* `Modified` (long)
* `Date` (string, YYYYMMDD DATE - date of today!)
* `ActivationsYesterday` (int)
* `ActivationsTotal` (int)
* `KeyPublishersYesterday` (int)
* `KeyPublishersTotal` (int)
* `NotificationsYesterday` (int)
* `NotificationsTotal` (int)

## `vaccinations`

Key: `date` (YYYYMMDD DATE)

Attributes
* `Modified` (long)
* `Date` (string, YYYYMMDD DATE)
* `DailyFirstDose` (int)
* `DailySecondDose` (int)
* `TotalFirstDose` (int)
* `TotalSecondDose` (int)

# Realtime DB

## `userCounters`

Key: `date` (DATE) and `total`

Attributes:
* `usersCount` (Int)
