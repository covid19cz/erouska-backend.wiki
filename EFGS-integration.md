eRouška is part of a common European effort called [EFGS - European Federation Gateway Service](https://github.com/eu-federation-gateway-service/efgs-federation-gateway) which servers for the international exchange of infected TEKs.

![flow diagram](https://raw.githubusercontent.com/eu-federation-gateway-service/efgs-federation-gateway/master/docs/EFGS-dataflow.svg)

As part of this integration, [several functions](https://github.com/covid19cz/erouska-backend/wiki/Firebase-Functions#efgs-integration) were implemented:
1. [`PublishKeys`](https://github.com/covid19cz/erouska-backend/wiki/Firebase-Functions#publishkeys) for collecting uploaded keys - this is a proxy to Key Server
1. [`EfgsUploadBatch`](https://github.com/covid19cz/erouska-backend/wiki/Firebase-Functions#efgsuploadbatch) for upload of collected keys in a batch
1. [`EfgsDownloadBatch`](https://github.com/covid19cz/erouska-backend/wiki/Firebase-Functions#efgsdownloadbatch) for download of foreign keys from EFGS
1. [`EfgsCallback`](https://github.com/covid19cz/erouska-backend/wiki/Firebase-Functions#efgscallback) for receiving info about prepared batch - triggers `EfgsDownloadBatch`

Because interaction with EFGS is secured by cryptography, some certificates and related keys are needed. They are stored in Google Secrets Manager with the functions having access rights there.