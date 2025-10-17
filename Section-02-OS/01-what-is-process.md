# Understanding Processes in Operating Systems

## What is a Process?

A **process** is a unit of execution. It refers to any program that our processor can execute and perform computations on.

### Key Characteristics
- A process is essentially an application or app running on your system
- Any program taking up memory (RAM) and CPU time is called a process
- Not just visible apps - background programs are also processes

### Definition
> A process is a program that is executing, consuming some memory and processing power.

## Process States

A process can exist in several different states:

### 1. Ready State
- The process is ready for execution
- Waiting to be assigned to the processor

### 2. Waiting State
- The process was ready but got blocked by another application
- Similar to being stuck in traffic
- Wants to execute but is temporarily blocked

### 3. Running State
- The process has reached the processor and is currently executing
- Actively consuming CPU resources

### 4. Terminated State
- The process has completed its execution
- No longer consuming resources

### 5. Sleep State
- The process is not immediately needed but is waiting to run
- Example: A server waiting for a request
- Different from the waiting state where it wants to execute but is blocked
- In sleep state, it has done its work and is waiting for a trigger to run again

## Viewing Processes

### On Different Operating Systems

#### Windows
- **Task Manager**
  - Search for "Task Manager"
  - Shows all running processes
  - Displays apps and background processes

#### Mac OS
- **Activity Monitor**
  - Search for "Activity Monitor"
  - Similar functionality to Windows Task Manager

#### Linux
- **System Monitor**
  - Built-in application to view processes
  - Shows process information and resource usage

### Process Information Displayed

Each process typically shows:
- Process name
- CPU usage (%)
- Memory usage
- Process ID (PID)
- Context switches
- Parent Process ID (PPID)

## Process Hierarchy

### Parent and Child Processes

Every process (except the root) has a parent process:

```
Explorer.exe (Parent)
├── PowerShell.exe
│   └── node.exe
├── Chrome.exe
│   ├── Chrome.exe (renderer)
│   ├── Chrome.exe (GPU)
│   └── Chrome.exe (extensions)
└── Terminal
    └── PowerShell
        └── node.exe
```

### How Processes Start Other Processes

Applications can launch multiple instances of themselves:
- **Chrome/Edge**: Creates multiple processes for different tasks
  - Main browser process
  - Renderer processes
  - GPU processes
  - Extension processes
  - Crash reporting

- **Node.js**: Can start additional Node.js instances
- Each child process is managed by its parent

### Finding Parent Process

Using **System Informer** (formerly Process Hacker):
1. View any process
2. Check its Parent Process ID (PPID)
3. Trace back to find which process started it

Example chain:
```
node.exe → PowerShell → Terminal → Explorer.exe → Non-existent process (OS kernel)
```

## CPU Usage and Context Switching

### Understanding CPU Percentage

#### On Windows
- Shows overall CPU percentage across all cores
- 100% = all cores fully utilized

#### On Mac OS (Activity Monitor)
- Shows percentage per core
- One core at 100% = 1/total_cores of system capacity
- Example: 12 cores system
  - One core fully used = 100 ÷ 12 = 8.3%
  - If showing 100% = one full core
  - Maximum can show 1200% (all 12 cores at 100%)

### Context Switches

**Context switching** is when a process repeatedly:
1. Goes to the processor
2. Gets executed
3. Comes back
4. Repeats

The more active a process is, the more context switches occur.

Example from demonstration:
- Chrome: 474,000+ context switches since opening
- Active processes show rapidly increasing context switch counts
- Idle processes show minimal or no context switching

### Process Priority

Processes can be assigned different priorities:

1. **Normal** - Default priority
2. **High** - Elevated priority
3. **Real-time** - Highest priority (requires administrator access)

**Important Notes:**
- Setting priority to real-time gives maximum CPU allocation
- With real-time priority on all cores: 100 ÷ number_of_cores = % per process
- Example: 12 cores → each real-time process gets ~8.3%
- **Warning**: Setting too many processes to real-time can cause system instability

## Advanced Process Viewing: System Informer

**System Informer** (formerly Process Hacker) provides more detailed information than Task Manager:

### Installation
1. Download from official website
2. Windows 10/11 setup available
3. Can run without installation (portable)

### Features
- View Parent Process ID (PPID)
- Context switches and context switch delta
- Detailed process hierarchy
- Better process tree visualization
- Administrator mode for advanced operations

### Key Information Available
- Process ID (PID)
- Parent Process ID (PPID)
- Context switches
- CPU usage per process
- Memory usage
- Process state

## Multiple Process Instances

### Example: Running Multiple Node.js Processes

Running the same program multiple times creates separate processes:

```javascript
// Simple infinite loop
while(true) {
    // Process keeps running
}
```

**Observations:**
- Each instance is a separate process with unique PID
- Each process can consume CPU independently
- Total CPU usage = sum of all instances
- Example: 5 processes at 8.3% each ≈ 41.5% total CPU

### CPU Load Distribution

With 12 cores available:
- Each core represents ~8.3% of total capacity
- Can run up to 12 fully-utilized processes (one per core)
- Beyond 12, processes must share cores and time-slice

