# OS-Jackfruit: A Container Runtime

A custom container runtime built for the Operating Systems course, featuring namespace isolation, resource management via a kernel module, and a full supervisor-client architecture.

---

### **Section 1: Team Information**

*   **Team Member 1:** SIDDESH V S - PES1UG24CS693
*   **Team Member 2:** SHAIZAN ULLA SHARIFF- PES1UG24CS690

---

### **Section 2: Build & Run Instructions**



**Step 1: Install Dependencies**
```bash
sudo apt update
sudo apt install -y build-essential linux-headers-$(uname -r)
```

**Step 2: Set Up Root Filesystem and Logs Directory**
```bash
# Navigate to the boilerplate directory
cd boilerplate/

# Create and populate the rootfs for containers
mkdir -p rootfs
wget https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz
tar -xzf alpine-minirootfs-3.20.3-x86_64.tar.gz -C rootfs
rm alpine-minirootfs-3.20.3-x86_64.tar.gz

# Create the logs directory
mkdir -p logs
```

**Step 3: Build the Project**
```bash
# From the boilerplate/ directory
make clean
make
```

**Step 4: Run the System (Requires 2 Terminals)**

**In Terminal 1 - Start the Supervisor:**
```bash
# From the boilerplate/ directory

# Load the kernel module in terminal 1
sudo insmod monitor.ko

# Start the supervisor process
sudo ./engine supervisor ./rootfs
```

**In Terminal 2 - Run Client Commands:**
```bash
# From the boilerplate/ directory

# Start a container
sudo ./engine start alpha ./rootfs "sleep 30"
sudo ./engine start beta ./rootfs "sleep 30"

# List containers
sudo ./engine ps

# Check logs
sudo ./engine start alpha ./rootfs "/bin/sh -c 'echo Alpha is running... && sleep 5'"
sudo ./engine start gamma ./rootfs "/bin/sh -c 'echo Gamma running && sleep 40'"

# Starting one more container gamma
sudo ./engine start gamma ./rootfs "/bin/sh -c 'echo Gamma running && sleep 40'"

# Stop a container
sudo ./engine stop gamma
```

---

### **Section 3: Demo Screenshots**


#### **1. Multi-container Supervision**
![s1](./screenshots/s1-1.png)
![s1](./screenshots/s1-2.png)

---

#### **2. Metadata Tracking**
![s2](./screenshots/s2-1.png)
![s2](./screenshots/s2-2.png)

---

#### **3. Bounded-Buffer Logging**
![s3](./screenshots/s3-1.png)
![s3](./screenshots/s3-2.png)
![s3](./screenshots/s3-3.png)

---

#### **4. CLI and IPC**
![s4](./screenshots/s4-1.png)
![s4](./screenshots/s4-2.png)

---

#### **5. Soft-Limit Warning**
![s5](./screenshots/s5-1.png)

---

#### **6. Hard-Limit Kill**
![s6](./screenshots/s6-1.png)

---

#### **7. Scheduler Experiment**
![s7](./screenshots/s7-1.png)
![s7](./screenshots/s7-2.png)

---

#### **8. Clean Teardown**
![s8](./screenshots/s8-1.png)
![s8](./screenshots/s8-2.png)
---

### **Section 4: Engineering Analysis**

#### **1. Isolation Mechanisms**
How does your runtime achieve process and filesystem isolation? Explain the role of namespaces (PID, UTS, mount) and chroot/pivot_root at the kernel level. What does the host kernel still share with all containers?

answer:-
Isolation was all about namespaces. We used CLONE_NEWPID, CLONE_NEWUTS, and CLONE_NEWNS to give each container its own process tree, hostname, and filesystem mounts. chroot was the final lock, trapping the container in its rootfs. We had to mount /proc inside manually, otherwise standard tools like ps are useless because they have no process information to read.

#### **2. Supervisor Lifecycle & Process Management**
Why is a long-running parent supervisor useful here? Explain process creation, parent-child relationships, reaping, metadata tracking, and signal delivery across the container lifecycle.

answer:-
The supervisor-child lifecycle is classic Unix. The supervisor clone()s a child and then waits. When a child exits, it sends SIGCHLD. We have a signal handler that triggers a waitpid(-1, ..., WNOHANG) loop. Using WNOHANG is key because it prevents the supervisor from blocking, so it can keep managing other containers while cleaning up any dead ones. No zombies.

