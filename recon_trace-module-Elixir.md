       
# using :recon_trace in Elixir
       
- clone the  repo:         https://github.com/ferd/recon
- build it using their instructions.

  I used `rebar3 compile`
- cd to the _path_to_recon_ebin_. In my case it is:

  `D:\src\erlang\recon\_build\default\lib\recon\ebin`

- start Elixir shell, e.g. `iex`
- create a test process:
 ```elixir      
          defmodule Esin do
               def start do
                  spawn(&loop/0)
               end
           
               def loop do
                  receive do
                      x -> y = :math.sin(x); IO.inspect(y)
                           loop()
                  end
               end
          end

          esin = Esin.start()
#PID<0.204.0>
```

##   Example 1.  trace `:math.sin` for a chosen process
and limit number of tracing records to 5.
```elixir     
          :recon_trace.calls({:math,:sin,:return_trace},5,{:pid,esin})
          :math.sin(1.57) # trace not given
0.9999996829318346
          
          :send(esin, 3.14)  # trace expected because in esin process
0.0015926529164868282
17:15:15.167000 <0.204.0> math:sin(3.14)
3.14
17:15:15.171000 <0.204.0> math:sin/1 --> 0.0015926529164868282
```
clear recon tracing:
```elixir
          recon_trace:clear()
```

## Example 2.  trace `:math.sin` calls for all processes and all arguments
   and limit number of tracing records to 5.
```elixir
          :recon_trace.calls({:math,:sin,:return_trace},5)
          :math.sin(1.57) # trace expected
          :math.sin(3.14) # trace
          :recon_trace.clear()
```
##   Example 3.  trace `:math.sin` calls for a single process and the argument value 3.14 only
   and limit number of tracing records to 5.

   1) preparing matchspec `ms`
```elixir   
[{x,y,[z]}] = :dbg.fun2ms(fn([x]) when x == 3.14 -> :return_trace end)     
[{[:"$1"], [{:==, :"$1", 3.14}], [:return_trace]}]
iex(47)> ms = [{x,y,[{z}]}]
[{[:"$1"], [{:==, :"$1", 3.14}], [{:return_trace}]}]
```
   2) using the match spec
```elixir
   :recon_trace.calls({:math,:sin,ms},5,[{:pid, esin}])

   :math.sin(1.57)  # no trace - wrong process, wrong argument
   send(esin, 1.57) # no trace - right process, wrong argument

   :math.sin(3.14)  # no trace - wrong process, right argument
   send(esin, 3,14) # trace - all match
```