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

Let us jump into the real scenario first:
## Example 0: trace all calls and messages the module deals with.

Let us do the same thing as in [Erlang](https://github.com/sunneach/erlang-tracing/wiki/erlang-trace):

The file `AnApp.ex` has:
```elixir
defmodule AnApp do
    def start do
        spawn(&loop/0)
    end

    def loop do
        receive do
            {From, x} -> send(From, __MODULE__.f1(x))
            _ -> :ok
        end
    __MODULE__.loop()
    end

    def f1(x) do
        f2(x)
    end

    defp f2(x) do
        sin(x)
    end

    defp sin(x) do
        :math.sin(x)
    end
end
```
Here the functions `f2` and `f3` are private, so could be called locally only.

Also let us store our receiver into a file `TraceRexeiver.ex`:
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
### The trace session:
```elixir
Erlang/OTP 24 [erts-12.0] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Interactive Elixir (1.12.2) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)> cd "d:/src/elixir/my_working_folder"
d:/src/elixir/my_working_folder

iex(3)> require AnApp
AnApp
iex(5)> s = AnApp.start
#PID<0.111.0>

iex(7)> require TraceReceiver  
TraceReceiver
iex(9)> rcv = TraceReceiver.start
#PID<0.116.0>
```
now the app and the receiver are set.

We want to trace all calls of the AnApp functions, including the local calls.
```elixir
iex(11)> :erlang.trace_pattern({AnApp,:'_',:'_'},[{:'_', [], [{:return_trace}]}],[:local])
10
iex(13)> :erlang.trace(:all, true, [:call, {:tracer, rcv}])
58
```
We also need all messages sent and received by the process `s`, described in our `AnApp`:
```elixir
iex(15)> :erlang.trace(s, true, [:send, {:tracer, rcv}, :receive, {:tracer, rcv}])
1
```
Let us try the direct call:
```elixir
iex(17)> AnApp.f1 1.57
{:trace, #PID<0.105.0>, :call, {AnApp, :__info__, [:macros]}}
{:trace, #PID<0.105.0>, :return_from, {AnApp, :__info__, 1}, []}
{:trace, #PID<0.105.0>, :call, {AnApp, :__info__, [:deprecated]}}
{:trace, #PID<0.105.0>, :return_from, {AnApp, :__info__, 1}, []}
0.9999996829318346
{:trace, #PID<0.105.0>, :call, {AnApp, :f1, [1.57]}}
{:trace, #PID<0.105.0>, :call, {AnApp, :f2, [1.57]}}
{:trace, #PID<0.105.0>, :call, {AnApp, :sin, [1.57]}}
{:trace, #PID<0.105.0>, :return_from, {AnApp, :sin, 1}, 0.9999996829318346}
{:trace, #PID<0.105.0>, :return_from, {AnApp, :f2, 1}, 0.9999996829318346}
{:trace, #PID<0.105.0>, :return_from, {AnApp, :f1, 1}, 0.9999996829318346}
```
There is a lot of extra Elixir-ish traces, besides our interesting calls.

Let us send a message to run the math in the process `s`:
```elixir
iex(19)> send(s , {rcv, 1.57})
{:trace, #PID<0.111.0>, :receive, {#PID<0.116.0>, 1.57}}
{#PID<0.116.0>, 1.57}
{:trace, #PID<0.111.0>, :call, {AnApp, :f1, [1.57]}}
{:trace, #PID<0.111.0>, :call, {AnApp, :f2, [1.57]}}
{:trace, #PID<0.111.0>, :call, {AnApp, :sin, [1.57]}}
{:trace, #PID<0.111.0>, :return_from, {AnApp, :sin, 1}, 0.9999996829318346}
{:trace, #PID<0.111.0>, :return_from, {AnApp, :f2, 1}, 0.9999996829318346}
{:trace, #PID<0.111.0>, :return_from, {AnApp, :f1, 1}, 0.9999996829318346}
{:trace, #PID<0.111.0>, :send, 0.9999996829318346, #PID<0.116.0>}
0.9999996829318346
{:trace, #PID<0.111.0>, :call, {AnApp, :loop, []}}
```
Now all the work happened remotely in the process `s` (<0.111.0>)!

Let us now look at the individual pieces.

First, in the shell define

## The Naive Receiver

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
Then launch the receiver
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
