# Architecture

## Core

### Program :: TrackedObject

The singleton class to manage the programs startup, shutdown, and running loop.

#### Methods

```c++
public static Program* Inst()
```

Get the current instance of the program. If there is no current program instance, it will create one.

```c++
public void run()
```

Runs init() and then starts the update()/render() loop which manages the TimeInfo object, then runs term().

```c++
private void init()
```

Initializes subsystems, and loads configuration.

```c++
private void term()
```

Destroys all subsystems and members.

```c++
private void createWindow()
```

Instantiates the window through the graphics system.

```c++
private void destroyWindow()
```

Hides and then destroys the window.

```c++
private void update()
```

Calls the update functions of the various subsystems.

```c++
private void render()
```

Clears the buffer to the background color, then calls the render functions of the various subsystems, then flips the display buffer.

```c++
public void setTargetFPS(double fps)
```

Sets the target FPS rate. 

Example: ```setTargetFPS(60.0)```

```c++
public double getCurrentFPS()
```

Gets the current FPS rate, hopefully what was set with 
```c++
setTargetFPS()
```

#### Members

```c++
public DataLoader* getDataLoader()
```

Get the DataLoader instance.

```c++
public SDL_Window* getSDLWindow()
```

Get the current SDL_Window pointer.

```c++
public SDL_Renderer* getSDLRenderer()
```

Get the current SDL_Renderer pointer.

```c++
private static Program* sp_Instance
```

The static Program instance, referenced by Inst()

```c++
private double m_TargetFPS
```

The target FPS rate, changed by setTargetFPS()

```c++
private double m_CurrentFPS
```

The current FPS rate, updated by the loop within run() and available within the TimeInfo object.

```c++
private double m_UpdateInterval
```

The minimum amount of time, in milliseconds, between each render() call.

```c++
private DataLoader* mp_DataLoader
```

The DataLoader instance, accessed by getDataLoader().

```c++
private InputManager* mp_InputManager
```

The InputManager instance, accessed by getInputManager().

---

## Memory

### MemoryTracker

The static class that tracks all memory allocations and can print the current allocations, used to find memory leaks. The only allocations that are tracked are TrackedObject's allocated with the ```New``` operator (instead of the ```new``` operator) when running in debug mode.

#### Methods

```c++
public static void init()
```

Initializes the memory tracker.

```c++
public static void term()
```

Clears the allocation lists.

```c++
public static void addAllocation(TrackedObject* object, size_t size, uint line, string filename)
```

Adds an allocation record to the list to be tracked. This is called by the special ```new()``` function from a TrackedObject with the magic constants for the current line and file number passed in.

```c++
public static void removeAllocation(TrackedObject* object)
```

Removes an allocation record from the list. This is called by the special ```delete()``` function from a TrackedObject.

```c++
public static uint getAllocationCount()
```

Returns the size of the allocation list.

```c++
public static void printAllocations()
```

Prints a list of all allocations to the console. This uses the ```getClassName()``` function of the TrackedObject class, as well as the line and file of the allocation to provide a list of what was allocated and where it was allocated.

---

### TrackedObject

An inheritable class that represents an object that can be tracked using the MemoryTracker.

#### Methods

```c++
virtual string getClassName() const
```

A pure virtual function intended to be overridden by each class that inherits this one. It should simply return the name of the function as a string. 

Example: ```getClassName() const { return "Class Name"; }``

#### Macros

```c++
#define New new(__LINE__, __FILE__)
```

This is the new operator to use on TrackedObject in order for it to be tracked by the MemoryTracker. This is only defined as such in debug mode, in release mode this is simply defined as the ```new``` operator, which will not invoke any memory tracking.

---

## Timing

### Timer

---

### TimeInfo

---

## Graphics

---

### GraphicsSystem

---

### Window :: TrackedObject

---

### Texture :: TrackedObject

---

### TextBuffer :: TrackedObject

---

### Sprite? :: TrackedObject

---

### Animation :: TrackedObject

---

### AnimationSet :: TrackedObject

---

## Utility

### Benchmarking Macros

```c++
#define BENCH_START() ...
```

Used at the beginning of a function to initialize benchmarking. Only defined in debug mode.

```c++
#define BENCH_PRINT(FUNC_NAME) ...
```

Used at the end of a function to conclude benchmarking and print the results with the function name provided.