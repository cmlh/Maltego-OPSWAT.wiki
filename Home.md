# Maltego Integration

## Supported OPSWAT Metadefender Public API Endpoints

### Public API v2

All OPSWAT Metadefender Public API v2 endpoints are supported that integrate with [Maltego] entities and includes the following:

1. [Retrieving scan reports using data id](https://www.metadefender.com/public-api#!/retrieve-scan-report-using-data-id)
1. [Retrieving scan reports using data hash](https://www.metadefender.com/public-api#!/retrieve_single)

### Public API v3
The OPSWAT Metadefender Public API v3 [IP Reputation Service](https://www.metadefender.com/public-api#!/ip-reputation) endpoint is supported as it integrates with installed [Maltego] entities.


#### Rate Limit

The [rate limit](https://www.metadefender.com/public-api#!/limits) is supported.

## Maltego Configuration

### Maltego Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/Metadefender`](https://cetas.paterva.com/TDS/runner/showseed/Metadefender)

### Maltego Transforms
#### API v2
All OPSWAT Metadefender Public API v2 endpoints are supported that integrate with [Maltego] entities and includes the following:

1. From "_Hash_" `maltego.Hash` To [Retrieving scan reports using data id](https://www.metadefender.com/public-api#!/retrieve-scan-report-using-data-id)
1. From "_Hash_" `maltego.Hash` To [Retrieving scan reports using data hash](https://www.metadefender.com/public-api#!/retrieve_single)

#### API v3
All OPSWAT Metadefender Public API v3 endpoints are supported that integrate with installed [Maltego] entities and includes the following:
1. From "_IPv4 Address_" `maltego.IPAddress` To [IP Reputation Service](https://www.metadefender.com/public-api#!/ip-reputation)




