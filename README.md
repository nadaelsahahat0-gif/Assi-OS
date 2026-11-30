# Process Management, Linker and Loader

## About the Project

This project contains C programs that demonstrate process creation, process management, linking multiple source files, and checking shared libraries.

The programs were written and tested using GCC in a Linux environment.

## Project Files

- `process_creation.c`: Creates a child process using fork().
- `file1.c`: Contains the hello() function.
- `file2.c`: Calls the hello() function from file1.c.
- `simple_program.c`: Prints a simple message and is used to check shared libraries.
- `Makefile`: Used to compile the programs.
- `answers.txt`: Contains the explanations and answers.
- `LICENSE`: Contains the project license.

## Requirements

To run the programs, you need:

- Linux
- GCC
- Make

Install GCC and Make using:

```bash
sudo apt install gcc make
```

## Compilation

The programs can be compiled using the Makefile:

```bash
make
```

You can also compile each program using GCC:

```bash
gcc process_creation.c -o process_creation
```

```bash
gcc file1.c file2.c -o output_program
```

```bash
gcc simple_program.c -o simple_program
```

## Running the Programs

### 1. Process Creation

Run:

```bash
./process_creation
```

The output was:

```text
This is the parent process. PID: 1494
This is the child process. PID: 1495
```

The program creates a child process and displays the PID of both processes.

### 2. Linking Two Files

Run:

```bash
./output_program
```

The first output was:

```text
Hello from file1!
```

After modifying the message inside `file1.c`, the output became:

```text
Nada
```

After changing the message again, it displayed:

```text
Hello from file1!
```

This shows how modifying a source file and compiling again changes the program output.

### 3. Simple Program

Run:

```bash
./simple_program
```

The output was:

```text
This is a simple program.
```

## Checking Shared Libraries

To check the shared libraries used by the program, run:

```bash
ldd simple_program
```

The output included:

```text
linux-vdso.so.1
libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6
/lib64/ld-linux-x86-64.so.2
```

These are the libraries displayed in my Linux environment.

## Process Management

### Starting a Background Process

```bash
sleep 300 &
```

The terminal displayed:

```text
[1] 1503
```

Another process was started later:

```text
[1] 1660
```

### Listing Background Jobs

```bash
jobs
```

Output:

```text
[1] + running sleep 300
```

### Finding a Process

```bash
ps aux | grep sleep
```

One of the results showed:

```text
labex 1660 0.0 0.0 2792 1744 pts/6 SN 00:51 0:00 sleep 300
```

### Stopping a Process

```bash
kill 1503
```

Output:

```text
[1] + 1503 terminated sleep 300
```

### Pausing a Process

```bash
kill -STOP 1660
```

Output:

```text
[1] + 1660 suspended (signal) sleep 300
```

### Resuming a Process

```bash
kill -CONT 1660
```

The process status changed from `TN` to `SN` when checked again using `ps aux | grep sleep`.

## Conclusion

This project helped me understand how processes are created and managed in Linux. I also learned how multiple C files can be linked together, how to compile programs using GCC, and how to check the shared libraries required by an executable using ldd.

## License

This project is licensed under the MIT License.
