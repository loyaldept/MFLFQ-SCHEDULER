
**Course:** CMSC 326 - Operating Systems  
**Group:** Mykhailo Pryshchepa & Zuhayr Abdullazhanov  
**Repository:** MLFQ-SCHEDULER
https://github.com/loyaldept/MLFQ-SCHEDULER.git

## Overview

This project implements a full Multi-Level Feedback Queue (MLFQ) scheduler in Pintos (20 queues, priorities 0–19)

## Key Features

- Dynamic priority demotion after quantum exhaustion
- Round-robin within same-priority queues
- Quantum usage preserved across blocking and preemption
- Global priority boost every 50 ticks (including blocked threads)
- Backward-compatible legacy ready_list when -mlfqs is off

## Project Structure
```

