[The `vet_trace` module](https://github.com/sunneach/erlang-tracing/blob/main/src/vet_trace.erl) is a wrapper around `erlang:trace`. It allows to trace

### calls to all/select module functions
```erlang
vet_trace:stop()  %% stop previous tracing session if any
vet_trace:trace(math)
%%...
vet_trace:stop()  %% stop previous tracing session if any
vet_trace:trace({math, sin, 1})
```
plus:

### - calls to all/select module functions with match spec
```erlang
Ms = dbg:fun2ms(fun([X]) when X == 3.14 -> return_trace() end).
vet_trace:stop()  %% stop previous tracing session if any
vet_trace:trace(math, Ms)
%% ...
vet_trace:stop()  %% stop previous tracing session if any
vet_trace:trace({math, sin, 1}, Ms)
```
plus:

###  messages to and from process Pid
```erlang
vet_trace:stop()  %% stop previous tracing session if any
vet_trace:trace(Pid)
```
plus:

### combinations of the above
```erlang
vet_trace:stop()
vet_trace:trace(math, Pid)
%% or
vet_trace:stop()
vet_trace:trace({math,sin,1}, Pid)
%% and with Ms:
Ms = dbg:fun2ms(fun([X]) when X == 3.14 -> return_trace() end).
vet_trace:stop()  %% stop previous tracing session if any
vet_trace:trace(math, Ms, Pid)
%% ...
vet_trace:stop()
vet_trace:trace({math, sin, 1}, Ms, Pid)
```

plus:

you can specify trace record limit for each scenario as a last argument:
```erlang
%% allow only 5 tracing records to display
vet_trace(math, 5)
%% or
vet_trace(Pid, 5)
%% or
vet_trace:trace({math, sin, 1}, Ms, Pid, 5)
```
