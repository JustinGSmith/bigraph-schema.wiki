I'm starting performance profiling with the process-bigraph test_grow_divide.

These are the top hotspots in the code based on time spent in a particular method:

`   ncalls  tottime  percall  cumtime  percall filename:lineno(function)`

`1648459/904167    0.585    0.000    1.056    0.000 type_system.py:327(find)`

`1829799/1233592    0.529    0.000    1.410    0.000 type_system.py:434(access)`

  `6727508    0.459    0.000    0.461    0.000 {built-in method builtins.isinstance}`

`255955/73520    0.255    0.000    0.962    0.000 type_system.py:1788(inherits_from)`

   `823588    0.214    0.000    0.341    0.000 registry.py:266(is_schema_key)`

   `214539    0.202    0.000    0.582    0.000 type_system.py:715(choose_method)`

`104414/45748    0.145    0.000    1.967    0.000 type_system.py:971(resolve_schemas)`

`141479/126825    0.124    0.000    0.505    0.000 type_system.py:1739(equivalent)`

  `1086682    0.120    0.000    0.120    0.000 {method 'get' of 'dict' objects}`

   `265748    0.118    0.000    0.204    0.000 registry.py:292(type_parameter_key)`

  `1164022    0.113    0.000    0.113    0.000 {method 'startswith' of 'str' objects}`

`5   215027    0.103    0.000    0.186    0.000 type_system.py:151(lookup_registry)`


the profile was calculated using the standard cProfile.run(...)
`>>> import cProfile; cProfile.run('test_grow_divide(register_types(ProcessTypes()))', sort='time')`

this validates my intuition of where the code was spending the most time based on stepping through in ipdb