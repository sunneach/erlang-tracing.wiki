# using Erlang dbg module in Elixir for tracing

Prepare the Echo server to study
```elixir
   defmodule Echo do     
      def start do
         spawn(&loop/0)
      end

      defp loop do
          receive do
             m -> IO.inspect(m)
                  loop()
          end
      end
   end

   echo = Echo.start()
#PID<0.218.0>
```
## Example 1. Trace all actions in a certain process
```elixir
     :dbg.tracer()      # :dbg module has its own tracer
     :dbg.p(echo, :all)
     send(echo, :hi)    # a slew of tracing data:
:hi
:hi
(<0.218.0>) in {'Elixir.Echo',loop,0} (Timestamp: {1633,194976,262121})
iex(46)> (<0.218.0>) << hi (Timestamp: {1633,194976,262122})
(<0.218.0>) gc_minor_start [{wordsize,11}, ... skipped
(<0.218.0>) gc_minor_end ... skipped ...
(<0.218.0>) <0.65.0> ! {io_request,<0.218.0>,
                                   #Ref<0.3176856020.1409548295.192147>,
                                   {put_chars,unicode,<<":hi\n">>}} (Timestamp: {1633,
                                                                                 194976,
                                                                                 262127})
(<0.218.0>) out {io,execute_request,2} (Timestamp: {1633,194976,262128})
(<0.218.0>) in {io,execute_request,2} (Timestamp: {1633,194976,262129})
(<0.218.0>) << {io_reply,#Ref<0.3176856020.1409548295.192147>,ok} (Timestamp: {1633,
                                                                               194976,
                                                                               262130})
(<0.218.0>) out {'Elixir.Echo',loop,0} (Timestamp: {1633,194976,262131})

      :dbg.stop_clear() # let us stop tracing
:ok
iex(48)> send(echo,:hi) # no more tracing:
:hi
:hi
```

## Example 2. Trace function call math:sin for all processes

```elixir
   :dbg.tracer()
   :dbg.p(:all,:c)
   :dbg.tpl(:math, :sin, 1, :x)
   :math.sin(1)
(<0.105.0>) call math:sin(1)
(<0.105.0>) returned from math:sin/1 -> 0.8414709848078965
0.8414709848078965
   :dbg.stop_clear()
```
## Example 3. Trace function call math:sin in all processes with the argument 3.14 only
```elixir
    [{x,z,[y]}] = :dbg.fun2ms(fn([x]) when x == 3.14 -> :return_trace end)

    ms = [{x,z,[{y}]}]  # now we have a match spec
[{[:"$1"], [{:==, :"$1", 3.14}], [{:return_trace}]}]

    :dbg.tracer()
    :dbg.p(:all,:c)
    :dbg.tpl(:math, :sin, 1, ms)

    :math.sin(1) # no trace as expected:
0.8414709848078965

    :math.sin(3.14) # now the call and the return values as expected:
(<0.105.0>) call math:sin(3.14)
(<0.105.0>) returned from math:sin/1 -> 0.0015926529164868282
0.0015926529164868282

```