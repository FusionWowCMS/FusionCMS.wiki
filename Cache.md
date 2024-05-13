How to access the cache object
------------------------------

`$this->cache->method();`

\[Mixed\] get($name)
--------------------

Get cached data by name

String $name

save($name, $data \[, $expiration\])
------------------------------------

Cache data

String $name

Mixed $data

(Optional) Int $expiration seconds

delete($name)
-------------

Delete all cache

String $name

deleteAll()
-----------

Delete all cache