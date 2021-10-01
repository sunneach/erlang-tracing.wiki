# Tracing with help of `erlang:trace/3` method

To trace a code we need to provide the tracing library with:

* the process we want to trace
  * `Pid` - if we know what process we want to trace
  * atom `all` - if we are not looking for any particular process 
* the activity type we are interested to trace:
  * `all` -  any activity
  * `call` - function calls etc.
* the receiver `Pid`: we have to specify the process we prepare which will receive tracing information
* the module/function/arity which we want to trace
* the "match spec" if we want to restrict tracing to certain function arguments
* the flag `true` or `false` to start and stop tracing

## The primitive receiver

```erlang
-module(trace_receiver).
-export([start/0]).
start() ->
    spawn(loop,[]).
loop() ->
    receive 
        Msg -> io:format("~p~n",[Msg]),
               loop()
    end.
```   
in the debugging shell session, type:
```erlang
   c(trace_receiver).
   Rcv = trace_receiver:start(). %% This is our receiver process id
```
Now keep typing in the shell:
## Example 1. Trace all activity.
```erlang
    erlang:trace(all,                %% all processes get traced
                 true,               %% we are starting tracing
                 [ 
                    call,            %% we are looking for function calls only
                    {tracer, Rcv}    %% here is our receiver (they call it tracer)
                 ])
```
