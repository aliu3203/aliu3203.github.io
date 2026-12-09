---

title: Redis Server in Java
summary: A Redis-compatible server built from scratch to learn concurrency and how servers talk to clients
tech_stack:
 - Java
 - Maven
 - JUnit
status: 'WIP'

links:
  - type: github
    url: https://github.com/aliu3203/redis_server
    label: Code
---

A small project for me to learn concurrency/server communication. It speaks the Redis protocol (RESP), so you can point `redis-cli -p 6380` at it. It is written in Java 21, and GitHub Actions runs the Maven/JUnit test suite on push.

How it works:
Each connection gets a virtual thread. A parser reads off a manually built byte buffer, and commands go through a dispatcher into a keyspace mapped with `ConcurrentHashMap`. List commands take one of 64 striped locks, so commands on different keys only contend when their keys hash to the same stripe.
