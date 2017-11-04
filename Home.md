# Maltego Integration

## Supported OPSWAT Metadefender Public API Endpoints

### Public API v2

All OPSWAT Metadefender Public API v2 endpoints are supported that integrate with [Maltego] entities and includes the following:

1. [Retrieving scan reports using data id](https://www.metadefender.com/public-api#!/retrieve-scan-report-using-data-id)
1. [Retrieving scan reports using data hash](https://www.metadefender.com/public-api#!/retrieve_single)

### Public API v3
The OPSWAT Metadefender Public API v3 [IP Reputation Service](https://www.metadefender.com/public-api#!/ip-reputation) endpoint is supported as it integrates with installed [Maltego] entities.


### Rate Limit

The [rate limit](https://www.metadefender.com/public-api#!/limits) is supported.

## Maltego Configuration

### Entities

#### Custom Entities

The "Link Analysis" cmlh.linkAnalysis hidden entity is added to support the threat et al flags.

The "File Name" opswat.file hidden entity is added to support the `[file_info]``[display_name]` JSON name/value pair.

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

### Maltego Entity Bookmark

#### "OPSWAT Metadefender"
* Yellow - "Unknown" returned by [IP Reputation Service](https://www.metadefender.com/public-api#!/ip-reputation)
* Green - "No threat detection or the file is empty." returned by [Retrieving scan reports using data hash](https://www.metadefender.com/public-api#!/retrieve_single)
* Green - "Not Found" returned by [Retrieving scan reports using data hash](https://www.metadefender.com/public-api#!/retrieve_single)
* ~~Orange~~ Purple - HTTP Status 429 "Too Many Requests" error returned due to exceeding [rate limit](https://www.metadefender.com/public-api#!/limits)


