# Components

This document provides a general overview of all components in the original example. Task priorities are assigned using deadline monotonic analysis, and shared resources are given a priority equal to the ceiling (the highest priority among clients).

## Activation Manager

The activation manager is a package containing procedures (`Activation_Sporadic` and `Activation_Cyclic`) that enable task synchronization at startup, ensuring all tasks start simultaneously after boot (maintaining RTA assumptions).

At startup, the activation manager executes (via `gee.adb`), initializing its internal clock and correspondingly setting the task start time to a configurable offset after the manager's first initialization. Sporadic tasks are delayed until the activation time, while periodic tasks receive their next execution time set to the global activation time.

## Activation Log

The activation log is a protected object with atomic `Read` and `Write` procedures used to store and retrieve activation counts and the last activation time. 

Since `Write` is called by the [external event server](#external-event-server), the count stands for the number of times the 
server has processed an event (i.e., the number of times the [event queue](#event-queue) has been signaled), and relatedly, the last activation time is the last time the server processed an event.

Its priority ceiling equals that of the [activation log reader](#activation-log-reader). Both `Read` and `Write` are procedures, meaning they are immediately and synchronously invoked by the caller (which, being a protected object, holds the lock on the activation log).

## Activation Log Reader

The activation log reader is a *sporadic* task with two attached procedures: `Signal` and `Wait`. The `Signal` procedure enables its internal semaphore (releasing the task), while the `Wait` procedure puts the task on hold until the internal semaphore is signaled.

It uses an Ada local suspension object to handle release and wait events, provided by the runtime. The task body consists of a loop that waits on the semaphore and, when released, performs the `Activation_Log_Reader_Operation`, which includes an artificial workload followed by a read of the [activation log](#activation-log).

## Auxiliary

The auxiliary package contains functions implementing an arbitrary activation criterion for sporadic tasks (`Due_Activation` and `Check_Due`).

Currently: 
- `Due_Activation` returns `True` after a certain request counter threshold cyclically, based on a counter of type `Range_Counter`, that goes from 0 to 4. For instance, it is set to fire every 5 requests on the 2nd request (where 2 is the `Param` required by the function); 
- `Check_Due` similarly returns `True` whenever the number of runs (a counter of type `Run_Counter`, that goes from 0 to 999) is an exact multiple of `Factor` (a natural constant, currently set to 3).

## Event Queue

The event queue is a basic protected object providing a `Signal` procedure that sets the `Barrier` to `True`, and a guarded entry `Wait` that blocks the caller until the guard condition (`Barrier`) is `True`. Procedures provide immediate and deterministic invocation, while entries provide guards and conditional execution depending on guard values.

The queue starts with `Barrier` set to `False` (no event), and the event handler waits on the `Wait` entry. When an event occurs, the queue is signaled, allowing the handler to enter the `Wait` entry and handle the event. The signal should come from an interrupt service routine, but currently the line `--  with Attach_Handler => Some_Interrupt_ID;` is commented, so the event queue is never signaled.

## External Event Server

The external event server is a sporadic task that continuously waits on the [event queue](#event-queue) and processes events. In the example, event processing consists of writing the activation time to the [activation log](#activation-log).

## Request Buffer

The request buffer is a protected object in which clients can `Deposit` an object (in this case, a positive integer) at the back of the queue and `Extract` the oldest one. The buffer size must be established through analysis (currently set to 5).

Its organization is complex since the package exports only the `Deposit` and `Extract` functions publicly, which wrap operations on the protected object for cleaner return status handling.

Internally, the protected object `Request_Buffer` holds the actual buffer, indices for extraction and insertion, current size, and a barrier used as a guard to prevent extraction from an empty buffer. It implements the procedure `Deposit`, which adds an element to the back of the buffer and returns `False` if the buffer is full. It also implements the entry `Extract`, which is guarded on the barrier to prevent empty buffer extraction.

The external functions wrap these internal procedures on the protected object, passing through parameters and return values.

## On-call Producer

The on-call producer is a sporadic task that waits for a request in the [request buffer](#request-buffer) and, once it extracts a value, executes a workload proportional to the extracted value.

It provides a utility function `Start` that wraps the `Deposit` call on the buffer, allowing external tasks to release the task without knowing the underlying implementation.

## Production Workload

This package provides an implementation of the Whetstone benchmark via the `Small_Whetstone` function to simulate a workload covering most CPU operations (loops, function calls, conditionals, fixed and floating point arithmetic, trigonometry, etc.).

Support for a consistency check that may fail and trigger an exception exists but is not currently implemented.

## Regular Producer

The regular producer is a periodic task that runs its `Regular_Producer_Operation` periodically. 
This operation:
- first executes a predetermined workload (using `Small_Whetstone`); 
- then, considering the criteria specified in [auxiliary](#auxiliary) `Due_Activation` with a parameter of 2, releases the [on-call producer](#on-call-producer) (using its `Start` function, that wraps the call to `Deposit` on the [request buffer](#request-buffer));
- and, considering the criteria specified in [auxiliary](#auxiliary) `Check_Due`, the [activation log reader](#activation-log-reader) (using its `Signal` procedure).

## System Architecture

```mermaid
graph TB
    %% Task definitions
    RP[Regular Producer<br/>Periodic Task]
    OCP[On-Call Producer<br/>Sporadic Task]
    ALR[Activation Log Reader<br/>Sporadic Task]
    EES[External Event Server<br/>Sporadic Task]
    
    %% Protected objects
    AL[(Activation Log<br/>Protected Object)]
    RB[(Request Buffer<br/>Protected Object)]
    EQ[(Event Queue<br/>Protected Object)]
    
    %% Packages
    AM[Activation Manager<br/>Package]
    AUX[Auxiliary<br/>Package]
    PW[Production Workload<br/>Package]
    
    %% External
    INT[Hardware Interrupt<br/>currently disabled]
    
    %% Startup synchronization
    AM -.->|synchronizes startup| RP
    AM -.->|synchronizes startup| OCP
    AM -.->|synchronizes startup| ALR
    AM -.->|synchronizes startup| EES
    
    %% Regular Producer operations
    RP -->|uses for workload| PW
    RP -->|checks activation criteria| AUX
    RP -->|Start procedure| OCP
    RP -->|Signal procedure| ALR
    
    %% On-Call Producer operations
    OCP -->|Extract requests| RB
    OCP -->|uses for workload| PW
    
    %% Activation Log Reader operations
    ALR -->|Read procedure| AL
    ALR -->|uses for workload| PW
    
    %% External Event Server operations
    EES -->|Wait entry| EQ
    EES -->|Write procedure| AL
    
    %% External interactions
    INT -.->|Signal procedure<br/>commented out| EQ
    
    %% Request flow
    RP -->|Deposit via Start| RB
    
    %% Component styling
    classDef task fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#000
    classDef protected fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    classDef package fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px,color:#000
    classDef external fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    
    class RP,OCP,ALR,EES task
    class AL,RB,EQ protected
    class AM,AUX,PW package
    class INT external
```