# Read-Only DevOps Tools

The assistant can call the diagnostic tools below while answering a user in text chat or by voice. The Quick Actions panel includes shortcuts for common host checks. Tool calls report activity in the conversation.

## Host and network diagnostics

| Tool | Purpose | Example request |
|---|---|---|
| `check_cpu_usage` | Reads CPU utilization in the backend environment | "What's my CPU usage?" |
| `check_memory_usage` | Reads memory utilization in the backend environment | "Check memory usage." |
| `check_disk_usage` | Reads usage for the root filesystem | "Check disk space." |
| `list_running_processes` | Lists up to 10 processes ordered by memory usage | "List the top running processes." |
| `check_network_status` | Reports hostname, interface traffic, listening TCP ports, and an internet connectivity check | "Check network status." |
| `check_system_uptime` | Reports uptime and load average | "Check system uptime." |
| `check_security_status` | Runs a basic check for root privileges, ports listening on all interfaces, and selected SSH settings | "Run a basic security status check." |

These metrics describe the environment where the backend runs. In Docker, that is the container/runtime environment, not necessarily the host operating system. Process, network, uptime, and security checks read Linux `/proc` files and may be unavailable in other environments. The security check is not a full security audit.

## Connectivity checks

| Tool | Purpose | Example request |
|---|---|---|
| `check_local_port` | Attempts a TCP connection to a host and port | "Check port 8080 on localhost." |
| `check_http_endpoint` | Requests an HTTP or HTTPS endpoint and reports its status | "Check http://localhost:8080/health." |

When running in Docker Compose, `localhost` refers to the VoiceOps container. Use `host.docker.internal` to check a service on the host machine.

## Docker diagnostics

Docker tools use the Docker Engine API and are available only when the application can access the Docker socket. They provide:

| Tool | Purpose | Example request |
|---|---|---|
| `list_docker_containers` | Lists running containers | "Show running Docker containers." |
| `list_all_docker_containers` | Lists running and stopped containers | "Show all Docker containers." |
| `get_docker_container_logs` | Retrieves recent logs for a named container (50 lines by default; up to 500) | "Show the last 50 log lines for container api." |
| `get_docker_container_stats` | Reports a container's CPU and memory usage | "Check resource stats for container api." |
| `list_docker_images` | Lists local images | "List Docker images." |
| `inspect_docker_container` | Reports selected container details | "Inspect container api." |
| `get_docker_container_status` | Reports a container's state | "What's the status of container api?" |
| `list_docker_volumes` | Lists Docker volumes | "List Docker volumes." |
| `get_docker_network_info` | Reports Docker network and connected-container information | "Show Docker network information." |
| `get_docker_system_info` | Reports Docker version, storage driver, and resource counts | "Show Docker system information." |

The default `compose.yaml` mounts the Docker socket to enable these tools. Socket access is security-sensitive and should only be enabled for a trusted local demo. The `compose.safe.yaml` configuration does not mount it. See [Docker Compose setup](DOCKER_COMPOSE.md).

## Boundaries

The tools are for observation. They do not execute arbitrary shell commands, modify files, restart or delete containers, or make changes to Kubernetes, Jenkins, or cloud infrastructure. The assistant can explain how to perform actions, but should not claim it has executed actions for which no tool exists.
