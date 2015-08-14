# Architecture

## Core

### Program

#### Methods

The singleton class to manage the programs startup, shutdown, and running loop.

```public static Program* Inst()```

Get the current instance of the program. If there is no current program instance, it will create one.

```public void run()```

Runs init() and then starts the update()/render() loop which manages the TimeInfo object, then runs term().

```private void init()```

Initializes subsystems, and loads configuration.

```private void term()```

Destroys all subsystems and members.

```private void createWindow()```

Instantiates the window through the graphics system.

```private void destroyWindow()```

Hides and then destroys the window.

```private void update()```

Calls the update functions of the various subsystems.

```private void render()```

Clears the buffer to the background color, then calls the render functions of the various subsystems, then flips the display buffer.

```public void setTargetFPS(double fps)```

Sets the target FPS rate. Example ```setTargetFPS(60.0)```

```public double getCurrentFPS()```

Gets the current FPS rate, hopefully what was set with setTargetFPS()

#### Members

```public DataLoader* getDataLoader()```

Get the DataLoader instance.

```public SDL_Window* getSDLWindow()```

Get the current SDL_Window pointer.

```public SDL_Renderer* getSDLRenderer()```

Get the current SDL_Renderer pointer.

```private static Program* sp_Instance```

The static Program instance, referenced by Inst()

```private double m_TargetFPS```

The target FPS rate, changed by setTargetFPS()

```private double m_CurrentFPS```

The current FPS rate, updated by the loop within run() and available within the TimeInfo object.

```private double m_UpdateInterval```

The minimum amount of time, in milliseconds, between each render() call.

```private DataLoader* mp_DataLoader```

The DataLoader instance, accessed by getDataLoader().

```private InputManager* mp_InputManager```

The InputManager instance, accessed by getInputManager().

---

## Memory

---

### MemoryTracker

---

### TrackedObject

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

### Window

---

### Texture

---

### TextBuffer

---

### Sprite?

---

### Animation

---

### AnimationSet

---

## Utility