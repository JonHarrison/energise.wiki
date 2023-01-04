# OpenChargeMap

## API
[https://api.openchargemap.io/v3](https://api.openchargemap.io/v3)

## Documentation
[https://openchargemap.org/site/develop/api#/operations/get-poi](https://openchargemap.org/site/develop/api#/operations/get-poi)

This API returns EV charge points worldwide based on a specified location (lat/lon) and a radius. Some of the data at least seems quite old and may be out of date or incorrect.

# ChargePoints

## API
[https://chargepoints.dft.gov.uk/api/retrieve/registry](https://chargepoints.dft.gov.uk/api/retrieve/registry)

## Documentation
[https://chargepoints.dft.gov.uk/api/help](https://chargepoints.dft.gov.uk/api/help)

This API is provided by the UK Government department of transport and returns EV charge points in the UK based on a specified location (lat/lon) and a radius. This API queries a live database and is capable of returning the current charge point status where this is supported by the charging point. This API does not support CORS so a proxy (proxy.cors.sh) has been used to route fetch requests through.

# Proxy.Cors.sh

## Documentation
[https://cors.sh/](https://cors.sh/)
[https://cors.sh/#usage](https://cors.sh/#usage)
 
