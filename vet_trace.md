[The `vet_trace` module](https://github.com/sunneach/erlang-tracing/blob/main/src/vet_trace.erl) is a wrapper around `erlang:trace`.

It allows to trace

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

### you can specify trace record limit for each scenario as a last argument:
```erlang
%% allow only 5 tracing records to display
vet_trace(math, 5)
%% or
vet_trace(Pid, 5)
%% or
vet_trace:trace({math, sin, 1}, Ms, Pid, 5)
```
## Example. 
We want t trace a specified function with a specified argument, plus all the traffic to and from our process.

### the sample application
```erlang
-module(an_app).
-vsn(0.1).
-export([start/0, stop/1,
         f1/1, sin/1, loop/0, rpc/2, bad/1]).

start() ->
    spawn(fun() -> init() end).

rpc(App, X) ->
    App ! {self(),X},
    receive
        Msg -> Msg
    after 100
        -> rpc_timeout
    end.

init() ->
    ?MODULE:loop().

stop(Pid) -> Pid ! stop.

loop() ->
    receive
        {From,X} when is_number(X) ->       %% a number X passed will call f1(X)
            From ! ?MODULE:f1(X),
            ?MODULE:loop();
        {From, {F,X}} ->                    %% any function can be called remotely
            From! ?MODULE:F(X),
            ?MODULE:loop();
        Msg -> io:format("App: ~p~n",[Msg]) %% the message 'stop' will stop the process
    end.

bad(MustBeAList)-> list_to_pid(MustBeAList).  %% we can create an exception here by passing non-list

f1(X) ->
    f2(X).     %% a local call to f2
    
f2(X) ->
    sin(X).    %% a local call to sin
    
sin(X) ->
    math:sin(X).
```
### the shell session
```erlang
Erlang/OTP 24 [erts-12.0] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Eshell V12.0  (abort with ^G)
1> Ms = dbg:fun2ms(fun([X]) when X == 3.14 -> return_trace() end).
[{['$1'],[{'==','$1',3.14}],[{return_trace}]}]
2> c(an_app).
{ok,an_app}
3> c(vet_trace).
{ok,vet_trace}
4> App = an_app:start().
<0.92.0>
5> vet_trace:trace({an_app,sin,1},Ms,App,5).
42
```
let us try non-matching argument:
```erlang
6> an_app:rpc(App, 1.57).
0.9999996829318346
2021-10-20 07:14:22.088000-04:00 <0.92.0> << {<0.79.0>,1.57} 
2021-10-20 07:14:22.088000-04:00 <0.92.0> 0.9999996829318346 >> <0.79.0>
```
.. only the messages are shown, no calls.

How about an exception?
```erlang
21> an_app:rpc(App, {bad,an_atom}).          
2021-10-20 07:31:16.907669-04:00 <0.111.0> << {<0.114.0>,{bad,an_atom}}    %% here is the error trace
=ERROR REPORT==== 20-Oct-2021::07:31:16.911000 ===
Error in process <0.111.0> with exit value:
{badarg,[{erlang,list_to_pid,
                 [an_atom],
                 [{error_info,#{module => erl_erts_errors}}]},
         {an_app,bad,1,[{file,"an_app.erl"},{line,34}]},
         {an_app,loop,0,[{file,"an_app.erl"},{line,29}]}]}

rpc_timeout
```
... the error trace is shown.

### After an exception, the App needs to be restarted
```erlang
22> f(App). App = an_app:start().            
ok
23> App = an_app:start().
<0.121.0>
```
### The tracer needs to be restarted as well after exceptions:
```erlang
24> vet_trace:stop().                                           
tracing of {{an_app,sin,1},<0.111.0>} stopped.
vet_tracer stopped
ok
25> vet_trace:trace({an_app,sin,1},Ms,App,5).                   
43
```
## We can continue with the argument, matching the Ms spec:
```erlang
26> an_app:rpc(App, 3.14).                                      
2021-10-20 07:38:15.411881-04:00 <0.121.0> << {<0.114.0>,3.14} 
2021-10-20 07:38:15.411881-04:00 <0.121.0> an_app:sin0.0015926529164868282
(3.14)
2021-10-20 07:38:15.411881-04:00 <0.121.0> an_app:sin/1 ==> 0.0015926529164868282
2021-10-20 07:38:15.411881-04:00 <0.121.0> 0.0015926529164868282 >> <0.114.0>
```
... now the argument matches the spec, so the call of interest and all rpc messages are shown.

Let us extend the trace stream a bit, and

## and trace all module functions

First, restart the tracer:
```erlang
27> vet_trace:stop().                                     
tracing of {{an_app,sin,1},<0.121.0>} stopped.
vet_tracer stopped
ok
28> vet_trace:trace(an_app,Ms,App,5).                     
```
let us repeat the message and see the new trace:
```erlang
29> an_app:rpc(App, 3.14).                                
2021-10-20 07:47:05.830588-04:00 <0.121.0> << {<0.114.0>,3.14} 
2021-10-20 07:47:05.830588-04:00 <0.121.0> an_app:f10.0015926529164868282
(3.14)
2021-10-20 07:47:05.845588-04:00 <0.121.0> an_app:f2(3.14)   
2021-10-20 07:47:05.845588-04:00 <0.121.0> an_app:sin(3.14)   
2021-10-20 07:47:05.845588-04:00 <0.121.0> an_app:sin/1 ==> 0.0015926529164868282
limit of 5 records reached.
```
the trace is limited by 5 records, 

## let us remove the trace limit

Again, bounce the tracer first:
```erlang
30> vet_trace:stop().                
tracing of {{an_app,'_','_'},<0.121.0>} stopped.
vet_tracer stopped
ok
31> vet_trace:trace(an_app,Ms,App).  %% no more 5 records limit
43
32> an_app:rpc(App, 3.14).         
2021-10-20 07:50:13.200350-04:00 <0.121.0> << {<0.114.0>,3.14} 
2021-10-20 07:50:13.215341-04:00 <0.121.0> an_app:f10.0015926529164868282
(3.14)   
2021-10-20 07:50:13.215341-04:00 <0.121.0> an_app:f2(3.14)   
2021-10-20 07:50:13.215341-04:00 <0.121.0> an_app:sin(3.14)   
2021-10-20 07:50:13.215341-04:00 <0.121.0> an_app:sin/1 ==> 0.0015926529164868282
2021-10-20 07:50:13.215341-04:00 <0.121.0> an_app:f2/1 ==> 0.0015926529164868282
2021-10-20 07:50:13.215341-04:00 <0.121.0> an_app:f1/1 ==> 0.0015926529164868282
2021-10-20 07:50:13.215341-04:00 <0.121.0> 0.0015926529164868282 >> <0.114.0>
33> 
```
now we see the whole picture as expected.