#### **3. IPC & Synchronization**
Your project uses at least two IPC mechanisms and a bounded-buffer logging design. For each shared data structure, identify the possible race conditions and justify your synchronization choice (mutex, condition variable, semaphore, spinlock, etc.).

answer:-
We used two different IPCs because they fit the jobs perfectly.

Control Plane: Unix domain sockets. It's a client-server thing; the CLI sends a command and needs a response (like the ps output). Sockets are made for that.

Logging: Simple anonymous pipes. The container just spews stdout/stderr, and the supervisor listens. It's a one-way firehose, so a pipe is the most efficient tool. Inside the supervisor, we used a bounded buffer with a mutex and condition variables to handle the logs without dropping any, solving the classic producer-consumer problem.

#### **4. Memory Management & Kernel Interaction**
Explain what RSS measures and what it does not measure. Why are soft and hard limits different policies? Why does the enforcement mechanism belong in kernel space rather than only in user space?

answer:-
Memory management had to be in the kernel. User-space can't enforce limits on other processes reliably. Our module tracks the Resident Set Size (RSS) of each container's PID. The soft limit is just a one-time warning via dmesg. The hard limit is the real enforcement; if RSS goes over, the kernel finds the task_struct and sends SIGKILL. ioctl was the bridge to get the PID and limits from our user-space supervisor into the kernel.

#### **5. Scheduling**
Use your experiment results to explain how Linux scheduling affected your workloads. Relate your results to scheduling goals such as fairness, responsiveness, and throughput.

answer:-
The scheduling experiment just proved the Linux Completely Fair Scheduler (CFS) works as advertised. The nice value adjusts a process's share of the CPU. A lower nice value (-10) gives a process a higher weight, so CFS gives it more runtime. A higher nice value (10) does the opposite. Our cpu_hog test showed the nice -10 process got way more work done (a much bigger accumulator) in the same 30 seconds, which is exactly what was expected.

---

### **Section 5: Design Decisions**

#### **Control Plane IPC: Unix Domain Sockets**
*   **Choice:** Unix domain sockets (`AF_UNIX`) were chosen for communication between the CLI client and the supervisor.
*   **Tradeoff:** This is slightly more complex to implement than a simple FIFO pipe but provides a connection-oriented, bidirectional communication channel.
*   **Justification:** This was the correct choice because the client-server model requires a response from the supervisor back to the client (e.g., the output of `ps` or a success/failure message), which is perfectly suited for sockets.

#### **Logging IPC: Anonymous Pipes**
*   **Choice:** An anonymous pipe (`pipe()`) was created for each container to redirect its `stdout` and `stderr` to the supervisor.
*   **Tradeoff:** Pipes are simple and efficient but are one-way only.
*   **Justification:** This is the ideal mechanism for logging because the data flow is only one way: from the container to the supervisor. Its simplicity and kernel-level efficiency make it the best tool for this specific job.

#### **Kernel Locking: Spinlocks**
*   **Choice:** A spinlock (`DEFINE_SPINLOCK`) was used to protect the global linked list of monitored processes in the kernel module.
*   **Tradeoff:** Spinlocks cause the CPU to busy-wait, which can be inefficient if the lock is held for a long time. However, they have very low overhead for short critical sections.
*   **Justification:** The operations on the linked list (add, remove, iterate) are extremely fast. The timer callback and `ioctl` handlers will hold the lock for a negligible amount of time. Therefore, the low overhead of a spinlock is preferable to the higher overhead of a mutex, which would put the process to sleep.

---

### **Section 6: Scheduler Experiment Results**

#### **Raw Data**

![s7](./screenshots/s7-1.png)


#### **Analysis**
The experiment demonstrates the effect of process priority on the Linux Completely Fair Scheduler (CFS). The cpu-high container, launched with a nice value of -10, is assigned a higher priority, whereas the cpu-low container, with a nice value of 10, is treated as a lower-priority process.

Both containers were executed for a duration of 40 seconds using the cpu_hog workload. From the observed results, the higher-priority container accumulated a significantly larger final value compared to the lower-priority container. The difference was substantial, with the high-priority process completing considerably more CPU work within the same time window.

This behavior confirms that CFS allocates CPU time proportionally based on process weights derived from their nice values. Processes with lower nice values receive a greater share of CPU scheduling time, resulting in higher throughput. At the same time, the scheduler maintains fairness by ensuring that lower-priority processes are not completely starved but receive a reduced share of CPU resources.

The experiment clearly validates that adjusting the nice value directly influences CPU allocation, demonstrating the balance between fairness and performance in Linux scheduling.
