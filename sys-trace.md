## `sys:trace` - gen_server
If you have a gen_server, the `sys:trace` will show the messages to and from the server, and the state changes.

Here is our `an_app` server, upgraded to the `gen_server`, it represents an in-memory ke-value storage, implemented with the help of erlang map:
```erlang
-module(an_app).
-behaviour(gen_server).
-export([rpc/2, get/1, set/2, del/1,
         rpc/1,
         stop/0,
         f1/1, sin/1, bad/1]).


%% gen_server callbacks
-export([start_link/0,init/1,
         handle_call/3, handle_cast/2, handle_info/2
	     ,terminate/2
         ,code_change/3
         ]).

%% gen_server

start_link() -> gen_server:start_link({local, ?MODULE}, ?MODULE, #{}, []).
init(X) -> 
   process_flag(trap_exit, true),
   {ok, X}.

handle_call({chain,X}, _From, State) when is_number(X) ->
    {reply, f1(X), State};
handle_call({do, F,X}, _From, State) when is_number(X), is_atom(F) ->
    {reply, ?MODULE:F(X), State};
handle_call({get, K}, _From, State) ->
    V = maps:find(K, State),
    {reply, V, State};
handle_call(stop, _From, Tab) -> {stop, normal, stopped, Tab}.

handle_cast({set, K, V}, State) ->
    NewState  = State#{K => V},
    {noreply, NewState};
handle_cast({del, K}, State) ->
    NewState = maps:remove(K,State),
    {noreply, NewState};
handle_cast(_Msg, State) -> {noreply, State}.

handle_info(_Info, State) -> {noreply, State}.

terminate(_Reason, _State) -> ok.

code_change(_OldVsn, State, _Extra) -> {ok, State}.


%% API
stop() -> gen_server:call(?MODULE, stop).

get(K)   -> gen_server:call(?MODULE, {get, K}).

set(K,V) -> gen_server:cast(?MODULE, {set, K, V}).
del(K)   -> gen_server:cast(?MODULE, {del, K}).

rpc(X) when is_number(X) -> gen_server:call(?MODULE, {chain, X}).
rpc(F,X) when is_atom(F), is_number(X) -> gen_server:call(?MODULE, {do, F, X}).

bad(MustBeAList)-> list_to_pid(MustBeAList).

f1(X) ->
    f2(X).     %% a local call to f2
    
f2(X) ->
    math:sin(X).
    
sin(X) -> rpc(f1,X).
```

And the typical console tracing session:

```erlang
145> c(an_app).              
{ok,an_app}
146> an_app:start_link().    
{ok,<0.357.0>}
147> sys:trace(an_app, true).
ok
```
We expect sin(5 * Pi/2) equal to 1:
```erlang
148> an_app:sin(1.57*5).     
*DBG* an_app got call {do,f1,7.8500000000000005} from <0.355.0>
*DBG* an_app sent 0.9999920733059188 to <0.355.0>, new state #{}
0.9999920733059188
149> 
```
the same for sin(Pi / 2)  :
```erlang
149> an_app:sin(1.57).  
*DBG* an_app got call {do,f1,1.57} from <0.355.0>
*DBG* an_app sent 0.9999996829318346 to <0.355.0>, new state #{}
0.9999996829318346
```
let us add several keys into our store:
```erlang
150> an_app:set(k1, v1).     
*DBG* an_app got cast {set,k1,v1}
ok
*DBG* an_app new state #{k1 => v1}
151> an_app:set(k2, v2).
*DBG* an_app got cast {set,k2,v2}
ok
*DBG* an_app new state #{k1 => v1,k2 => v2}
152> an_app:set(k3, v3).
*DBG* an_app got cast {set,k3,v3}
ok
*DBG* an_app new state #{k1 => v1,k2 => v2,k3 => v3}
153> an_app:get(k2).    
```
We can ask for the value matching the key `k2`:
```erlang
*DBG* an_app got call {get,k2} from <0.355.0>
*DBG* an_app sent {ok,v2} to <0.355.0>, new state #{k1 => v1,k2 => v2,
                                                    k3 => v3}
{ok,v2}
```
non-existing keys will return an `error` atom:
```erlang
154> an_app:get(k22).
*DBG* an_app got call {get,k22} from <0.355.0>
*DBG* an_app sent error to <0.355.0>, new state #{k1 => v1,k2 => v2,k3 => v3}
error
```
and we can silently remove existing and non-existing keys:
```erlang
155> an_app:del(k22).
*DBG* an_app got cast {del,k22}
ok
*DBG* an_app new state #{k1 => v1,k2 => v2,k3 => v3}
156> an_app:del(k3). 
*DBG* an_app got cast {del,k3}
ok
*DBG* an_app new state #{k1 => v1,k2 => v2}
```
let us stop tracing:
```erlang
157> sys:trace(an_app, false). 
ok
160> an_app:sin(1.57).   
0.9999996829318346
161> an_app:set(k3, v3). 
ok
162> an_app:get(k3).     
{ok,v3}
163> an_app:del(k3).
ok
164> an_app:set(k1, v1).
ok
165> an_app:set(k2, v2).
ok
```
We still can see the current state:
```erlang
166> sys:get_state(an_app).
#{k1 => v1,k2 => v2}
167> 
```
or even set a desired state:
```erlang
182> sys:replace_state(an_app,fun(_)->#{key => value} end).
#{key => value}
183> sys:get_state(an_app).                    
#{key => value}
```