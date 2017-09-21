You can specify a time-frame when requesting ephemeredes, so we should expose that functionality in the API. I would expect the URI to be similar to other pagination queries:

`/bodies/{id}/ephemeredes?start=2017-03-14T17:45:28Z&end=2017-03-14T17:45:28Z&interval=PT1H`

Where `start`, `end`, and `stepsize` are ISO 8601-formatted.

There are several ways of expressing a repeating interval. [Wikipedia's page on ISO 8601](https://en.wikipedia.org/wiki/ISO_8601#Time_intervals) mentions a repeating interval format of the form `Rnn/{interval}`, for example `R5/2008-03-01T13:00:00Z/P1Y2M10DT2H30M`. It sounds like a nice thing to support. The URI could be `.../ephemeredes&timeframe=R5/2008-03-01T13:00:00Z/P1Y2M10DT2H30M`.

We must specify a *repeating, finite interval*. We can do that with the following combinations:

* count, start, end
* count, start, stepsize
* count, stepsize, end
* start, stepsize, end (we have to fudge the end value, but we can get close)

HORIZONS only allows you to specify intervals and times with minutes as the smallest resolution. It assumes times are UT.

Data format:
* Count is a positive integer. 
  * ex. `count=12`
* Start & end are date-times.
  * ex. `start=2008-03-01T13:00:00Z`
  * ex. `end=2008-03-01T13:00:00Z`
* Stepsize is a duration.
  * ex. `stepsize=P1Y2M3DT4H5M`

You can also give an interval count between start & end to get output at less than 1 minute intervals.

Given any of the four possible combinations, we'll have to derive the start time, end time, and step size, since HORIZONS needs those.