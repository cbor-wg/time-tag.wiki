## A generator of CBOR data items

A request to [`https://www.bortzmeyer.org/apps/date-in-cbor`](https://www.bortzmeyer.org/apps/date-in-cbor%60) will give
you a small CBOR file with some of the tags of the draft (warning,
there are two machines under this name so results like the duration
since boot may vary).

E.g. if you have the cbor-diag tool installed, try:

```
$ curl -s https://www.bortzmeyer.org/apps/date-in-cbor | cbor2diag.rb
```
