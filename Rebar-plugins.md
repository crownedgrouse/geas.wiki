### rebar 3 ###

Please see [geas_rebar3 plugin](https://github.com/crownedgrouse/geas_rebar3) repository. 
Available also on [hex.pm](https://hex.pm/packages/geas_rebar3) .

Note : Since version 2.6, environment variables GEAS_* can be set in rebar.config in minuscule atoms, without geas_ prefix, for plugin. For example : GEAS_RANGE=">=19.2 < 21.3" can be written as {geas, [{range, ">=19.2 <21.3"}]}. Boolean values can be Erlang boolean.

### rebar 2.x ###

Simply add those entries in your `rebar.config` .

```
{plugins, [geas]}.

{deps, [{geas, ".*",
        {git, "git://github.com/crownedgrouse/geas.git"}}
]}.
```

then run 

```
$> rebar get-deps
$> rebar compile
```

Geas plugin is then available by typing 

```
$> rebar geas
```
