# What the verdicts mean

Each TR 101 290 check is marked for every run:

- **PASS:** no faults after the connection settled.
- **NOTE:** a rare fault, at or below 6 an hour. It is listed under *What needs a look* and does not change the verdict.
- **WARN:** a priority 2 or 3 fault above 6 an hour.
- **FAIL:** a priority 1 fault above 6 an hour.

The run's verdict is FAIL if any check fails, WARN if any warns, and PASS otherwise. Faults in the first 15 seconds after connecting are shown as a note and are not counted.

Because the rate is taken over the run length, one dropped packet in a 16-hour run is a NOTE, while the same packet in a 20-second run is a FAIL.

Checks the stream does not carry are listed as *not carried* and are not counted.
