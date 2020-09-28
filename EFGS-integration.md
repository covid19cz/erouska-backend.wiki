eRouška is part of a common European effort called [EFGS - European Federation Gateway Service](https://github.com/eu-federation-gateway-service/efgs-federation-gateway) which servers for the international exchange of infected TEKs.

TBD

![flow diagram](https://raw.githubusercontent.com/eu-federation-gateway-service/efgs-federation-gateway/master/docs/EFGS-dataflow.svg)

As part of this integration, [several functions](https://github.com/covid19cz/erouska-backend/wiki/Firebase-Functions#efgs-integration) were implemented:
1. `PublishKeys` for collection uploaded keys
1. `EfgsUploadBatch` for upload of collected keys in a batch