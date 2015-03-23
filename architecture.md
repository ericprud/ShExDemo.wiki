validate() returns a ES6 Promise returning:
* resolve(): RDF.Result
* reject(): ...

validate(point, as, ... { async: t|f, prefixResolver })
  => async ? Promise(res) : res
Each Schema.{TripleMatcher}.validate is divided into internal functions which are either stacked in a .then chain or called sequentially, depending on .async.