**Practical Demonstration:**
- Starting multiple `while(true)` loops
- Each consumes approximately one core (8.3%)
- System reaches 100% CPU with 12 such processes
- Further processes cause system slowdown and instability

## Process Variables in Node.js

### The `process` Object

In Node.js, the global `process` object contains information about the current process:

```javascript
// Accessing the process object
console.log(process);

// Store in variable for easier access
const A = process;
```

### Key Properties

#### Process IDs
```javascript
process.pid   // Process ID
process.ppid  // Parent Process ID
```

Example:
- PID: 9552
- PPID: 2472 (parent process - could be VS Code, PowerShell, etc.)

#### Other Important Properties
- `process.argv` - Command line arguments
- `process.env` - Environment variables (covered in detail in later videos)
- `process.cwd()` - Current working directory
- Many other properties for process management

### Debugging Process Information

Using VS Code debugger:
1. Set a breakpoint in code
2. Run in debug mode
3. View process object in:
   - Local scope (if assigned to variable)
   - Global scope (process is globally available)

### Parent Process Identification

When running Node.js from different sources:

**From VS Code (Run & Debug):**
- Parent process: `code.exe` (Visual Studio Code)
- VS Code launches the Node.js process

**From VS Code Terminal:**
- Parent process: `WindowsTerminal.exe` or `PowerShell.exe`
- Then → `node.exe`

**From External Terminal:**
- Parent process: `PowerShell.exe`
- Or `WindowsTerminal.exe` → `PowerShell.exe` → `node.exe`

## Process Lifecycle Management

### Keeping a Process Running

For a Node.js process to stay running, it needs continuous work:

#### Using `setInterval` (Recommended for observation)
```javascript
setInterval(() => {
    console.log('hello');
}, 100); // Runs every 100ms
```

This keeps the process alive and visible in task managers.

#### Using `setTimeout` or Immediate Execution
```javascript
setTimeout(() => {
    console.log('hello');
}, 1000);
```

These complete quickly and the process exits immediately - making it hard to observe in task managers.

#### Infinite Loop
```javascript
while(true) {
    // Keeps running but blocks everything
}
```

Keeps process running but uses maximum CPU.

### Stopping a Process

Multiple ways to terminate:

1. **From Task Manager:** Right-click → End Task
2. **From System Informer:** Right-click → Terminate
3. **From Terminal:** Ctrl+C (in Node.js)
4. **Programmatically:** `process.exit()`

When parent process is terminated, all child processes typically terminate as well.

## Practical System Monitoring

### CPU Usage Patterns

**Idle/Background State:**
- Process shows in task manager
- CPU usage near 0%
- Context switches minimal or static
- Process is in sleep/waiting state

**Active State:**
- High CPU usage %
- Rapidly increasing context switches
- Process is being scheduled frequently
- Consuming processor time

### System Resources

**Memory vs Disk:**
- **Memory (RAM)** - Volatile storage for active processes
- **Disk (SSD/HDD)** - Persistent storage measured in GB

In programming terms:
- Memory = RAM
- Disk = Storage space

### Performance Monitoring

Observing your application's process helps you:
1. Understand resource consumption
2. Identify performance bottlenecks
3. Monitor for memory leaks
4. Optimize CPU usage
5. Debug unexpected behavior

## Important Warnings

### System Stability

**Do NOT:**
- Set too many processes to real-time priority
- Run excessive infinite loops
- Max out all CPU cores for extended periods

**Consequences:**
- System becomes unresponsive
- Cursor may freeze
- Screen recording may stop
- System may overheat
- Requires hard restart

**Safe Practice:**
- Test with caution
- Monitor system temperature
- Don't run at full load for long periods
- Keep essential processes at normal priority

## Summary

### Key Takeaways

1. **Process Definition:** A unit of execution consuming memory and CPU
2. **Process States:** Ready, Waiting, Running, Terminated, Sleep
3. **Process Hierarchy:** Every process has a parent (except OS kernel processes)
4. **Context Switching:** Processes repeatedly cycle through the CPU
5. **CPU Usage:** Varies by OS (total % vs per-core %)
6. **Process Priority:** Can be adjusted (Normal, High, Real-time)
7. **Monitoring Tools:** Task Manager, Activity Monitor, System Informer
8. **Node.js Integration:** `process` object provides runtime information

**Assignment:** Research and determine whether Node.js is single-threaded or multi-threaded before the next video.

---

## Additional Resources

### Tools Mentioned
- **Task Manager** (Windows built-in)
- **Activity Monitor** (Mac OS built-in)
- **System Monitor** (Linux built-in)
- **System Informer** (Third-party, formerly Process Hacker)
  - Free download
  - Portable version available
  - Provides advanced process information

### Process Relationships
```
OS Kernel/System
└── Explorer.exe (Windows Shell)
    ├── PowerShell
    │   └── node.exe
    ├── Chrome
    │   ├── Chrome (Main)
    │   ├── Chrome (Renderer)
    │   └── Chrome (Extensions)
    └── VS Code
        └── node.exe (when debugging)
```

### Remember
- Every application you see is a process
- Background tasks are also processes
- Process management is crucial for system performance
- Understanding processes helps in application development and debugging