     
# using recon_trace module in Erlang
       
- clone the  repo:         https://github.com/ferd/recon
- build the recon library
- cd PATH_TO_RECON/.../ebin

- create a test process module
```erlang
-module(esin).
-export([start/0]).

start() ->
    spawn(fun() -> loop() end).

loop() ->
    receive 
          X -> 
              Y = math:sin(X),
              io:format("sin(~p) = ~p~n",[X,Y]),
              loop()
    end.
```        
Let's start our Sine server and check it out:
```erlang
     c(esin).
     Esin = esin.start()
<0.96.0>

     Esin ! 1.57.
sin(1.57) = 0.9999996829318346
1.57

     Esin ! 3.14.
sin(3.14) = 0.0015926529164868282
3.14
```
it works! Let us trace it.

##   Example 1.  trace `math.sin` in a process of choice
and limit number of tracing records to 5.
```erlang
49> recon_trace:calls({math,sin,return_trace},5,[{pid,Esin}]).
1


50> math:sin(1.57). %% no trace - not in Esin process
0.9999996829318346


51> Esin ! 1.57.    %% now with the trace!
sin(1.57) = 0.9999996829318346

3:58:19.849000 <0.96.0> math:sin(1.57)
1.57

3:58:19.849000 <0.96.0> math:sin/1 --> 0.9999996829318346
```
The `sin(Pi = 3.14)` also gives us a trace in the `Esin` process:
```erlang
52> Esin ! 3.14.
sin(3.14) = 0.0015926529164868282
4:1:23.104000 <0.96.0> math:sin(3.14)
3.14
4:1:23.104000 <0.96.0> math:sin/1 --> 0.0015926529164868282
```
And we clear recon tracing setup for the next exercise:
```erlang
          recon_trace:clear().
```

## Example 2.  trace `math:sin` calls in all processes and all arguments
   and limit number of tracing records to 7.
```erlang
   recon_trace:calls({math,sin,return_trace},7).
   math:sin(1.57). %% trace expected
   math:sin(3.14). %% trace expected
   Esin ! 1.57.    %% trace expected
   Esin ! 3.14.    %% trace expected, let see the session:
sin(3.14) = 0.0015926529164868282

4:9:14.296000 <0.96.0> math:sin(3.14)
3.14

4:9:14.296000 <0.96.0> math:sin/1 --> 0.0015926529164868282
```
And clear the settings.
```erlang
          recon_trace:clear().
```
##   Example 3.  trace `math:sin` calls for a single process and the argument value 3.14 only
   and limit number of tracing records to 7.

   1) preparing matchspec `Ms`. The `dbg:fun2ms` gives a correct result:
```erlang
Ms = dbg:fun2ms(fun([X]) when X == 3.14 -> return_trace() end).
[{['$1'],[{'==','$1',3.14}],[{return_trace}]}]
```
   2) using the match spec Ms:
```erlang
   recon_trace:calls({math,sin,Ms},7,[{pid, Esin}]).

   math:sin(1.57).  # no trace - wrong process, wrong argument
   Esin ! 1.57.     # no trace - right process, wrong argument

   math:sin(3.14).  # no trace - wrong process, right argument
   Esin ! 3,14.     # trace - all match
```
here is the actual session:
```erlang
63> recon_trace:calls({math,sin,Ms},7,[{pid, Esin}]).
1
64> math:sin(1.57).
0.9999996829318346


65> Esin ! 1.57.
sin(1.57) = 0.9999996829318346
1.57

66> math:sin(3.14).
0.0015926529164868282


67> Esin! 3.14.    
sin(3.14) = 0.0015926529164868282

4:19:24.155000 <0.96.0> math:sin(3.14)
3.14
    
4:19:24.171000 <0.96.0> math:sin/1 --> 0.0015926529164868282
```
