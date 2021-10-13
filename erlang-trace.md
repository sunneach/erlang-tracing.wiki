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
* the module/function/arity which we want to trace - the **trace pattern**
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
## Example 1. Trace all activity of a process.
For the process we can choose our `trace_receiver` as an echo server for it will work just fine:
```erlang
    > Echo = trace_receiver:start().   %% started the echo server
    <0.83.0>                           
    > erlang:trace(
                    Echo,                %% only the Echo process gets traced
                    true,                 %% we are starting tracing
                    [ 
                       all,               %% we are looking for all activity
                       {tracer, Rcv}      %% here is our receiver (they call it tracer)
                    ]).
```
We don't specify the function to trace.

Now We are ready to trace the call.
```erlang

> Echo ! msg.

{trace_ts,<0.83.0>,in,{trace_receiver,loop,0},7,{1633,189598,824266}}
msg
msg
{trace_ts,<0.83.0>,'receive',msg,7,{1633,189598,824267}}
{trace_ts,<0.83.0>,send,
          {io_request,<0.83.0>,#Ref<0.3300836447.725090311.158174>,
                      {put_chars,unicode,io_lib,format,["~p~n",[msg]]}},
          <0.65.0>,7,
          {1633,189598,824268}}
{trace_ts,<0.83.0>,out,{io,execute_request,2},7,{1633,189598,824269}}
{trace_ts,<0.83.0>,in,{io,execute_request,2},7,{1633,189598,824270}}
{trace_ts,<0.83.0>,gc_minor_start,
  ... skipped ...
```
So we have a bunch of activity sent to our receiver process id `Rcv` to display.

To stop testing, we issue
```erlang
> erlang:trace(Echo, false, [all, {tracer,Rcv}]). %% exactly as above, but with `false` instead of `true`.
1
7> Echo ! msg. 
msg
msg
```
so there is no more tracing now.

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
## Example 3. Things went wrong: somewhat realistic scenario.

I have created a module and want to trace all calls I have within.
Here is an the example of `an_app.erl` - 

a simple application which can accept calls,
make internal and external calls and send/receive messages.
```Erlang
-module(an_app).
-vsn(66).
-export([start/0,f1/1,sin/1,loop/0]).

start() ->
    spawn(?MODULE,loop,[]).
    
loop() ->
    receive
        {From,X} -> 
            From ! ?MODULE:f1(X);
        _ ->
            ok
    end,
    ?MODULE:loop().

f1(X) ->
    f2(X).    %% a local call to f2
    
f2(X) ->
    sin(X).   %% a local call to sin
    
sin(X) ->
    math:sin(X).    
```
So let's start our app and try to trace it. In the shell:
```erlang

61> c(an_app).
62> an_app:sin(1.57).
0.9999996829318346
63> S = an_app:start().
<0.153.0>
64> S ! {self(), 1.57}.
{<0.148.0>,1.57}
65> flush().
Shell got 0.9999996829318346
ok
```
... as expected. So a sanity check is OK.

Let us trace it with displaying return values.

We expected to see the `f1` calling `f2` and then `f2` calling our `sin`:
```erlang
66> erlang:trace_pattern({an_app,'_','_'},[{'_', [], [{return_trace}]}]).
6
67> erlang:trace(all, true, [call, {tracer, Rcv}]).                 
43

68> an_app:sin(1.57).
{trace,<0.148.0>,call,{an_app,sin,[1.57]}}
{trace,<0.148.0>,return_from,{an_app,sin,1},0.9999996829318346}
0.9999996829318346
```
Awesome! Let's move on:
```erlang
69> an_app:f1(1.57).                                                
{trace,<0.148.0>,call,{an_app,f1,[1.57]}}
0.9999996829318346
{trace,<0.148.0>,return_from,{an_app,f1,1},0.9999996829318346}
```
Hey, hey!.. Is that it? 

Where are the expected calls to `f2` and the `sin`?

Let us try it through the message:
```Erlang
70> S!{self(), 1.57}.
{trace,<0.153.0>,call,{an_app,f1,[1.57]}}
{<0.148.0>,1.57}
{trace,<0.153.0>,return_from,{an_app,f1,1},0.9999996829318346}
{trace,<0.153.0>,call,{an_app,loop,[]}}
```
The same thing: our `f2` and `sin` are not being traced! 

