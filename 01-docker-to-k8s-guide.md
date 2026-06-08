# Docker to Kubernetes: A Complete SRE Learning Path

> **Author's Note**: This guide assumes you know Linux basics. We'll build from 
> "why containers exist" to mid-level Kubernetes competency. Every concept 
> follows: **analogy → concrete example → theory → what breaks**.

---

# ═══════════════════════════════════════════════════════════════════════
# SECTION 1: WHY CONTAINERS EXIST
# ═══════════════════════════════════════════════════════════════════════
**Time: ~10 minutes**

## The Problem: "Works On My Machine"

Picture this scenario (you've probably lived it):

```
Developer: "The app works perfectly on my laptop!"
Ops:       "It's crashing in production."
Developer: "But it works on MY machine..."
Ops:       "Your machine isn't production."
```

**Why does this happen?**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    THE DEPENDENCY NIGHTMARE                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Developer's Laptop          Production Server                      │
│  ┌─────────────────┐         ┌─────────────────┐                   │
│  │ Python 3.11     │         │ Python 3.8      │  ← Version diff!  │
│  │ OpenSSL 3.0     │         │ OpenSSL 1.1     │  ← Breaking API!  │
│  │ libpq 15        │         │ libpq 12        │  ← Incompatible!  │
│  │ Ubuntu 22.04    │         │ RHEL 7          │  ← Different OS!  │
│  └─────────────────┘         └─────────────────┘                   │
│                                                                     │
│  Same code, different behavior. Classic dependency hell.            │
└─────────────────────────────────────────────────────────────────────┘
```

### Real Example: The SSL Nightmare

```bash
# On your laptop (newer OpenSSL)
$ python -c "import ssl; print(ssl.OPENSSL_VERSION)"
OpenSSL 3.0.2 15 Mar 2022

# On production (older OpenSSL)
$ python -c "import ssl; print(ssl.OPENSSL_VERSION)"
OpenSSL 1.0.2k-fips  26 Jan 2017

# Your code uses a function added in OpenSSL 1.1.1...
# CRASH in production! Works on your machine!
```

---

## What Is a Container? (Not a VM!)

### The Wrong Mental Model (VM)

Many people think containers are "lightweight VMs". **They're not.**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    VIRTUAL MACHINES                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │     App      │  │     App      │  │     App      │              │
│  ├──────────────┤  ├──────────────┤  ├──────────────┤              │
│  │   Bins/Libs  │  │   Bins/Libs  │  │   Bins/Libs  │              │
│  ├──────────────┤  ├──────────────┤  ├──────────────┤              │
│  │  Guest OS    │  │  Guest OS    │  │  Guest OS    │  ← FULL OS!  │
│  │  (2-20 GB)   │  │  (2-20 GB)   │  │  (2-20 GB)   │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│  ─────────────────────────────────────────────────────              │
│                      HYPERVISOR                                     │
│  ─────────────────────────────────────────────────────              │
│                      HOST OS                                        │
│  ─────────────────────────────────────────────────────              │
│                      HARDWARE                                       │
└─────────────────────────────────────────────────────────────────────┘

  Each VM runs a COMPLETE operating system. Heavy. Slow to start.
```

### The Right Mental Model (Containers)

```
┌─────────────────────────────────────────────────────────────────────┐
│                      CONTAINERS                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │     App      │  │     App      │  │     App      │              │
│  ├──────────────┤  ├──────────────┤  ├──────────────┤              │
│  │   Bins/Libs  │  │   Bins/Libs  │  │   Bins/Libs  │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│  ─────────────────────────────────────────────────────              │
│                   CONTAINER RUNTIME (Docker)                        │
│  ─────────────────────────────────────────────────────              │
│                   HOST OS KERNEL (shared!)                          │
│  ─────────────────────────────────────────────────────              │
│                      HARDWARE                                       │
└─────────────────────────────────────────────────────────────────────┘

  Containers SHARE the host kernel. Just isolated processes.
  Lightweight. Start in milliseconds.
```

### The Apartment Building Analogy

Think of it this way:

| Concept | VM | Container |
|---------|-----|-----------|
| Analogy | Separate houses | Apartments in one building |
| Foundation | Each has its own | Shared foundation |
| Utilities | Separate water/electric | Shared infrastructure |
| Isolation | Complete | Walls between units |
| Overhead | High (build whole house) | Low (just the unit) |
| Startup | Minutes | Seconds |

**A container is just a process** (or group of processes) that thinks it's alone on the machine, but it's actually sharing the kernel with everyone else.

---

## Linux Foundations: The Three Pillars

Containers aren't magic. They're built on three Linux kernel features:

### 1. Namespaces (Isolation)

Namespaces give processes their own view of system resources.

```
┌─────────────────────────────────────────────────────────────────────┐
│                      NAMESPACE TYPES                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Namespace    │ What it isolates         │ Container sees...        │
│  ─────────────┼──────────────────────────┼────────────────────────  │
│  PID          │ Process IDs              │ Its own PID 1            │
│  NET          │ Network stack            │ Its own eth0, localhost  │
│  MNT          │ Mount points             │ Its own filesystem       │
│  UTS          │ Hostname                 │ Its own hostname         │
│  IPC          │ Inter-process comm       │ Its own shared memory    │
│  USER         │ User/Group IDs           │ Can be "root" inside     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

**Real Example**: Run `ps aux` inside a container - you'll only see that container's processes, even though hundreds run on the host.

```bash
# On host: hundreds of processes
$ ps aux | wc -l
247

# Inside container: just a few
$ docker run --rm alpine ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 ps aux
```

### 2. Cgroups (Resource Limits)

Control groups limit how much CPU, memory, I/O a process can use.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CGROUP RESOURCE CONTROL                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   Without cgroups:                                                  │
│   ┌─────────────────────────────────────────────┐                  │
│   │  Container A: "I'll use ALL the memory!"    │                  │
│   │  Container B: "Hey, I need some too!"       │  → OOM chaos     │
│   │  Container C: *gets killed*                 │                  │
│   └─────────────────────────────────────────────┘                  │
│                                                                     │
│   With cgroups:                                                     │
│   ┌───────────┐ ┌───────────┐ ┌───────────┐                        │
│   │ Container │ │ Container │ │ Container │                        │
│   │ A: 512MB  │ │ B: 1GB    │ │ C: 256MB  │  → Fair sharing       │
│   │ max       │ │ max       │ │ max       │                        │
│   └───────────┘ └───────────┘ └───────────┘                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 3. Union Filesystems (Layered Images)

Images are built in layers. Each layer is read-only. Changes go to a thin writable layer on top.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    UNION FILESYSTEM LAYERS                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌─────────────────────────────────┐  ← Writable (container)      │
│   │  Your app changes               │     (deleted when container  │
│   │  /app/data/new-file.txt         │      stops, unless volume)   │
│   ├─────────────────────────────────┤                              │
│   │  COPY . /app                    │  ← Read-only (image layer)   │
│   ├─────────────────────────────────┤                              │
│   │  RUN pip install flask          │  ← Read-only (image layer)   │
│   ├─────────────────────────────────┤                              │
│   │  python:3.11-slim               │  ← Read-only (base image)    │
│   └─────────────────────────────────┘                              │
│                                                                     │
│   Layers are SHARED between containers running the same image!      │
│   10 containers from python:3.11 = 1 copy of python, 10 thin layers│
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Why This Matters for SRE

| Benefit | What it means for you |
|---------|----------------------|
| **Isolation** | A misbehaving app can't take down neighbors (mostly) |
| **Reproducibility** | Dev, staging, prod run the EXACT same image |
| **Density** | Run 50 containers where you'd run 10 VMs |
| **Fast recovery** | Container crashes? Start a new one in seconds |
| **Immutability** | No "someone SSH'd and changed things" mysteries |

### 💡 SRE Tip
> The biggest win isn't technology—it's **reproducibility**. When production 
> breaks, you can pull the exact same image and debug locally. No more 
> "can't reproduce it" nightmares.

---

## ✅ Verify Your Understanding

1. **Why can't a container use a different kernel version than its host?**
   <details>
   <summary>Answer</summary>
   Because containers share the host kernel. They're isolated processes, not 
   virtual machines. If the host runs Linux 5.15, all containers use Linux 5.15.
   </details>

2. **If I run 5 containers from the same image, how many copies of the base 
   filesystem exist on disk?**
   <details>
   <summary>Answer</summary>
   One. The image layers are shared (read-only). Each container gets its own 
   thin writable layer on top.
   </details>

3. **What happens if a container tries to use more memory than its cgroup allows?**
   <details>
   <summary>Answer</summary>
   The kernel kills the process (OOMKilled). This is different from VMs where 
   the guest OS might handle memory pressure differently.
   </details>

---

# ═══════════════════════════════════════════════════════════════════════
# SECTION 2: DOCKER FUNDAMENTALS
# ═══════════════════════════════════════════════════════════════════════
**Time: ~20 minutes**

## A. IMAGES: The Blueprint

### What Is an Image?

An image is a **read-only template** containing:
- A base OS filesystem (usually minimal Linux)
- Your application code
- Dependencies (libraries, packages)
- Configuration
- Instructions on how to run

**Analogy**: An image is like a **class** in programming. A container is an **instance** of that class.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    IMAGE vs CONTAINER                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   Image (Template)                 Containers (Running Instances)   │
│   ┌─────────────────┐             ┌─────────────────┐              │
│   │                 │             │  Container 1    │              │
│   │   nginx:1.25    │────────────▶│  (running)      │              │
│   │                 │      │      └─────────────────┘              │
│   │   Read-only     │      │      ┌─────────────────┐              │
│   │   ~50MB         │      └─────▶│  Container 2    │              │
│   │                 │      │      │  (running)      │              │
│   └─────────────────┘      │      └─────────────────┘              │
│                            │      ┌─────────────────┐              │
│                            └─────▶│  Container 3    │              │
│                                   │  (stopped)      │              │
│                                   └─────────────────┘              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Understanding Layers

Every instruction in a Dockerfile creates a layer:

```dockerfile
FROM python:3.11-slim      # Layer 1: Base image (~50MB)
WORKDIR /app               # Layer 2: Metadata only (~0MB)
COPY requirements.txt .    # Layer 3: Just this file (~1KB)
RUN pip install -r requirements.txt  # Layer 4: Installed packages (~20MB)
COPY . .                   # Layer 5: Your code (~500KB)
CMD ["python", "app.py"]   # Layer 6: Metadata only (~0MB)
```

**Why layers matter:**
- Layers are cached! Change line 5? Layers 1-4 are reused.
- Layers are shared! 10 Python apps share the same `python:3.11-slim` base.

### Dockerfile Deep Dive

Let's build a real image step by step.

**Project structure:**
```
my-app/
├── app.py
├── requirements.txt
└── Dockerfile
```

**app.py:**
```python
from flask import Flask
import os

app = Flask(__name__)

@app.route('/')
def hello():
    return f"Hello from {os.environ.get('ENVIRONMENT', 'unknown')}!\n"

@app.route('/health')
def health():
    return "OK\n"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8080)
