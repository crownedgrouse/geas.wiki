# both using erlang.mk and rebar

If your project is compiled both with erlang.mk and rebar, please ensure to remove respectively _build/ and deps/ directory before launching geas plugin. 
Otherwise this may display wrong result (older .beam files kept in directories) or bad assumption of geas plugin.