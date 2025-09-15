# **MAST Model**

This document provides a general overview on MAST Model, a model for real-time systems in order to analyze and check the timing behavior of the applications, including schedulability anbalysis with hard timing requirements.

--- 
## **Processing Resources**
*Processing resources* represent resources that are capable of executing abstract activities. In our case, we have a single processing resource: *CPU*.

```
Processing_Resource (
   Type                 => Regular_Processor,
   Name                 => cpu,
   Max_Interrupt_Priority => 255,
   Min_Interrupt_Priority => 241,
   Worst_ISR_Switch     => 2.578E-06,
   System_Timer         =>
      ( Type          => Ticker,
        Worst_Overhead => 3.844E-06,
        Period         => 0.001000 ),
   Speed_Factor         => 1.00
);
```
We need to provide:
- range of interrupt priorities: `Last_System_Priority` < ..<= `Last_Interrupt_Priority`;
- ISR (*Interrupt Service Routine*) Overhead: just the overhead of the switch (neither the interrupt handlers that run at hardware and software priorities). It includes the management of the ECT (&Execution Time Clock*);
- *System Timer*: in our application we will use a Ticker.  
    Its `Period` corresponds to the max delay that self-suspended tasks can experience.  
    *MAST* accounts the scheduler as a periodic task τ₀ whose period is *p₀*, and this task has the highest priority among all tasks in the system. It’s execution time *c₀* corresponds to the amount of time the scheduler takes to service the clock interrupt (this time is spent even when there is no job in the pending queue), measured as the time taken to execute *Timer Interrupt Handler* (its WCET is provided as `Worst_Overhead`).

---
## **Schedulers**
They represent the scheduling policy used to manage the amount of CPU processing capacity. In our system, we will use *FPS* (*Fixed Priority Scheduling*), requiring just one primary scheduler definition.