```

**requirements.txt:**
```
flask==3.0.0
```

**Dockerfile (with explanations):**
```dockerfile
# ─────────────────────────────────────────────────────────────────
# FROM: Start from a base image
# ─────────────────────────────────────────────────────────────────
# Always pin versions! "python:latest" is a ticking time bomb.
FROM python:3.11-slim

# ─────────────────────────────────────────────────────────────────
# WORKDIR: Set the working directory
# ─────────────────────────────────────────────────────────────────
# All subsequent commands run from here. Created if doesn't exist.
WORKDIR /app

# ─────────────────────────────────────────────────────────────────
# COPY requirements first (layer caching optimization)
# ─────────────────────────────────────────────────────────────────
# If requirements.txt hasn't changed, pip install is cached!
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ─────────────────────────────────────────────────────────────────
# COPY application code
# ─────────────────────────────────────────────────────────────────
# This layer changes most often, so it comes LAST
COPY . .

# ─────────────────────────────────────────────────────────────────
# Create non-root user (security!)
# ─────────────────────────────────────────────────────────────────
RUN useradd --create-home appuser
USER appuser

# ─────────────────────────────────────────────────────────────────
# EXPOSE: Document which port the app uses
# ─────────────────────────────────────────────────────────────────
# This is documentation only! It doesn't actually publish the port.
EXPOSE 8080

