# Custom Endpoints

All endpoints have JSON API.  
As is requested/done implicitly by the Firebase SDK, body of the request is expected to be wrapped in `data` field, e.g. `{"data": { "ehrid": "..."}}`. There exists a way how to send _unwrapped_ request (mainly for testing purposes): just add `X-Erouska-Wrapped: false` header to the request.

All functions (except `registerEhrid`) are **authenticated** using ID token - see [docs](https://firebase.google.com/docs/auth/admin/create-custom-tokens#sign_in_using_custom_tokens_on_clients) for where to get it. The _custom token_ is returned in the response of `registerEhrid`. The ID token has to be included in all functions called by the client as `idToken` parameter (in the request JSON) even if not specified explicitly below. The eHRID is encoded in the ID token and there's no need to provide it again explicitly.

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
* `customToken` (string; created custom token to be exchanged for ID token on client)

## `registerNotification`

In the [`registrations` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#registrations), changes the value of `lastNotificationStatus` attribute to `sent` and the value of `lastNotificationUpdatedAt` attribute to `CURRENT_TIMESTAMP` for a given `eHRID`.

Input:
* `idToken` (string; ID token of the client)

## `changePushToken`

Changes push token for `eHRID`.

Input

* `idToken` (string; ID token of the client)
* `pushRegistrationToken` (string)

## `getCovidData`

Returns data from collection [`covidDataTotal`](https://github.com/covid19cz/erouska-backend/wiki/Database#covidDataTotal) for the given input `date` (if date is missing, `TODAY` is used)

Input:
* `idToken` (string; ID token of the client)
* `date` (DATE, optional)

Output:
* `date` (DATE)
* `testsTotal` (Int)
* `testsIncrease` (Int)
* `confirmedCasesTotal` (Int)
* `confirmedCasesIncrease` (Int)
* `activeCasesTotal` (Int)
* `curedTotal` (Int)
* `deceasedTotal` (Int)
* `currentlyHospitalizedTotal` (Int)

# Server Functions

Note: these functions are not subject to authentication using ID token.

## `registerEhridAftermath`

Following each [`registerEhrid`](https://github.com/covid19cz/erouska-backend/wiki/firebase-functions#registerEhrid), increases counters of activations in Realtime DB, path `userCounters`:
1. Value for today, key format `YYYYMMDD` by 1
1. Total value, key `total` by 1

Is triggered by PubSub event, published by [`registerEhrid`](https://github.com/covid19cz/erouska-backend/wiki/firebase-functions#registerEhrid).

Input:
* `ehrid` (string; eHRID)

## `registerNotificationAftermath`
Following each [`registerNotification`](https://github.com/covid19cz/erouska-backend/wiki/firebase-functions#registerNotification):

1. Increases by 1 the `attemptCount` attribute in the [`dailyNotificationAttemptsEhrid` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#dailyNotificationAttemptsEhrid) for `date` = `TODAY` and `eHRID` = eHRID which requested the `registerNotification` function. If no entry where `eHRID` = `ehrid` and `date` = `TODAY` exists, creates one.
1. Checks whether attempts count = 1
1. Checks result of previous step - if true, 
- increases by 1 the `notificationsCount` attribute in the [`notificationCounters` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#notificationCounters) for `date` = `TODAY`. If no entry where `date` = `TODAY` exists, creates new entry where `date` = `TODAY`, `notificationsCount` = 1.
- increases by 1 the `total` attribute in the [`notificationCounters` collection](https://github.com/covid19cz/erouska-backend/wiki/Database#notificationCounters)

Is triggered by PubSub event, published by [`registerNotification`](https://github.com/covid19cz/erouska-backend/wiki/firebase-functions#registerNotification).

Input:
* `ehrid` (string; eHRID)

## `downloadCovidDataTotal`

Every hour, downloads the covid data [`file`](https://onemocneni-aktualne.mzcr.cz/api/v2/covid-19/zakladni-prehled.json). Checks, whether an entry exists in the collection [`covidDataTotal`](https://github.com/covid19cz/erouska-backend/wiki/Database#covidDataTotal) where `date` = value of `datum` in the covid data [`file`](https://onemocneni-aktualne.mzcr.cz/api/v2/covid-19/zakladni-prehled.json). 

If not, creates the following entries:

in the collection [`covidDataTotal`](https://github.com/covid19cz/erouska-backend/wiki/Database#covidDataTotal) where:
* value of `testsTotal` in the collection [`covidDataTotal`](https://github.com/covid19cz/erouska-backend/wiki/Database#covidDataTotal) = value of `provedene_testy_celkem` in the covid data [`file`](https://onemocneni-aktualne.mzcr.cz/api/v2/covid-19/zakladni-prehled.json)
* `testsIncrease` = value of `provedene_testy_vcerejsi_den`
* `confirmedCasesTotal` = value of `potvrzene_pripady_celkem`
* `confirmedCasesIncrease` = value of `potvrzene_pripady_vcerejsi_den`
* `activeCasesTotal` = value of `aktivni_pripady`
* `curedTotal` = value of `vyleceni`
* `deceasedTotal` = value of `umrti`
* `currentlyHospitalizedTotal` = value of `aktualne_hospitalizovani`
* `date` = value of `datum`

If yes, overwrites the existing entries for `date` = value of `datum` in the collection [`covidDataTotal`](https://github.com/covid19cz/erouska-backend/wiki/Database#covidDataTotal) with the downloaded entries.

Input:
* `testsTotal` (Int)
* `testsIncrease` (Int)
* `confirmedCasesTotal` (Int)
* `confirmedCasesIncrease` (Int)
* `activeCasesTotal` (Int)
* `curedTotal` (Int)
* `deceasedTotal` (Int)
* `currentlyHospitalizedTotal` (Int)
* `date` (DATE)

# EFGS integration

A set of cryptographic certs must be provided to the EFGS in advance and saved (together with related private keys) in the Google Secrets Manager to be able to handle the cryptographic magic.

## `PublishKeys`

This function is a proxy for the Publish endpoint of the Key server. It understands a few additional EFGS-related fields in the request. It's transparent from device PoV, however, in reality, it:
1. Forwards the request to the Key server and its response back to the calling device
1. Saves uploaded keys (in case of the successful response of the Key server) into own DB

Keys saved by this function are later collected and uploaded to EFGS by `efgs.UploadBatch` (see below).

This function:
* doesn't need access to certificates
* does need access to DB for saving the keys

Input:
* fields that are normally contained in the publish request, specified by [official docs](https://github.com/google/exposure-notifications-server/blob/main/pkg/api/v1/exposure_types.go#L105)
* `visitedCountries` (string[])
* `reportType` (enum, one of `Unknown`, `ConfirmedTest`, `ConfirmedClinicalDiagnosis`, `SelfReport`, `Recursive`,`Revoked`)
* `consentToFederation` (bool)

All added fields are optional to provide backward compatibility. The server will use the following defaults:
* `visitedCountries`  = empty
* `reportType` = `ConfirmedTest`
* `consentToFederation` = false

See [source code](https://github.com/covid19cz/erouska-backend/blob/main/pkg/api/v1/publish-api-types.go#L21).

Output:

The standard response of the Key server Publish endpoint, specified by [official docs](https://github.com/google/exposure-notifications-server/blob/main/pkg/api/v1/exposure_types.go#L131). Failure of DB save (for the EFGS integration purpose) will not fail the whole request and the device will receive an unmodified response of the Key server in every case.

## `efgs.UploadBatch`

This function is triggered by a scheduler. It collects uploaded keys, makes a batch from them, and sends the batch to the EFGS. Uploaded keys are deleted afterward.

This function:
* does need access to certificates to be able to sign the batch and to be able to make a secure connection with the EFGS
* does need access to DB for loading the keys

This function has no input nor output.

## `efgs.DownloadAndSaveYesterdayBatch`

This function is triggered by a scheduler. It downloads data from EFGS with yesterday's date. Downloaded keys are sorted by their origin country and published to Key server.

This function:
* does need access to certificates to be able to make a secure connection with the EFGS
* does not need access to DB
* does need access to admin and device key for Verification server and to country<-> [HAID](https://github.com/covid19cz/erouska-backend/wiki#terminology) mappings

No input or output.

## `efgs.DownloadAndSaveBatch`

This is a variant of `efgs.DownloadAndSaveYesterdayBatch`.  
It is triggered by a message in `efgs-download-batch` PubSub topic. The message MUST contain a date and optionally a batch tag to be downloaded from the EFGS. 

Input:
* `date` (DATE, e.g. `04-03-2020`)
* `batchTag` (string)

No output.


## `EfgsCallback`

**NOT YET IMPLEMENTED** - not fully implemented at EFGS thus makes no sense to implement it for us.

This function is called by the [EFGS callback](https://github.com/eu-federation-gateway-service/efgs-federation-gateway/blob/master/docs/software-design-federation-gateway-service.md#4-callback). It has to verify the caller by checking the provided client certificate (using CALLBACK certificate).

This function is called with `GET` request, providing the input in the URL query (see [docs, section 5.6](https://ec.europa.eu/health/sites/health/files/ehealth/docs/mobileapps_interoperabilitydetailedelements_en.pdf)).

This function:
* does need access to certificates to be able to verify the authenticity of the incoming call
* doesn't need access to DB
* does need access to PubSub to be able to notify the `EfgsDownloadBatch` function (using `efgs-download-batch` topic)

Input:
* `date` (DATE, e.g. `04-03-2020`)
* `batchTag` (string)

No output. HTTP codes != 200 should cause the call to be retried by EFGS.

## EFGS internal functions

Only a brief description of some helper functions used by EFGS functions listed above.

### `efgs.PublishKeysToKeyServer`

Publishes key to the Key server under a given [HAID](https://github.com/covid19cz/erouska-backend/wiki#terminology).

### `efgs.utils.CalculateExposureKeysHMAC`

Calculates HMAC of given keys as a part of signing procedure during publishing to the Key server.


# Other Functions

## `isEhridActive`

Checks if eHRID exists.

Input:
* `idToken` (string; ID token of the client)

Output:
* `active` (boolean)