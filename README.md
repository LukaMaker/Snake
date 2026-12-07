# Snake

Snake in the terminal, written in C. Keyboard input runs on its own thread alongside a fixed-timestep game loop, and the same source file builds on Windows, macOS and Linux.

![Snake running in a terminal](demo.gif)

## How it works

- **Two threads.** An input thread polls the keyboard without blocking and records key presses. The main thread runs the game at 400 ms per frame, reading and clearing those keys each tick.
- **One source file, three platforms.** `#ifdef _WIN32` switches between Win32 (`CreateThread`, `_kbhit`/`_getch`, `QueryPerformanceCounter`) and POSIX (`pthread_create`, raw-mode `termios` with `select()`, `gettimeofday`).
- **Game state** is the head position plus tail arrays, checked each frame for wall and self collisions; apples respawn at random positions.

## Build and run

```
# Linux / macOS
gcc -pthread -o snake snake.c && ./snake

# Windows (MinGW)
gcc -o snake.exe snake.c && snake.exe
```

Press **1** to start, then **W A S D** to steer.

## Known limitations

- The two threads share a plain `bool` array with no locking. It works at this scale, but atomics or a mutex would make it strictly correct.
- The frame timer busy-waits instead of sleeping, so it keeps one CPU core busy.
