## a test application
```elixir
defmodule AnApp do

    def vsn do
        1001
    end

    def start do
        spawn(&loop/0)
    end

    def rpc(app, arg) do
        send(app, {self(), arg})
        receive do
            answer -> answer
        after 100 -> IO.inspect("rpc timeout")
        end
    end
        
    def loop do
        receive do
            {recipient, {:bad,x}} -> send(recipient, __MODULE__.bad(x))
            {recipient, x} -> send(recipient, __MODULE__.f1(x))
            _ -> :ok
        end
    __MODULE__.loop()
    end

    def f1(x) do
        f2(x)
    end

    def f2(x) do
        sin(x)
    end

    def sin(x) do
        :math.sin(x)
    end
    
    def bad(x) do
        String.upcase(x)
    end
end
```
## Example session
```elixir
Erlang/OTP 24 [erts-12.0] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Interactive Elixir (1.12.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> cd "path_to_tracing"
path_to_tracing
```
This is our test process `app`:
```elixir
iex(2)> app = AnApp.start
#PID<0.108.0>
```
Let us prepare our matchspec `ms`: accept only the argument 3.14 for tracing calls:
```elixir
iex(3)> [{x,y,[z]}] = :dbg.fun2ms(fn([x]) when x == 3.14 -> :return_trace end)
[{[:"$1"], [{:==, :"$1", 3.14}], [:return_trace]}]
iex(4)> ms = [{x,y,[{z}]}]
[{[:"$1"], [{:==, :"$1", 3.14}], [{:return_trace}]}]
```
A sanity check works:
```elixir
iex(5)> AnApp.rpc(app,1.57)
0.9999996829318346
```
Let us start tracing now:
```elixir
iex(6)> :vet_trace.trace(AnApp,app)
58
```
No restrictions - too much output:
```elixir
iex(7)> AnApp.rpc(app,1.57)        
0.9999996829318346
2021-10-20 08:59:02.099000-04:00 <0.105.0> 'Elixir.AnApp':'__info__'(macros)    
2021-10-20 08:59:02.131000-04:00 <0.105.0> 'Elixir.AnApp':'__info__'/1 ==> []
2021-10-20 08:59:02.131000-04:00 <0.105.0> 'Elixir.AnApp':'__info__'(deprecated)       
2021-10-20 08:59:02.131000-04:00 <0.105.0> 'Elixir.AnApp':'__info__'/1 ==> []
2021-10-20 08:59:02.131000-04:00 <0.105.0> 'Elixir.AnApp':rpc(<0.108.0>,1.57)   
2021-10-20 08:59:02.131000-04:00 <0.108.0> << {<0.105.0>,1.57} 
2021-10-20 08:59:02.131000-04:00 <0.108.0> 'Elixir.AnApp':f1(1.57)       
2021-10-20 08:59:02.131000-04:00 <0.108.0> 'Elixir.AnApp':f2(1.57)       
2021-10-20 08:59:02.131000-04:00 <0.108.0> 'Elixir.AnApp':sin(1.57)       
2021-10-20 08:59:02.131000-04:00 <0.108.0> 'Elixir.AnApp':sin/1 ==> 0.9999996829318346
2021-10-20 08:59:02.131000-04:00 <0.108.0> 'Elixir.AnApp':f2/1 ==> 0.9999996829318346
2021-10-20 08:59:02.146000-04:00 <0.108.0> 'Elixir.AnApp':f1/1 ==> 0.9999996829318346
2021-10-20 08:59:02.146000-04:00 <0.108.0> 0.9999996829318346 >> <0.105.0>
2021-10-20 08:59:02.146000-04:00 <0.108.0> 'Elixir.AnApp':loop()      
2021-10-20 08:59:02.146000-04:00 <0.105.0> 'Elixir.AnApp':rpc/2 ==> 0.9999996829318346
```
Let us introduce our match spec:

> always stop the tracer before changes!

```elixir
iex(8)> :vet_trace.stop            
tracing of {'Elixir.AnApp',<0.108.0>} stopped.
vet_tracer stopped
:ok
iex(9)> :vet_trace.trace(AnApp,ms,app) ## now with the ms
58
iex(10)> AnApp.rpc(app,1.57)           
2021-10-20 08:59:34.860000-04:00 <0.108.0> << {<0.105.0>,1.57} 
0.9999996829318346
2021-10-20 08:59:34.860000-04:00 <0.108.0> 0.9999996829318346 >> <0.105.0>
iex(11)> AnApp.rpc(app,3.14)
2021-10-20 08:59:44.048000-04:00 <0.108.0> << {<0.105.0>,3.14} 
0.0015926529164868282
2021-10-20 08:59:44.048000-04:00 <0.108.0> 'Elixir.AnApp':f1(3.14)        
2021-10-20 08:59:44.048000-04:00 <0.108.0> 'Elixir.AnApp':f2(3.14)        
2021-10-20 08:59:44.048000-04:00 <0.108.0> 'Elixir.AnApp':sin(3.14)        
2021-10-20 08:59:44.064000-04:00 <0.108.0> 'Elixir.AnApp':sin/1 ==> 0.0015926529164868282
2021-10-20 08:59:44.064000-04:00 <0.108.0> 'Elixir.AnApp':f2/1 ==> 0.0015926529164868282
2021-10-20 08:59:44.064000-04:00 <0.108.0> 'Elixir.AnApp':f1/1 ==> 0.0015926529164868282
2021-10-20 08:59:44.064000-04:00 <0.108.0> 0.0015926529164868282 >> <0.105.0>
```
... now the output is a bit shorter

``` elixir
iex(12)> :vet_trace.stop               
tracing of {{'Elixir.AnApp','_','_'},<0.108.0>} stopped.
vet_tracer stopped
:ok
```
Let us limit the trace to 5 records:
```elixir
iex(16)> :vet_trace.trace(AnApp,ms,app,5)
58
iex(17)> AnApp.rpc(app,3.14)             
2021-10-20 09:00:52.018000-04:00 <0.108.0> << {<0.105.0>,3.14} 
0.0015926529164868282
2021-10-20 09:00:52.018000-04:00 <0.108.0> 'Elixir.AnApp':f1(3.14)        
2021-10-20 09:00:52.018000-04:00 <0.108.0> 'Elixir.AnApp':f2(3.14)        
2021-10-20 09:00:52.018000-04:00 <0.108.0> 'Elixir.AnApp':sin(3.14)        
2021-10-20 09:00:52.018000-04:00 <0.108.0> 'Elixir.AnApp':sin/1 ==> 0.0015926529164868282
limit of 5 records reached.
```
the output is limited.

### Let us specify the method:
```elixir
iex(18)> :vet_trace.stop                 
tracing of {{'Elixir.AnApp','_','_'},<0.108.0>} stopped.
vet_tracer stopped
:ok
iex(19)> :vet_trace.trace({AnApp,:sin,1}, ms, app,5)
58
iex(20)> AnApp.rpc(app,3.14)                        
2021-10-20 09:19:25.412000-04:00 <0.108.0> << {<0.105.0>,3.14} 
0.0015926529164868282
2021-10-20 09:19:25.412000-04:00 <0.108.0> 'Elixir.AnApp':sin(3.14)        
2021-10-20 09:19:25.428000-04:00 <0.108.0> 'Elixir.AnApp':sin/1 ==> 0.0015926529164868282
2021-10-20 09:19:25.428000-04:00 <0.108.0> 0.0015926529164868282 >> <0.105.0>
```
and our 5 records limit is still enough to show all relevant data.