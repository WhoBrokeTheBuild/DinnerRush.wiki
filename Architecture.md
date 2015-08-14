# Architecture

## Core

### Program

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

```public DataLoader* getDataLoader()```

Get the DataLoader instance.

```public SDL_Window* getSDLWindow()```

Get the current SDL_Window pointer.

```public SDL_Renderer* getSDLRenderer()```

Get the current SDL_Renderer pointer.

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