# ─────────────────────────────────────────────────────────────────
# CMD: Default command when container starts
# ─────────────────────────────────────────────────────────────────
# Use exec form (JSON array) not shell form
CMD ["python", "app.py"]
```

### Building and Tagging

```bash
# Build the image
$ docker build -t my-app:v1 .

# What just happened:
# -t my-app:v1  = name:tag (tag defaults to "latest" if omitted)
# .             = build context (current directory)

# See your images
$ docker images
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
my-app       v1        a1b2c3d4e5f6   10 seconds ago   143MB
python       3.11-slim 789abc123def   2 weeks ago      123MB
```

### CMD vs ENTRYPOINT: The Confusing Duo

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CMD vs ENTRYPOINT                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  CMD = "default arguments" (can be overridden completely)           │
│  ENTRYPOINT = "the executable" (args are appended)                  │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  # Dockerfile with CMD only                                  │   │
│  │  CMD ["python", "app.py"]                                    │   │
│  │                                                              │   │
│  │  docker run my-app              → python app.py              │   │
│  │  docker run my-app bash         → bash (CMD replaced!)       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  # Dockerfile with ENTRYPOINT + CMD                          │   │
│  │  ENTRYPOINT ["python"]                                       │   │
│  │  CMD ["app.py"]                                              │   │
│  │                                                              │   │
│  │  docker run my-app              → python app.py              │   │
│  │  docker run my-app other.py     → python other.py            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 🔥 Common Mistakes: Images

**Mistake 1: Using `latest` tag**
```dockerfile
# ❌ BAD: What version is this? Changes over time!
FROM python:latest

