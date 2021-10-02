# dbg module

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

## prepare the receiver:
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