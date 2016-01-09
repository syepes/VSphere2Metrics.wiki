##  Graphite- Configuration

### Example of the Graphite configuration
1. Whisper Storage Schemas (storage-schemas.conf)

        [ESXi-Events]
        pattern = ^ESXi\..*\.Events\..*
        retentions = 1s:2d,1m:7d,5m:30d,1h:1y

        [ESXi-Metrics]
        pattern = ^ESXi\..*
        retentions = 20s:7d,5m:30d,1h:1y,2h:2y


1. Whisper Storage Aggregations (storage-aggregation.conf)

        [ESXi-Events]
        pattern = ^ESXi\..*\.Events\..*
        xFilesFactor = 0
        aggregationMethod = sum