# ✅ GOOD: Pinned version, reproducible builds
FROM python:3.11.4-slim
```

**Mistake 2: Huge images**
```dockerfile
# ❌ BAD: Full Python image is 900MB+
FROM python:3.11

# ✅ GOOD: Slim image is ~120MB
FROM python:3.11-slim

# ✅ BETTER: Alpine is ~50MB (but has gotchas with some packages)
FROM python:3.11-alpine
```

**Mistake 3: Running as root**
```dockerfile
# ❌ BAD: Container runs as root by default
FROM python:3.11-slim
COPY . /app
CMD ["python", "app.py"]

# ✅ GOOD: Create and use non-root user
FROM python:3.11-slim
RUN useradd --create-home appuser
WORKDIR /app
COPY --chown=appuser:appuser . .
USER appuser
CMD ["python", "app.py"]
```

**Mistake 4: Secrets in images**
```dockerfile
# ❌ CATASTROPHICALLY BAD: Secret is in the image forever!
COPY .env /app/.env
# Even if you delete it later, it's in an earlier layer!

# ✅ GOOD: Pass secrets at runtime
# docker run -e DATABASE_URL=... my-app
```

**Mistake 5: Poor layer ordering**
```dockerfile
# ❌ BAD: Code changes invalidate pip install cache
COPY . .
RUN pip install -r requirements.txt

# ✅ GOOD: Copy requirements first, install, then copy code
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

---

## B. CONTAINERS: The Running Process

### Container Lifecycle

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CONTAINER LIFECYCLE                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│         create              start                                   │
│   Image ──────▶ Created ──────────▶ Running ◀──────┐               │
│                    │                   │           │                │
│                    │                   │ stop      │ restart        │
│                    │                   ▼           │                │
│                    │               Stopped ────────┘                │
│                    │                   │                            │
│                    │ rm                │ rm                         │
│                    ▼                   ▼                            │
│                 Deleted             Deleted                         │
│                                                                     │
│   Note: "docker run" = "docker create" + "docker start"             │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### docker run: The Flags That Matter

```bash
# Basic run (foreground, attached)
$ docker run nginx

# ─────────────────────────────────────────────────────────────────
# -d: Detached mode (background)
# ─────────────────────────────────────────────────────────────────
$ docker run -d nginx
# Returns container ID, runs in background

# ─────────────────────────────────────────────────────────────────
# --name: Give it a name (instead of random names like "zealous_pike")
# ─────────────────────────────────────────────────────────────────
$ docker run -d --name webserver nginx

# ─────────────────────────────────────────────────────────────────
# -p: Port mapping (HOST:CONTAINER)
# ─────────────────────────────────────────────────────────────────
$ docker run -d -p 8080:80 nginx
# Access nginx on http://localhost:8080
# Traffic: localhost:8080 → container:80

# ─────────────────────────────────────────────────────────────────
# -e: Environment variables
# ─────────────────────────────────────────────────────────────────
$ docker run -d -e ENVIRONMENT=production -e DEBUG=false my-app

# ─────────────────────────────────────────────────────────────────
# -v: Volume mount (HOST_PATH:CONTAINER_PATH)
# ─────────────────────────────────────────────────────────────────
$ docker run -d -v /data/nginx:/usr/share/nginx/html nginx
# Files on host appear inside container

# ─────────────────────────────────────────────────────────────────
# --rm: Automatically remove container when it stops
# ─────────────────────────────────────────────────────────────────
$ docker run --rm nginx
# Great for one-off commands, no zombie containers

# ─────────────────────────────────────────────────────────────────
# Combined: A realistic example
# ─────────────────────────────────────────────────────────────────
$ docker run -d \
    --name my-app \
    --rm \
    -p 8080:8080 \
    -e ENVIRONMENT=staging \
    -v $(pwd)/config:/app/config:ro \
    my-app:v1
```

