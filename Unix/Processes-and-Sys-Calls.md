### **Working with Processes and System Calls** 🖥️

Unix is a **multi-tasking operating system**, and understanding how to manage processes and interact with the kernel through system calls is a crucial skill. This page will introduce you to process management, commands for monitoring and controlling processes, and an overview of system calls.

---

#### **What are Processes?** 🛠️

A **process** is an instance of a program in execution. Every process in Unix is identified by a unique **Process ID (PID)** and is managed by the operating system.

**Key Concepts**:
- **Parent and Child Processes**:
  - A process can spawn other processes (child processes) using the `fork()` system call.
  - The original process is the parent process.
- **States of a Process**:
  - **Running**: Actively executing on the CPU.
  - **Sleeping**: Waiting for resources or events.
  - **Stopped**: Paused or terminated.

---

#### **Monitoring Processes** 📊

Use these commands to view and monitor processes on a Unix system:

1. **`ps`** - Process Status:
   ```bash
   $ ps -aux
   ```
   - Lists all running processes, including system processes.
   - Columns include PID, user, CPU usage, memory usage, and more.

2. **`top`** - Interactive Process Viewer:
   ```bash
   $ top
   ```
   - Provides a real-time view of active processes and system resource usage.

3. **`htop`** (if available):
   ```bash
   $ htop
   ```
   - An enhanced version of `top` with a better UI and navigation.

4. **`jobs`** - List Background Processes:
   ```bash
   $ jobs
   ```
   - Shows processes running in the current shell session.

5. **`pidof`** - Find the PID of a Program:
   ```bash
   $ pidof bash
   ```

---

#### **Controlling Processes** ⚙️

1. **Killing a Process**:
   Use `kill` to terminate a process by PID:
   ```bash
   $ kill <PID>
   ```
   Example:
   ```bash
   $ kill 1234
   ```

2. **Force Kill**:
   If a process does not terminate, use the `-9` signal:
   ```bash
   $ kill -9 <PID>
   ```

3. **Pausing and Resuming Processes**:
   - Pause a process:
     ```bash
     $ kill -STOP <PID>
     ```
   - Resume a process:
     ```bash
     $ kill -CONT <PID>
     ```

4. **Running Processes in the Background**:
   - Add `&` to run a command in the background:
     ```bash
     $ sleep 100 &
     ```
   - Bring it back to the foreground:
     ```bash
     $ fg
     ```

---

#### **System Calls Overview** 📞

A **system call** is a programmatic way for a process to request services from the operating system kernel. These are the building blocks of process and resource management.

**Common System Calls**:
- **`fork()`**: Creates a new process by duplicating the parent process.
- **`exec()`**: Replaces the current process with a new program.
- **`wait()`**: Makes the parent process wait until its child process completes.
- **`exit()`**: Terminates a process.
- **`getpid()` and `getppid()`**: Retrieve the PID of the current process and its parent.

---

#### **Example: Forking a Process** 👶

Here’s how `fork()` works in C:

```c
#include <stdio.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        printf("This is the child process. PID: %d\n", getpid());
    } else if (pid > 0) {
        printf("This is the parent process. PID: %d\n", getpid());
    } else {
        perror("Fork failed");
    }

    return 0;
}
```

**Explanation**:
- `fork()` creates a child process.
- Both the parent and child process execute the same code after the `fork()`.
- The `pid` returned by `fork()` is `0` in the child process and a positive number in the parent process.

---

#### **Managing Zombie and Orphan Processes** 🧟

- **Zombie Process**:
  - A process that has completed execution but still has an entry in the process table.
  - Happens when the parent process does not call `wait()`.

  **Solution**:
  Use `wait()` in the parent process to clean up child processes:
  ```c
  pid_t pid = fork();
  if (pid > 0) {
      wait(NULL); // Parent waits for child to finish
  }
  ```

- **Orphan Process**:
  - A child process whose parent has terminated.
  - The system adopts the orphan process under the `init` process.

---

#### **Inter-Process Communication (IPC)** 📨

Processes often need to communicate with each other. Common IPC mechanisms include:

1. **Pipes**:
   - Allow one process to pass output to another.
   ```bash
   $ ls | grep "example"
   ```

2. **Signals**:
   - Used to send notifications to processes.
   ```bash
   $ kill -USR1 <PID>
   ```

3. **Shared Memory**:
   - Allows processes to share memory for fast communication.

4. **Sockets**:
   - Enable networked communication between processes.

---

#### **Scheduling and Priority** ⏳

Processes are scheduled based on their priority. Unix uses a value called **nice** to adjust priority.

1. **View Nice Values**:
   ```bash
   $ ps -l
   ```

2. **Set a Nice Value**:
   ```bash
   $ nice -n 10 ./program
   ```

3. **Change Priority of a Running Process**:
   ```bash
   $ renice -n -5 -p <PID>
   ```

---

### **Conclusion**

Understanding processes and system calls is essential for advanced Unix programming. From monitoring and controlling processes to writing system-level programs, these skills form the foundation for managing resources efficiently and building robust systems.

Practice these concepts with real programs and commands to solidify your understanding. Let’s master Unix, one process at a time!