# AI-Assisted Parameter Extraction for RISC-V Specifications

## Model Details

- **Model**: Antigravity (Google DeepMind)
- **Context Length**: Multi-turn conversation context
- **Description**: Agentic AI coding assistant specializing in technical analysis and structured data extraction.

## Prompt Engineering Strategy

### 1. Role Assignment

I adopted the persona of a **Senior CPU Architect** to ensure the analysis focused on hardware design constraints rather than just linguistic patterns.

### 2. Keyword & Concept Analysis

Instead of relying solely on keywords like "may" or "optional", I analyzed the text for:

- **Configuration Ranges**: "power-of-two", "12-bit encoding".
- **Design Constraints**: "natural alignment", "uniformity".
- **Implementation Choices**: "implementation-specific", "implementation-defined".
- **Fixed Standards**: "standard RISC-V ISA sets aside", "by convention".

### 3. Hallucination Prevention (Grounding)

To ensure accuracy and avoid hallucination:

- **Quote Requirement**: Every extracted parameter is strictly paired with a `source` and a verbatim `quote` from the text.
- **Negative Constraints**: I explicitly looked for what the spec _enforces_ versus what it _allows_.

## Processing the Snippets

### Snippet 1: Cache Configuration (Privileged Spec 19.3.1)

- **Challenge**: The text mixes physical properties (NAPOT) with implementation freedoms (capacity).
- **Extraction**: Identified `Block Size` and `Capacity` as implementation-specific, but noted the **conditional constraint** of "Uniformity" introduced by CMO extensions.

### Snippet 2: CSR Addressing (Privileged Spec 2.1)

- **Challenge**: Decoding the bit-fields from the text description.
- **Extraction**: Mapped the specific bit ranges (11:10, 9:8) to their fixed functional definitions (R/W permissions, Privilege levels).

---

_Refer to `extracted_parameters.yaml` for the structured output._