```
Scheduler (
	Type => Primary_Scheduler,
	Name => fps,
	Host => cpu,
	Policy =>
		( Type => Fixed_Priority,
		Worst_Context_Switch => 3.090E-06,
		Max_Priority => 240,
		Min_Priority => 1));
```
The `Worst_Context_Switch` corresponds to the worst context switch overhead, measured as time to set the *context switch interrupt* as pending and to execute its handler (responsible for saving registers of active context and for restoring the ones of the new context).
Each scheduler is hosted on a [processing resource](#processing-resources).

---
## **Scheduling Server**
Schedulable entities in a [processing resource](#processing-resources) (i.e., tasks).
In the follwing example, since we use *FPS*, its scheduling parameters are defined following the *FPS* pattern. Thus, the `Type` can assume value `Fixed_Priority_Policy` (regular preemptive fixed priority) or `Interrupt_FP_Policy` (for interrupt service routine).

```
Scheduling_Server (
	Type => Regular,
	Name => name_scheduling_server,
	Server_Sched_Parameters =>
		( Type => Fixed_Priority_Policy,
		The_Priority => 7,
		Preassigned => YES),
	Scheduler => fps);
```

Each scheduling server is associated to a [scheduler](#schedulers).

---
## **Shared Resources**
Resources that are shared among tasks. 
Protected objects are modelled as `Shared_Resource` that uses *Immediate Ceiling Priority Protocol*.

```
Shared_Resource (
	Type => Immediate_Ceiling_Resource,
	Name => name_shared_resource,
	Ceiling => 13,
	Preassigned => YES);
```

---
## **Operations**
They represent pieces of code to be executed by the processor.
There are 3 classes of operations:
- **simple**: they are used to model methods of protected objects or simple operations.  
They may have a list of shared resources that have to be acquired before executing (`Shared_Resources_To_Lock`) and a list of shared resources that are released after execution (`Shared_Resources_To_Unlock`).  

> ```
>     Operation (
>         Type => Simple,
>         Name => name_simple_operation,
>         Worst_Case_Execution_Time => 2.000E-06,
>         Shared_Resources_To_Lock =>
>             ( name_shared_resource ),
>         Shared_Resources_To_Unlock =>
>             ( name_shared_resource ),);
> ```
> The `Worst_Case_Execution_Time` does not include the runtime overhead associated with invoking protected methods (e.g., the time to acquire/release the lock on the protected object).

- **composite**: they represent an operation composed of an ordered sequence of other operations (*simple* or *composite*).

>'''
>      Operation (
>         Type => Composite,
>         Name => name_composite_operation,
>         Composite_Operation_List =>
>             ( name_simple_operation1,
>             name_simple_operation2,
>             name_composite_operation));    
> '''
> In this case, there is no sense in providing a WCET, since it is the sum of the WCETs of the operations in the list. 

- **enclosing**: similar to *composite*, but in this case the `Worst_Case_Execution_Time` is provided, in order to account overheads associated with inner operations.

> '''
>     Operation (
>         Type => Enclosing,
>         Name => name_enclosing_operation,
>         Worst_Case_Execution_Time=> 6.000E-06,
>         Composite_Operation_List =>
>             ( simple_operation1,
>             simple_operation2,
>             composite_operation));
> '''
> Each protected method (that is a *simple* operation) has an *enclosing* operation that wraps it, taking into account the runtime overhead of acquiring and releasing the lock on the protected object (or of other overheads).

Notes: By defining `Small_Whetstone` as a *simple* operation, we can easily test the system with different workloads factors by changing the `Worst_Case_Execution_Time` parameter (under the assumption that the corresponding workload does not modify other overheads).

---
## **Transitions**
*Transitions* model the interactions of the system.
In a transition's defintion we find 3 components:

- **list of external events**  
    It models the interactions of the system with external components or device through *interrupts* or with hw timing device.  
    They:
    - establish the rates or arrival patterns of activities in the system;
    - provide references for defining global timing requirements.

- **list of internal events**  
    (with their timing requirements if any).
    *Internal events* are generated by an *Event handler*.  
    They can have *Local deadlines* (relative to the arrival of the event that acrivated that event handler) or *Global deadlines* (relative to the arrival of a referenced external event).
    
    Notes: in our system, we assume that all deadlines are hard.    
- **list of event handlers**  
    *Event Handlers* are activated by the arrival of one event, and that in turn generates one or more events at their outputs.
    There are 2 main categories of *Event Handlers*: *Activities* (represent the execution of an [operation](#operations) by a [scheduling_server](#scheduling-server))
    and other kinds of event handlers (no runtime effects, just a mechanism for handling events).
    Possible types of event handlers are:    
    - *Activity*: an instance of an operation to be executed by a [scheduling_server](#scheduling-server);
    - *System Timed Activity*: an activity that is activated by the system timer, and thus is subject to the aforementioned jitter associated with it;
    - *Multicast*: it is an event handler that generates one event in every one of its outputs each time an input event arrives;
    - *Rate Divisor*: it is an event handler that generates one output event when a number of input events equal to the Rate Factor have arrived;
    - *Offset*: an event handler that generates its output event after a time interval has elapsed from the arrival of some (previous) external event. If the time interval has already passed when the input event arrives, the output event is generated immediately.

Example of a `System_Timed_Activity` *transition*:
```
Transaction (
	Type => regular,
	Name => transaction_name,
	External_Events =>
		( ( Type => Periodic,
				Name => e1,
				Period => 1.000,
				Max_Jitter => 0.000,
				Phase => 0.000)),
	Internal_Events =>
		( ( Type => Regular,
				Name => internal_event_name,
				Timing_Requirements =>
					( Type => Hard_Global_Deadline,
						Deadline => 0.500000,
						Referenced_Event => e1))),
	Event_Handlers =>
		( (Type => System_Timed_Activity,
			Input_Event => e1,
			Output_Event => internal_event_name,
			Activity_Operation => operation_name,           -- operation
			Activity_Server => schedulin_server_name)));    -- scheduling server
```