# using dbg module
## basic principles

The same information needs to be provided:
* prepare the tracer/receiver 
* where to trace?
  ** all processes
  ** a particular process
* what action to trace
  * all actions
  * call a function
  * send a message
  * ... etc
* what Module, function, arity to trace?
* what function arguments to trace?

## prepare the receiver. 
The `dbg` module has its own receiver,
so there is no need to provide one or refer to it later:
```erlang
    dbg:tracer().
```
## specify the processes and actions:
```erlang
    dbg:p(
       all,   %% all processes
         c    %% c for function calls
       ).
```
## specify module and function:
```erlang
   dbg:tpl(math,   %% module math
            sin,   %% function sim
              1,   %% taking a single argument
              x)   %% x will trace the return value
```
## which arguments we are interested in tracing - match  spec
The helper function `dbg:fun2ms` gives us the match spec.
What if we want to trace only `Pi = 3.14` as `sin` argument?
```erlang
   Ms = dbg:fun2ms(fun([X]) when X == 3.14 -> return_trace() end).
   dbg:tpl(math,   %% module math
            sin,   %% function sim
              1,   %% taking a single argument
              Ms)   %% x will trace the return value
```
## how to stop tracing and clear tracing setup:
```erlang
   dbg:stop_clear().
```
## Example 1. Trace all actions in a process Pid
```erlang
   > dbg:tracer().
   ...
   > Pid = spawn(fun() -> receive X ->io:format("received: ~p~n",[X]) end).
<0.159.0>
   > dbg:p(Pid, all).
   ...
   > Pid ! msg.
received: msg
(<0.159.0>) in {prim_eval,'receive',2} (Timestamp: {1633,153915,892027})
(<0.159.0>) << msg (Timestamp: {1633,153915,892028})
msg
... skipped a whole bunch of tracing 
(<0.159.0>) out_exited 0 (Timestamp: {1633,153915,892034})

   >dbg:stop_clear().
```
## Example 2. Trace function call math:sin for all processes
   only the input is shown
```erlang
   dbg:tracer().
   dbg:p(all,c).
   dbg:tpl(math, sin, 1, x).
   math:sin(1).
   ...

   dbg:stop_clear().
```
## Example 3. Trace function call math:sin for all processes with the argument 3.14
the whole shell session is shown
```erlang
   > dbg:tracer().
{ok,<0.150.0>}

   > dbg:p(all,c).
{ok,[{matched,nonode@nohost,44}]}

   > Ms = dbg:fun2ms(fun([X]) when X == 3.14 -> return_trace() end).
[{['$1'],[{'==','$1',3.14}],[{return_trace}]}]

   > dbg:tpl(math, sin, 1, Ms).
{ok,[{matched,nonode@nohost,1},{saved,1}]}

   > math:sin(1).   %% no trace
0.8414709848078965

   > math:sin(3.14). %% there will be trace
(<0.104.0>) call math:sin(3.14)
(<0.104.0>) returned from math:sin/1 -> 0.0015926529164868282
0.0015926529164868282

   dbg:stop_clear().
```


