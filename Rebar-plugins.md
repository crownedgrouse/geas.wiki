### rebar 3 ###

Please see [geas_rebar3 plugin](https://github.com/crownedgrouse/geas_rebar3) repository. 
Available also on [hex.pm](https://hex.pm/packages/geas_rebar3) .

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
