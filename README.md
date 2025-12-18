# Readers–Writers Chat Application

## Overview
This project is a real-time chat application that demonstrates the **Readers–Writers synchronization problem** in a **distributed network environment**. It ensures safe, consistent, and fair access to a shared chat history when multiple clients read and write concurrently over WebSocket connections.

The system guarantees:
- Concurrent access for multiple readers
- Exclusive access for writers
- Fair scheduling without starvation
- Race-condition-free message handling

---

## Problem Statement
The classical **Readers–Writers problem** requires:
- Multiple readers to access shared data simultaneously
- Writers to have exclusive access while modifying shared data

In a networked chat system:
- The shared resource is the chat message history
- Clients are remote and distributed
- OS-level locks cannot be used
- Synchronization must be enforced at the application level

This project implements a synchronization protocol over WebSockets to address these challenges.

---

## System Architecture
The application follows a layered architecture:

### Client Layer
- Browser-based UI using HTML, CSS, and JavaScript
- Handles authentication, role selection, and chat interface

### HTTP Layer
- Handles login and signup requests
- Serves static files
- Issues authentication tokens

### WebSocket Layer
- Maintains persistent, full-duplex connections
- Handles real-time messaging
- Implements synchronization logic

### Data Layer
- In-memory storage for users and chat history
- Maintains concurrency control state

**Flow:**
Client → HTTP Authentication → Token Issued → WebSocket Connection → Real-time Messaging

---

## Network Communication
- Uses the **WebSocket protocol** for low-latency, bidirectional communication
- HTTP connection is upgraded to WebSocket
- Authentication tokens are validated during WebSocket connection
- All communication follows a **JSON-based message protocol**

---

## Message Handling
- Clients optimistically render messages using temporary IDs
- Server assigns permanent IDs and timestamps
- Messages are broadcast to all connected clients
- Writers are notified if messages are queued due to active readers or writers

---

## Concurrency Control (Readers–Writers Lock)

### Shared State
- Reader count (active readers)
- Writer lock flag
- FIFO queue for waiting writers

### Rules Enforced
- Multiple readers may read concurrently
- Only one writer may write at a time
- Writers wait if any readers are active
- Writers are processed in FIFO order
- Disconnected clients are removed safely from queues

This ensures correctness, fairness, and consistency.

---

## Critical Section
The critical section includes:
- Appending a new message to shared chat history
- Broadcasting the message to all clients

Only one writer can enter the critical section at a time.

---

## Fairness and Safety
- Readers are never starved by writers
- Writers cannot bypass active readers
- FIFO scheduling ensures fairness
- Atomic checks prevent race conditions
- Stale or disconnected clients do not block execution

---

## Testing and Validation
The system has been validated against:
- Multiple concurrent readers
- Concurrent writer access
- FIFO writer queue ordering
- Reader and writer disconnections
- Starvation prevention scenarios

All tests confirm correct synchronization and data consistency.

---

## Key Technical Concepts
- WebSocket lifecycle management
- Distributed synchronization
- Readers–Writers problem implementation
- Mutual exclusion and critical sections
- Fair scheduling using queues
- Race condition prevention

---

## Performance Characteristics
- Low message latency (tens of milliseconds)
- Unlimited concurrent readers
- Single active writer
- FIFO writer queue
- Short critical section duration

---

## Applications
This design pattern is applicable to:
- Real-time collaborative editors
- Messaging platforms
- Shared dashboards
- Distributed systems requiring synchronized shared-state access

---

## Conclusion
This project demonstrates how classical operating system synchronization problems can be safely implemented in modern distributed web applications using WebSockets and application-level locking mechanisms.
