# Tracing with help of `erlang:trace/3` method

To trace a code we need to provide the tracing library with: 

- where to trace?   (processes)
- what to trace?    (activities: call, send,receive etc; functions)
- what exactly to look for?  (specific function arguments)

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

## Naive Receiver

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
   > c(trace_receiver).
   > Rcv = trace_receiver:start(). %% This is our receiver process id
   <0.81.0>

```
We will assume the Rcv is defined for all our exercises.
Now keep typing in the shell:
## Example 1. Trace all activity.
In the shell:
```erlang
    > Pid = trace-receiver:start().    %% Pid is a good process as any
    <0.83.0>                           
    > erlang:trace(Pid,                %% only the Pid process gets traced
                 true,                 %% we are starting tracing
                 [ 
                    all,               %% we are looking for function calls only
                    {tracer, Rcv}      %% here is our receiver (they call it tracer)
                 ]).
```
Now we don't specify the function to trace.
We are ready to trace the call. In our shell session:
```erlang
> Pid!msg
{trace_ts,<0.83.0>,in,{trace_receiver,loop,0},7,{1633,133246,613000}}
msg
{trace_ts,<0.83.0>,'receive',msg,7,{1633,133246,613001}}
{trace_ts,<0.83.0>,send,
          {io_request,<0.83.0>,#Ref<0.3300836447.725090311.157257>,
                      {put_chars,unicode,io_lib,format,["~p~n",[msg]]}},
          <0.65.0>,7,
          {1633,133246,613002}}
{trace_ts,<0.83.0>,out,{io,execute_request,2},7,{1633,133246,613003}}
{trace_ts,<0.83.0>,in,{io,execute_request,2},7,{1633,133246,613004}}
{trace_ts,<0.83.0>,'receive',
          {io_reply,#Ref<0.3300836447.725090311.157257>,ok},
          7,
          {1633,133246,613005}}
{trace_ts,<0.83.0>,out,{trace_receiver,loop,0},7,{1633,133246,613006}}
...
```
So we have a bunch of activity sent to our Rcv and printed.
To stop testing, issue 
```erlang
> erlang:trace(Pid, false, [all, {tracer,Rcv}]). %% exactly as above, but with `false` instead of `true`.
1
7> Pid ! msg.
msg
msg
```
- no more tracing.

## Example 2. Trace function calls.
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
         true)                  %% no specifics for arguments
```
We are ready to trace the call. In our shell session:
```erlang
>  erlang:trace_pattern({math,sin,1}, true).
1
> math:sin(3.14).
{trace,<0.121.0>,call,{math,sin,[3.14]}}
0.0015926529164868282
> ...
```
So we have a record about the function call.

To stop tracing:
```erlang
> erlang:trace(all, false,[call,{tracer,Rcv}]).
```

## Specify arguments to trace?
Use match spec:
```erlang
   Ms = dbg:fun2ms(fun([X]) when X == 3.14 -> return_trace() end).
```
The `Ms` gives us a return value
```erlang
   erlang:trace(all,true,[call, {tracer, Rcv}]).
   erlang:trace_pattern({math,sin,1},Ms).

   math:sin(1).     %% no trace
0.8414709848078965

   math:sin(3.14).  %% trace records about the call and the return value
{trace,<0.104.0>,call,{math,sin,[3.14]}}
0.0015926529164868282
{trace,<0.104.0>,return_from,{math,sin,1},0.0015926529164868282}

   erlang:trace(all,false,[call, {tracer, Rcv}]).  %% stopped tracing
   math:sin(3.14).  %% no longer tracing
0.0015926529164868282

```