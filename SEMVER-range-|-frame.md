# Behavior between range and frame

* W=Release Window of project
* R=Range
* F=Frame

```
RRRRRRRRRRR                                     KO
     WWWWWWWWWWWWWWWWWWWWW
FFFFFFFFFFF                                     KO

        RRRRRRRRRRRRR                           KO
     WWWWWWWWWWWWWWWWWWWWW
        FFFFFFFFFFFFF                           OK

                 RRRRRRRRRRRRRRR                OK
     WWWWWWWWWWWWWWWWWWWWW
                 FFFFFFFFFFFFFFF                KO

  RRRRRRRRRRRRRRRRRRRRRRRRRRRRR                 OK
     WWWWWWWWWWWWWWWWWWWWW
         FFFFFFFFFFFFFF                         OK

         RRRRRRRRRRRRR                          KO
     WWWWWWWWWWWWWWWWWWWWW
  FFFFFFFFFFFFFFFFFFFFFFFFFFFFF                 KO
```

# Setting a SEMVER Range or/and Frame

Since version 2.5, a SEMVER range can be set by exporting an environment variable `GEAS_RANGE`.

Since version 2.6, a SEMVER frame can be set by exporting an environment variable `GEAS_FRAME`. 

Any SEMVER syntax can be used. But note that old release versions will be internally mapped to syntaxically correct SEMVER version, on the fly. 

For instance R16B will be transcoded to 16.2.0 .
This imply that `GEAS_RANGE=">R16B <21.2"` will be understood even if first term is invalid from SEMVER perspective.

If the project release window is not matching range, an error will be raised and plugins will raise an error code 2.

If the project release window is not matching frame, an error will be raised and plugins will raise an error code 5.

See also [Tuning output](https://github.com/crownedgrouse/geas/wiki/Tuning-output#semver-range)

# Supported syntaxes
* ^ and ~ approximative version
* Hyphenated range
* Combining range (and + or)

For more details see [samovar](https://github.com/crownedgrouse/samovar) documentation.

