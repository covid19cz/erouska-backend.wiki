# Firebase Functions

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

Generates a new verification code ([VC](https://github.com/covid19cz/erouska-backend/wiki#terminology)). Stores the VC, stores any provided diagnostic information, and sends the VC back. Saved to [`verificationcodes` collection](https://github.com/covid19cz/erouska-backend/wiki/Database/#verificationcodes).

Input:
* `ehrid` (string; eHRID)
* `vsmetadata` (object; VS-metadata (diagnostic info): per https://developers.google.com/android/exposure-notifications/verification-system 

Output:
* `verificationCode` (string, [VC](https://github.com/covid19cz/erouska-backend/wiki#terminology))

