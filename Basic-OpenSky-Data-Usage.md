# Shell Access
[A Quick Guide To OpenSky's Impala Shell](https://opensky-network.org/data/impala)

Opensky Network can be accessed through `ssh -p 2230 -l andrerg01 data.opensky-network.org`.

Once there, queries to the data are made directly. Look at manual for more details

# Querying Flight Data

## Table of interest
In order to query flight data, we'll need the table `flights_data4`. Below is a description of the table.
```
+----------------------------------+----------------------+-----------------------------+
| name                             | type                 | comment                     |
+----------------------------------+----------------------+-----------------------------+
| icao24                           | string               | Inferred from Parquet file. |
| firstseen                        | int                  | Inferred from Parquet file. |
| estdepartureairport              | string               | Inferred from Parquet file. |
| lastseen                         | int                  | Inferred from Parquet file. |
| estarrivalairport                | string               | Inferred from Parquet file. |
| callsign                         | string               | Inferred from Parquet file. |
| track                            | array<struct<        | Inferred from Parquet file. |
|                                  |   time:int,          |                             |
|                                  |   latitude:double,   |                             |
|                                  |   longitude:double,  |                             |
|                                  |   altitude:double,   |                             |
|                                  |   heading:float,     |                             |
|                                  |   onground:boolean   |                             |
|                                  | >>                   |                             |
| serials                          | array<int>           | Inferred from Parquet file. |
| estdepartureairporthorizdistance | int                  | Inferred from Parquet file. |
| estdepartureairportvertdistance  | int                  | Inferred from Parquet file. |
| estarrivalairporthorizdistance   | int                  | Inferred from Parquet file. |
| estarrivalairportvertdistance    | int                  | Inferred from Parquet file. |
| departureairportcandidatescount  | int                  | Inferred from Parquet file. |
| arrivalairportcandidatescount    | int                  | Inferred from Parquet file. |
| otherdepartureairportcandidates  | array<struct<        | Inferred from Parquet file. |
|                                  |   icao:string,       |                             |
|                                  |   horizdistance:int, |                             |
|                                  |   vertdistance:int   |                             |
|                                  | >>                   |                             |
| otherarrivalairportcandidates    | array<struct<        | Inferred from Parquet file. |
|                                  |   icao:string,       |                             |
|                                  |   horizdistance:int, |                             |
|                                  |   vertdistance:int   |                             |
|                                  | >>                   |                             |
| day                              | int                  |                             |
+----------------------------------+----------------------+-----------------------------+
```
Note that the `track` entry has issues and I believe is deprecated.

## Making queries
An example of a query of interest would be:
```
SELECT callsign, icao24, firstseen, lastseen, estdepartureairport, estarrivalairport
FROM flights_data4
WHERE estdepartureairport LIKE '%JFK'
AND (                            
    (day > 1691712000 AND day < 1692835200)
    OR                                     
    (day > 1692921600 AND day < 1694062800)
)                                          
LIMIT 10;
```
## Troubleshooting

There are some dates that will return an error like the one below:
```
WARNINGS: Disk I/O error: Error reading from HDFS file: hdfs://nameservice1/user/opensky/tables_v4/flights/day=1692835200/part-r-00169-45edfbff-ab00-4bd8-91dd-bf5de17cc22e.snappy.parquet
Error(255): Unknown error 255
Root cause: BlockMissingException: Could not obtain block: BP-2086186090-192.168.6.170-1416410368441:blk_1719909554_888542574 file=/user/opensky/tables_v4/flights/day=1692835200/part-r-00169-45edfbff-ab00-4bd8-91dd-bf5de17cc22e.snappy.parquet
```
This means that the file containing day=1692835200 is somehow corrupted or not accessible. A work around is to skip that day's UNIX time, that is, avoid the interval `(1692835200, 1692835200 + 24*60*60)`.
That's done automatically by the querying functions.