### Essential Container Commands

```bash
# ─────────────────────────────────────────────────────────────────
# List containers
# ─────────────────────────────────────────────────────────────────
$ docker ps           # Running only
$ docker ps -a        # All (including stopped)

# ─────────────────────────────────────────────────────────────────
# Logs: See what's happening inside
# ─────────────────────────────────────────────────────────────────
$ docker logs webserver           # All logs
$ docker logs -f webserver        # Follow (like tail -f)
$ docker logs --tail 100 webserver  # Last 100 lines
$ docker logs --since 5m webserver  # Last 5 minutes

# ─────────────────────────────────────────────────────────────────
# Exec: Run commands inside running container
# ─────────────────────────────────────────────────────────────────
$ docker exec webserver ls /etc/nginx
$ docker exec -it webserver bash   # Interactive shell
# -i = interactive (keep STDIN open)
# -t = allocate a TTY

# ─────────────────────────────────────────────────────────────────
# Inspect: Deep dive into container details
# ─────────────────────────────────────────────────────────────────
$ docker inspect webserver

# Get specific info with format
$ docker inspect --format '{{.NetworkSettings.IPAddress}}' webserver
172.17.0.2

$ docker inspect --format '{{.State.Status}}' webserver
running

# ─────────────────────────────────────────────────────────────────
# Stats: Resource usage (like top for containers)
# ─────────────────────────────────────────────────────────────────
$ docker stats
CONTAINER ID   NAME        CPU %     MEM USAGE / LIMIT     MEM %
abc123         webserver   0.00%     5.2MiB / 7.77GiB      0.07%

# ─────────────────────────────────────────────────────────────────
# Stop / Start / Restart
# ─────────────────────────────────────────────────────────────────
$ docker stop webserver    # Graceful (SIGTERM, then SIGKILL after 10s)
$ docker kill webserver    # Immediate (SIGKILL)
$ docker start webserver   # Start a stopped container
$ docker restart webserver # Stop + Start

# ─────────────────────────────────────────────────────────────────
# Remove containers
# ─────────────────────────────────────────────────────────────────
$ docker rm webserver           # Remove stopped container
$ docker rm -f webserver        # Force remove running container
$ docker container prune        # Remove all stopped containers
```

### 🔥 Common Mistakes: Containers

**Mistake 1: Forgetting --rm for one-off tasks**
```bash
# ❌ BAD: Creates zombie container
$ docker run ubuntu echo "hello"

# Over time:
$ docker ps -a
... 50 stopped containers ...

# ✅ GOOD: Clean up automatically
$ docker run --rm ubuntu echo "hello"
```

**Mistake 2: Not mapping ports**
```bash
# ❌ "Why can't I access my app?"
$ docker run -d nginx
$ curl localhost:80
# Connection refused!

# ✅ GOOD: Map the port
$ docker run -d -p 8080:80 nginx
$ curl localhost:8080
# Works!
```

**Mistake 3: Using docker exec for debugging without knowing the shell**
```bash
# ❌ Container might not have bash
$ docker exec -it container bash
OCI runtime exec failed: exec failed: bash: executable file not found

# ✅ Try sh (more common in minimal images)
$ docker exec -it container sh
```

---

## C. NETWORKING: How Containers Communicate

### Default Bridge Network

When you install Docker, it creates a default network called `bridge`.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DEFAULT BRIDGE NETWORK                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Host Machine (your laptop/server)                                  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                                                              │  │
│  │   ┌────────────┐      ┌────────────┐      ┌────────────┐    │  │
│  │   │ Container  │      │ Container  │      │ Container  │    │  │
│  │   │ 172.17.0.2 │      │ 172.17.0.3 │      │ 172.17.0.4 │    │  │
│  │   └─────┬──────┘      └─────┬──────┘      └─────┬──────┘    │  │
│  │         │                   │                   │            │  │
│  │   ══════╪═══════════════════╪═══════════════════╪═══════     │  │
│  │         │        docker0 bridge (172.17.0.1)    │            │  │
│  │   ══════╧═══════════════════════════════════════╧═══════     │  │
│  │                             │                                │  │
│  └─────────────────────────────┼────────────────────────────────┘  │
│                                │                                    │
│                            eth0 (NAT to internet)                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Container-to-Container Communication

