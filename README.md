# Smart Warehouse: Robotic Arms & Shared Tools

A client/server simulation in C of a smart warehouse where several **robotic arms** (clients) share a limited set of **tools** managed by a central server. It is a practical exercise in network programming and concurrency: TCP sockets, POSIX threads and mutexes.

## How it works

- The **server** (`gestionnaire_outils`) manages 5 tools and handles each connected arm in its own thread.
- Each **robotic arm** (`bras_robotique`) runs a number of tasks. For every task it:
  1. waits a random time (idle),
  2. asks the server for two different tools,
  3. works for a few seconds once it gets them,
  4. releases the tools.
- Each tool is protected by a mutex. Tools are always locked in increasing order of their id, which prevents deadlocks between arms.
- The server logs every connection, request and release with a timestamp in `logs.txt`.

### Protocol

| Message (client → server) | Server reply |
|---|---|
| `DEMANDE_DEUX_OUTILS <id1> <id2>` | `OK` if both tools are free, `OCCUPE` otherwise (the arm retries) |
| `LIBERATION_OUTIL <id1> <id2>` | tools are marked free again |

The server listens on port `8080`. Clients connect to `127.0.0.1`.

## Build

Requires Linux (or WSL) with `gcc` and POSIX threads.

```bash
cd entrepot_intelligent
make
```

This builds `serveur/serv` and `client/cli`. Use `make clean` to remove them.

## Usage

Start the server, then one or more arms in other terminals:

```bash
./serveur/serv
./client/cli <number_of_tasks>
```

Stop the server with `Ctrl+C`.

## Project structure

```text
entrepot_intelligent/
├── include/commun.h                 shared constants and structures
├── serveur/gestionnaire_outils.c    multithreaded tool server
├── client/bras_robotique.c          robotic arm client
└── makefile
```