## What is going on? 

***

**The local calls are not traced by default!!!**

***

> The `f1` calls `f2` "locally", unlike the `loop` which\
> is calling itself via module specification: `?MODULE:loop()`\
> as well as `f1` via `?MODULE:f1(X)`. These are not the local calls,\
> so they are traced.

Let us change that. We let the library know that 
we need the _local_ calls to be traced as well.

Stop our previous trace setup:
```erlang
71> erlang:trace(all, false, [call, {tracer, Rcv}]).
```
Let us add local calls to the trace pattern:
```erlang
72> erlang:trace_pattern({an_app,'_','_'},[{'_', [], [{return_trace}]}],[local]).
7

73> erlang:trace(all, true, [call, {tracer, Rcv}]).                         
43
```
now let us repeat our actions:
```Erlang
74> S!{self(), 1.57}.                                                       
{trace,<0.153.0>,call,{an_app,f1,[1.57]}}
{<0.148.0>,1.57}
{trace,<0.153.0>,call,{an_app,f2,[1.57]}}
{trace,<0.153.0>,call,{an_app,sin,[1.57]}}
{trace,<0.153.0>,return_from,{an_app,sin,1},0.9999996829318346}
{trace,<0.153.0>,return_from,{an_app,f2,1},0.9999996829318346}
{trace,<0.153.0>,return_from,{an_app,f1,1},0.9999996829318346}
{trace,<0.153.0>,call,{an_app,loop,[]}}
```
Now we are talking: the whole chain `f1 -- f2 -- sin` is shown.

And a direct call to `f1`:
```erlang
75> an_app:f1(1.57).                                                      
{trace,<0.148.0>,call,{an_app,f1,[1.57]}}
{trace,<0.148.0>,call,{an_app,f2,[1.57]}}
0.9999996829318346
{trace,<0.148.0>,call,{an_app,sin,[1.57]}}
{trace,<0.148.0>,return_from,{an_app,sin,1},0.9999996829318346}
{trace,<0.148.0>,return_from,{an_app,f2,1},0.9999996829318346}
{trace,<0.148.0>,return_from,{an_app,f1,1},0.9999996829318346}
```
... as expected.
Let us add message received and sent by `S`:
```erlang
 erlang:trace(S, true, [send, {tracer, Rcv}, 'receive', {tracer, Rcv}]).
```
Here each activity is accompanied with its own receiver,
but we keep things simple and use the `Rcv` for all.

The whole set will look like:
```erlang
S = an_app:start().
Rcv = trace_receiver:start().
erlang:trace_pattern({an_app,'_','_'},[{'_', [], [{return_trace}]}],[local]).
erlang:trace(all, true, [call, {tracer, Rcv}]).
erlang:trace(S, true, [send, {tracer, Rcv}, 'receive', {tracer, Rcv}]).
S ! {self(), 1.57}.
flush().
```
and the same in the shell:
```erlang
Erlang/OTP 24 [erts-12.0] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Eshell V12.0  (abort with ^G)
1> S = an_app:start().
<0.81.0>
2> 
2> Rcv = trace_receiver:start().
<0.83.0>
3> 
3> erlang:trace_pattern({an_app,'_','_'},[{'_', [], [{return_trace}]}],[local]).
7
4> 
4> erlang:trace(all, true, [call, {tracer, Rcv}]).
42
5> erlang:trace(S, true, [send, {tracer, Rcv}, 'receive', {tracer, Rcv}]).
1
6> S ! {self(), 1.57}.
{trace,<0.81.0>,'receive',{<0.79.0>,1.57}}
{<0.79.0>,1.57}
{trace,<0.81.0>,call,{an_app,f1,[1.57]}}
{trace,<0.81.0>,call,{an_app,f2,[1.57]}}
{trace,<0.81.0>,call,{an_app,sin,[1.57]}}
{trace,<0.81.0>,return_from,{an_app,sin,1},0.9999996829318346}
{trace,<0.81.0>,return_from,{an_app,f2,1},0.9999996829318346}
{trace,<0.81.0>,return_from,{an_app,f1,1},0.9999996829318346}
{trace,<0.81.0>,send,0.9999996829318346,<0.79.0>}
{trace,<0.81.0>,call,{an_app,loop,[]}}
7> flush().
Shell got 0.9999996829318346
ok
```