**Option 1: By IP (fragile)**
```bash
# Find container IP
$ docker inspect --format '{{.NetworkSettings.IPAddress}}' container1
172.17.0.2

# From another container
$ docker exec container2 curl http://172.17.0.2:80
# Works, but IP changes when container restarts!
```

**Option 2: User-defined network + DNS (correct)**
```bash
# Create a network
$ docker network create my-network

# Run containers on that network
$ docker run -d --name web --network my-network nginx
$ docker run -d --name api --network my-network my-api

# Now containers can find each other BY NAME
$ docker exec api curl http://web:80
# Docker provides DNS resolution on user-defined networks!
```

### Port Mapping Deep Dive

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PORT MAPPING                                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   docker run -p 8080:80 nginx                                       │
│                                                                     │
│   External World                                                    │
│         │                                                           │
│         │ request to host:8080                                      │
│         ▼                                                           │
│   ┌───────────────────────────────────────────────┐                │
│   │  Host Machine                                 │                │
│   │      │                                        │                │
│   │      │ iptables DNAT rule                     │                │
│   │      ▼                                        │                │
│   │  ┌─────────────────────────────────────────┐ │                │
│   │  │  Container (nginx)                      │ │                │
│   │  │      listening on :80                   │ │                │
│   │  │                                         │ │                │
│   │  └─────────────────────────────────────────┘ │                │
│   └───────────────────────────────────────────────┘                │
│                                                                     │
│   Syntax: -p [HOST_IP:]HOST_PORT:CONTAINER_PORT                    │
│                                                                     │
│   Examples:                                                         │
│   -p 8080:80         → 0.0.0.0:8080 → container:80                 │
│   -p 127.0.0.1:8080:80  → localhost only                           │
│   -p 80:80           → same port mapping                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 💡 SRE Tip: Network Debugging
```bash
# See all networks
$ docker network ls

# Inspect a network (see connected containers)
$ docker network inspect bridge

# Which network is a container on?
$ docker inspect --format '{{json .NetworkSettings.Networks}}' container1
```

---

## D. STORAGE: Data Persistence

### The Problem: Container Filesystem is Ephemeral

```bash
# Create a file inside container
$ docker run --name test ubuntu bash -c "echo 'important data' > /data.txt"

# Remove and recreate container
$ docker rm test
$ docker run --name test ubuntu cat /data.txt
cat: /data.txt: No such file or directory

# Data is GONE! The writable layer was deleted with the container.
```

### Volumes vs Bind Mounts

```
┌─────────────────────────────────────────────────────────────────────┐
│                    STORAGE OPTIONS                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   VOLUMES (Managed by Docker)                                       │
│   ┌─────────────────────────────────────────────────────────────┐  │
│   │  • Stored in /var/lib/docker/volumes/                       │  │
│   │  • Docker manages the lifecycle                              │  │
│   │  • Best for: databases, persistent app data                  │  │
│   │  • Can be shared between containers                          │  │
│   │  • Works the same on Linux/Mac/Windows                       │  │
│   │                                                              │  │
│   │  docker run -v my-data:/app/data nginx                       │  │
│   │              ↑ volume name (no path = Docker creates it)     │  │
│   └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
│   BIND MOUNTS (Your files on host)                                  │
│   ┌─────────────────────────────────────────────────────────────┐  │
│   │  • You specify exact host path                               │  │
│   │  • Full control over location                                │  │
│   │  • Best for: config files, development (live reload)         │  │
│   │  • Host path must exist                                      │  │
│   │                                                              │  │
│   │  docker run -v /home/user/config:/app/config nginx           │  │
│   │              ↑ absolute path = bind mount                    │  │
│   └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Volume Commands

```bash
# Create a named volume
$ docker volume create app-data

# List volumes
$ docker volume ls
DRIVER    VOLUME NAME
local     app-data

# Use the volume
$ docker run -d -v app-data:/data nginx

# Inspect volume
$ docker volume inspect app-data

