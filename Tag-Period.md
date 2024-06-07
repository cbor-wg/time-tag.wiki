## Period

### the influence of leap seconds and timescales

Below are examples of a period tag containing a UTC start time and a
TAI duration, and another one with start and end times.
These examples were chosen to show how internal adjustments in a
timescale may produce surprising results when mixed with non-adjusted
timescales.

~~~ cbor-diag

# Period which ends on 2015-07-01T00:29:59 UTC due to leap second at midnight
1003([
  {   # start time
    1: 1435732200 # 2015-06-30T23:30:00 UTC
  },
  null,           # no end time
  {   # duration
    1: 3600,      # 3600 seconds = 1 hour
    -1: 1         # duration in TAI "loses" one second on UTC scale
  }
])

~~~

~~~ cbor-diag

# Period with a TAI duration of 3601 seconds due to insertion of leap second in UTC
1003([
  {   # start time
    1: 1435732200 # 2015-06-30T23:30:00 UTC
  },
  {   # end time
    1: 1435735800 # 2015-07-01T00:30:00 UTC
  }
])

~~~
