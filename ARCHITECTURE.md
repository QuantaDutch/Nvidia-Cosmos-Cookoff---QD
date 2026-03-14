# High-Level Architecture

This document describes the public, review-safe architecture of the project.

## Design principle

The system separates **scene interpretation** from **physical execution**.

- **Perception / Reasoning layer**: interprets observed products and scene context
- **Execution / Coordination layer**: turns structured outputs into deterministic operational decisions

## Public architecture view

### 1. Input layer

Inputs can include:

- product imagery
- order-related imagery
- warehouse scene state
- manually introduced safety-relevant objects or zones

### 2. Cosmos reasoning layer

Cosmos is used to extract structured understanding from visual inputs.

Examples of public-safe outputs:

- product-level interpretation
- category-level interpretation
- scene change interpretation
- identification of safety-relevant context such as a forklift presence

### 3. QD coordination layer

QD receives structured outputs and uses them to drive warehouse behavior.

Public-safe responsibilities:

- task allocation
- robot assignment
- route selection
- reservation handling
- drop logic
- coordinated replanning under changing conditions

### 4. Safety policy layer

A forklift policy influences traffic behavior when a forklift or risk zone is present.

Public-safe behavior:

- route preference changes near the risk area
- lower-risk corridors become more favorable
- coordinated flow is preserved while adapting to new constraints

### 5. Output layer

Observable outputs include:

- updated robot paths
- changes in traffic flow
- adaptation to hazards
- continued task execution under revised routing conditions

## What is intentionally not disclosed here

This public architecture document does not disclose:

- internal scoring logic
- private optimization details
- proprietary route field construction
- internal decision heuristics
- implementation-specific control logic
- private engineering benchmarks beyond what is publicly demonstrated