# Clean up unused volumes
$ docker volume prune
```

### Bind Mount Examples

```bash
# Development: Live reload of code
$ docker run -d \
    -v $(pwd)/src:/app/src \
    -p 3000:3000 \
    node-dev-image

# Configuration: Mount config file (read-only)
$ docker run -d \
    -v /etc/myapp/config.yaml:/app/config.yaml:ro \
    my-app
#                                             ↑ read-only flag
```

### 🔥 Common Mistakes: Storage

**Mistake 1: Database without volume = DATA LOSS**
```bash
# ❌ CATASTROPHIC: Database data lives only in container layer
$ docker run -d postgres

# Container dies, database is GONE

# ✅ GOOD: Always use volumes for databases
$ docker run -d -v postgres-data:/var/lib/postgresql/data postgres
```

**Mistake 2: Bind mount overwrites container files**
```bash
# Container has /app with files
# Your empty host directory /code is mounted to /app
$ docker run -v /code:/app my-app

# /app in container is now EMPTY (host overwrote it!)

# ✅ Solution: Use named volume, or ensure host dir has the files
```

**Mistake 3: Permission issues with bind mounts**
```bash
# Container runs as user 1000
# Host directory is owned by root
# Container can't write!

# ✅ Solution: Match UIDs or use named volumes
$ docker run -u $(id -u):$(id -g) -v $(pwd)/data:/data my-app
```

---

## E. DOCKER COMPOSE: Multi-Container Applications

### Why Docker Compose Exists

Running one container? Easy. Running an app with web server, API, database, and cache?

```bash
# Without Compose: This gets old fast
$ docker network create myapp
$ docker run -d --name db --network myapp -v pgdata:/var/lib/postgresql/data postgres
$ docker run -d --name redis --network myapp redis
$ docker run -d --name api --network myapp -e DATABASE_URL=... my-api
$ docker run -d --name web --network myapp -p 80:80 nginx

# Remembering all this? Reproducing it? Nightmare.
```

### docker-compose.yml: Infrastructure as Code

```yaml
# docker-compose.yml
version: '3.8'

services:
  # ─────────────────────────────────────────────────────────────
  # Web server (nginx)
  # ─────────────────────────────────────────────────────────────
  web:
    image: nginx:1.25
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api
    restart: unless-stopped

  # ─────────────────────────────────────────────────────────────
  # Python API
  # ─────────────────────────────────────────────────────────────
  api:
    build: ./api                  # Build from Dockerfile in ./api
    environment:
      - DATABASE_URL=postgresql://postgres:secret@db:5432/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis
    restart: unless-stopped

  # ─────────────────────────────────────────────────────────────
  # PostgreSQL database
  # ─────────────────────────────────────────────────────────────
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: myapp
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: unless-stopped

  # ─────────────────────────────────────────────────────────────
  # Redis cache
  # ─────────────────────────────────────────────────────────────
  redis:
    image: redis:7
    restart: unless-stopped

# Named volumes (managed by Docker)
volumes:
  postgres-data:
```

### Docker Compose Commands

```bash
# Start all services (detached)
$ docker compose up -d
Creating network "myapp_default" with the default driver
Creating myapp_db_1    ... done
Creating myapp_redis_1 ... done
Creating myapp_api_1   ... done
Creating myapp_web_1   ... done

# View running services
$ docker compose ps

# View logs (all services)
$ docker compose logs

# View logs (one service, follow)
$ docker compose logs -f api

# Stop all services
$ docker compose stop

# Stop and remove containers, networks
$ docker compose down

# Also remove volumes (⚠️ deletes data!)
$ docker compose down -v

# Rebuild images
$ docker compose build

# Recreate containers (pick up changes)
$ docker compose up -d --force-recreate
```

### Complete Example: Flask + PostgreSQL

**Project structure:**
```
my-project/
├── docker-compose.yml
├── app/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
└── init.sql
```

**app/Dockerfile:**
```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

RUN useradd --create-home appuser
USER appuser

EXPOSE 5000

CMD ["python", "app.py"]
```

**app/requirements.txt:**
```
flask==3.0.0
psycopg2-binary==2.9.9
```

**app/app.py:**
```python
from flask import Flask, jsonify
import psycopg2
import os

app = Flask(__name__)

def get_db():
    return psycopg2.connect(os.environ['DATABASE_URL'])

@app.route('/')
def hello():
    return jsonify({"message": "Hello from Flask!"})

