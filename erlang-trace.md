# Tracing with help of `erlang:trace/3` method

To trace a code we need to provide the tracing library with: 

- where to trace?
- what to trace?
- what exactly to look for?

In other words, the tracing library expects from us:

* the process we want to trace
  * `Pid` - if we know what process we want to trace
  * atom `all` - if we are not looking for any particular process 
* the activity type we are interested to trace:
  * `all` -  any activity
  * `call` - function calls etc.
* the receiver `Pid`: we have to specify the process we prepare which will receive tracing information
* the module/function/arity which we want to trace - the **thrace pattern**
* the **match spec** if we want to restrict tracing to certain function arguments
* the flag `true` or `false` to start and stop tracing

## The primitive receiver

```erlang
-module(trace_receiver).
-export([start/0]).
start() ->
    spawn(fun() -> loop() end).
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
We will assume the Rcv is defined for all our exercises.
Now keep typing in the shell:
## Example 1. Trace all activity.
```erlang
    erlang:trace(all,                %% all processes get traced
                 true,               %% we are starting tracing
                 [ 
                    all,            %% we are looking for function calls only
                    {tracer, Rcv}    %% here is our receiver (they call it tracer)
                 ]).
```
We are ready to trace the call. In our shell session:
```erlang
>  erlang:trace_pattern({math,sin,1}, true,[]).
1
> math:sin(3.14).
{trace,<0.121.0>,call,{math,sin,[3.14]}}
0.0015926529164868282
> ...
```
So we have a record about the function call.
We now need to stop tracing and clear our setup:
```erlang
 > erlang:trace(all, false,[call,{tracer, Rcv}]).
 41
 > math:sin(3.14).                                
  0.0015926529164868282
```
Now the tracing is turned off.
## Example 1. Trace all activity.
```erlang
    erlang:trace(all,                %% all processes get traced
                 true,               %% we are starting tracing
                 [ 
                    all,            %% we are looking for function calls only
                    {tracer, Rcv}    %% here is our receiver (they call it tracer)
                 ]).
```
Now we dont specify the function to trace.
We are ready to trace the call. In our shell session:
```erlang
1
> math:sin(3.14).
{trace,<0.121.0>,call,{math,sin,[3.14]}}
0.0015926529164868282
> ...
```
So we have a record about the function call.
## Example 1. Trace function calls.
```erlang
    erlang:trace(all,                %% all processes get traced
                 true,               %% we are starting tracing
                 [ 
                    call,            %% we are looking for function calls only
                    {tracer, Rcv}    %% here is our receiver (they call it tracer)
                 ]).
```
Now we specify the function to trace: **trace pattern**
```erlang
    erlang:trace_patterm(
         {math, sin, 1},        %% we would like to see the `math:sin(X)`
         true,                  %% no specifics for arguments
         [])
```
We are ready to trace the call. In our shell session:
```erlang
>  erlang:trace_pattern({math,sin,1}, true,[]).
1
> math:sin(3.14).
{trace,<0.121.0>,call,{math,sin,[3.14]}}
0.0015926529164868282
> ...
```
So we have a record about the function call.
