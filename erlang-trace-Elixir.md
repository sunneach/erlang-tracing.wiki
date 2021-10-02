# Tracing with help of `:erlang.trace/3` method in Elixir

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

```elixir
defmodule TraceReceiver do

  def start do
      spawn(&loop/0)
  end

  defp loop do
    receive do
        msg -> 
               IO.inspect(msg)
               loop()
    end
  end
end
```   
Then lanch the receiver
```elixir
   > rcv = TraceReceiver.start() ## This is our receiver process id
#PID<0.137.0>

```
We will assume the Rcv is defined for all our exercises.
Now keep typing in the shell:
## Example 1. Trace all activity.
In the shell:
```elixir
    > echo = TraceReceiver.start() 
    #PID<0.152.0>
                          
    > :erlang.trace(echo,true, [:all,{:tracer, rcv}])
```
We are ready to trace the echo process.
```elixir
> send(echo, :hi)
:hi
:hi
{:trace_ts, #PID<0.152.0>, :in, {TraceReceiver, :loop, 0}, 2,
 {1633, 190480, 479000}}
{:trace_ts, #PID<0.152.0>, :receive, :hi, 2, {1633, 190480, 479001}}
{:trace_ts, #PID<0.152.0>, :send,
 {:io_request, #PID<0.152.0>, #Reference<0.3176856020.1409548290.192083>,
  {:put_chars, :unicode, ":hi\n"}}, #PID<0.65.0>, 2, {1633, 190480, 479002}}
{:trace_ts, #PID<0.152.0>, :out, {:io, :execute_request, 2}, 2,
 {1633, 190480, 479003}}
{:trace_ts, #PID<0.152.0>, :in, {:io, :execute_request, 2}, 3,
 {1633, 190480, 479004}}
{:trace_ts, #PID<0.152.0>, :receive,
 {:io_reply, #Reference<0.3176856020.1409548290.192083>, :ok}, 3,
 {1633, 190480, 479005}}
{:trace_ts, #PID<0.152.0>, :out, {TraceReceiver, :loop, 0}, 3,
 {1633, 190480, 479006}}
```
So we have a bunch of activity sent to our receiver `rcv` for display.

To stop testing, issue 
```erlang
   > :erlang.trace(echo, false, [:all, {:tracer,rcv}])
1
7> send(echo, :hi).
:hi
:hi
```
no tracing now.

## Example 2. Trace function calls.
```elixir
   :erlang.trace(:all, true, [:call,{:tracer, rcv}])
58 
   :erlang.trace_pattern({:math, sin, 1}, true)
1
   :math.sin(1).
0.8414709848078965
{:trace, #PID<0.105.0>, :call, {:math, :sin, [1]}}
> ...
```
So we have a record about the function call.

To stop tracing:
```erlang
> :erlang:trace(:all, false, [:call, {:tracer, rcv}])
```

## Example 3. Specify functional arguments to trace
Use the match spec to trace only _sin(Pi_=_3.14)_
```elixir
   ms0 = :dbg.fun2ms(fn([x]) when x == 3.14 -> :return_trace end)
[{[:"$1"], [{:==, :"$1", 3.14}], [:return_trace]}]
```
The `ms0` needs to be corrected to behave properly
```elixir
   [{x,z,[y]}] = ms0
   ms = [{x,z,[{y}]}] 
[{[:"$1"], [{:==, :"$1", 4}], [{:return_trace}]}]
```
The match spec `ms` gives us a return value:
```elixir
   :erlang.trace(:all, true, [:call, {:tracer, rcv}]).
58
   :erlang.trace_pattern({:math, :sin, 1}, ms).
1
   :math.sin(1)     # no tracing info
0.8414709848078965

   math:sin(3.14).  # trace records about the call and the return value
{:trace, #PID<0.105.0>, :call, {:math, :sin, [3.14]}}
0.0015926529164868282
{:trace, #PID<0.105.0>, :return_from, {:math, :sin, 1}, 0.0015926529164868282}

   :erlang.trace(:all,false,[:call, {:tracer, rcv}]).  # stopped tracing
58
   math:sin(3.14).  %% no longer tracing
0.0015926529164868282

```