@app.route('/users')
def users():
    conn = get_db()
    cur = conn.cursor()
    cur.execute("SELECT id, name FROM users")
    users = [{"id": row[0], "name": row[1]} for row in cur.fetchall()]
    cur.close()
    conn.close()
    return jsonify(users)

@app.route('/health')
def health():
    try:
        conn = get_db()
        conn.close()
        return jsonify({"status": "healthy"})
    except Exception as e:
        return jsonify({"status": "unhealthy", "error": str(e)}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**init.sql:**
```sql
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

INSERT INTO users (name) VALUES ('Alice'), ('Bob'), ('Charlie');
```

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  app:
    build: ./app
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://postgres:supersecret@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: appdb
      POSTGRES_PASSWORD: supersecret
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  postgres-data:
```

**Try it:**
```bash
$ docker compose up -d
$ curl http://localhost:5000/
{"message":"Hello from Flask!"}

$ curl http://localhost:5000/users
[{"id":1,"name":"Alice"},{"id":2,"name":"Bob"},{"id":3,"name":"Charlie"}]

$ curl http://localhost:5000/health
{"status":"healthy"}
```

### 💡 SRE Tips for Docker Compose

1. **Always use `depends_on` with health checks** in production-like environments
2. **Pin all image versions** - don't use `latest`
3. **Use `.env` file for secrets** (but don't commit it!)
4. **Set `restart: unless-stopped`** for services that should survive host reboots

---

## ✅ Verify Your Understanding: Section 2

1. **You change `requirements.txt` and rebuild. Which Dockerfile layers get rebuilt?**
   <details>
   <summary>Answer</summary>
   The `COPY requirements.txt .` layer, the `RUN pip install` layer, and all 
   subsequent layers. Earlier layers (FROM, WORKDIR) are cached.
   </details>

2. **What's the difference between `docker run -v mydata:/app` and `docker run -v /home/user/data:/app`?**
   <details>
   <summary>Answer</summary>
   First creates/uses a Docker-managed volume named "mydata". Second is a bind 
   mount that directly maps the host directory to the container.
   </details>

3. **A container can ping another by name on the default bridge network. True or false?**
   <details>
   <summary>Answer</summary>
   False! DNS resolution by container name only works on user-defined networks,
   not the default bridge. You'd need to create a network with `docker network create`.
   </details>

4. **Why should you COPY requirements.txt before COPY . . in a Python Dockerfile?**
   <details>
   <summary>Answer</summary>
   Layer caching optimization. If you copy code first, any code change invalidates 
   the pip install cache. By copying requirements.txt first, pip install only 
   reruns when dependencies change.
   </details>

5. **A container running a database gets removed. Is the data recoverable?**
   <details>
   <summary>Answer</summary>
   Only if you used a volume! If the data was in the container's writable layer 
   (no -v flag), it's gone forever. This is why databases ALWAYS need volumes.
   </details>

---

## 🎯 Quick Reference: Docker Commands

```bash
# ═══════════════════════════════════════════════════════════════════
# IMAGES
# ═══════════════════════════════════════════════════════════════════
docker build -t name:tag .           # Build image
docker images                         # List images
docker rmi image                      # Remove image
docker image prune                    # Remove unused images

# ═══════════════════════════════════════════════════════════════════
# CONTAINERS
# ═══════════════════════════════════════════════════════════════════
docker run -d --name c -p 80:80 img  # Run container
docker ps                             # List running
docker ps -a                          # List all
docker logs -f container              # Follow logs
docker exec -it container sh          # Shell into container
docker stop container                 # Graceful stop
docker rm container                   # Remove container

# ═══════════════════════════════════════════════════════════════════
# NETWORKS
# ═══════════════════════════════════════════════════════════════════
docker network create mynet           # Create network
docker network ls                     # List networks
docker network inspect mynet          # Network details

# ═══════════════════════════════════════════════════════════════════
# VOLUMES
# ═══════════════════════════════════════════════════════════════════
docker volume create mydata           # Create volume
docker volume ls                      # List volumes
docker volume inspect mydata          # Volume details

# ═══════════════════════════════════════════════════════════════════
# COMPOSE
# ═══════════════════════════════════════════════════════════════════
docker compose up -d                  # Start services
docker compose down                   # Stop services
docker compose logs -f service        # Follow service logs
docker compose ps                     # List services
docker compose build                  # Rebuild images
```

---

**Next up: Section 3 - From Docker to Kubernetes (Why Docker Compose isn't enough)**
