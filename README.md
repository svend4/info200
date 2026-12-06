# info200 — Information Architecture Repository

**A foundational research repository for information systems, data organization, and knowledge architecture — part of the extended INFO-* meta-research program.**

## Overview

info200 is a **research-grade information architecture (IA) repository** designed to explore knowledge representation, data organization patterns, and information system design principles. While the original README was minimal ("info"), this document provides comprehensive structure and guidance.

This repository serves as a **reference implementation** and **design laboratory** for:
- Information classification hierarchies
- Metadata schemas
- Knowledge graph structures
- Data interchange formats
- Cross-domain information patterns

It complements the broader INFO-* ecosystem:
- **info140** — Semantic visualization (MERIDIAN: P78 Living Ring)
- **info150** — Medical decision-support (triage4 monorepo with 14 siblings)
- **info200** — *Information architecture fundamentals* (this repo)
- **info20dd** — Claude Code extensibility guide
- **infod10** — Jupyter-based data analysis templates
- **infod20** — Information classification systems

## Quick Start

### For Researchers

```bash
# Clone the repository
git clone https://github.com/svend4/info200.git
cd info200

# Explore the structure
ls -la

# Read documentation (once added)
# cat docs/architecture.md
# cat docs/schemas.md
# cat docs/examples.md
```

### For Practitioners

If you're implementing an information system:

1. **Identify your domain** — What type of information do you manage?
   - Medical (see info150 for triage systems)
   - Semantic/linguistic (see info140 for meaning representation)
   - Educational / instructional (see info20dd for knowledge encoding)
   - Scientific data (see infod10 for analysis patterns)

2. **Choose your schema** — Once docs/ is populated, select the appropriate information model

3. **Adapt patterns** — Copy schemas from info200, customize for your domain

4. **Document your choices** — Add a domain-specific README to your implementation

## Philosophy

Information architecture answers: **"How should knowledge be structured so that it can be reliably stored, transmitted, understood, and acted upon?"**

This is not a technical question alone. It's fundamentally about:

- **Epistemology** — What counts as "true" information?
- **Semiotics** — How do symbols represent meaning?
- **Pragmatics** — What must the information enable (decisions, communication, learning)?
- **Governance** — Who controls the structure? How do changes propagate?

info200 explores these questions through **implemented examples** rather than theory alone.

## Project Structure

```
info200/
├── LICENSE                             # AGPL-3.0
├── README.md                           # (Original: minimal)
├── docs/                               # (To be populated)
│   ├── architecture.md                 # Information architecture fundamentals
│   ├── schemas/                        # Domain-specific information schemas
│   │   ├── medical.md                  # Medical record structure
│   │   ├── semantic.md                 # Semantic/linguistic structures
│   │   ├── temporal.md                 # Time-based information
│   │   ├── spatial.md                  # Geographic/spatial information
│   │   ├── social.md                   # Social network structures
│   │   └── mixed.md                    # Hybrid / multi-domain
│   │
│   ├── examples/                       # Reference implementations
│   │   ├── json_schema/                # JSON Schema definitions
│   │   ├── rdf_ttl/                    # RDF Turtle examples
│   │   ├── protobuf/                   # Protocol Buffer definitions
│   │   └── sql/                        # Relational schema examples
│   │
│   ├── design_patterns/                # Reusable patterns
│   │   ├── hierarchies.md              # Tree structures, taxonomies
│   │   ├── graphs.md                   # Graph-based relationships
│   │   ├── versioning.md               # Schema evolution over time
│   │   ├── validation.md               # Constraint checking
│   │   └── transformation.md           # Data interchange & mapping
│   │
│   ├── comparison.md                   # Schema comparison matrix
│   ├── migration.md                    # Switching between schemas
│   └── roadmap.md                      # Future research directions
│
├── implementations/                    # Working examples
│   ├── json/                           # JSON-based schemas
│   ├── rdf/                            # RDF/Linked Data implementations
│   ├── sql/                            # Relational database schemas
│   ├── graph/                          # Graph database structures
│   └── hybrid/                         # Multi-paradigm examples
│
├── tests/                              # Schema validation tests
│   ├── json_schema_tests.py            # JSON validation
│   ├── rdf_shape_tests.py              # SHACL constraints
│   ├── data_quality_tests.py           # Coherence checking
│   └── compatibility_tests.py          # Cross-format translation
│
├── tools/                              # Utility scripts
│   ├── schema_validator.py             # Validate data against schemas
│   ├── schema_migrator.py              # Convert between formats
│   ├── schema_visualizer.py            # Generate diagrams
│   └── schema_generator.py             # Create schemas from examples
│
├── benchmarks/                         # Performance comparisons
│   ├── query_performance.md            # Read/write latency
│   ├── storage_efficiency.md           # Disk usage comparison
│   └── compatibility_matrix.md         # Format conversion overhead
│
└── .github/
    └── workflows/
        └── qa.yml                      # Schema validation CI
```

## Core Concepts

### 1. Information Schema

A **schema** defines the structure, types, and constraints for information:

```yaml
# Example: Medical information schema
entity:
  name: "Patient"
  attributes:
    id:
      type: "UUID"
      required: true
      unique: true
    name:
      type: "String"
      required: true
      max_length: 256
    birth_date:
      type: "Date"
      required: true
      constraint: "age >= 0"
    medical_history:
      type: "Array[Diagnosis]"
      required: false
      max_items: 1000
```

### 2. Hierarchy vs. Graph

**Hierarchy (Tree):**
```
Organization
├── Department A
│   ├── Team 1
│   │   ├── Alice
│   │   └── Bob
│   └── Team 2
└── Department B
```

**Graph (Network):**
```
Alice ──[collaborates]──> Bob
  ↓                        ↑
  [manages]           [reports_to]
  ↓                        ↓
Team 1 ──[in_department]─> Department A
```

Graphs are more expressive (many-to-many relationships) but harder to reason about.

### 3. Schema Evolution

Schemas change over time. Strategies:

- **Versioning** — Keep old + new schemas side-by-side
- **Gradual Migration** — Coexist during transition period
- **Deprecation** — Mark old fields as obsolete (but readable)
- **Validation** — Ensure data remains valid across versions

### 4. Semantic Coherence

Information is **coherent** when:
- No contradictions (can't be both "alive" and "dead")
- Consistency (if Alice manages Bob, Bob must report to Alice)
- Completeness (required fields are present)
- Correctness (constraints are satisfied)

### 5. Interchange Formats

Different systems need different representations:

| Format | Strengths | Weaknesses | Use Case |
|--------|-----------|-----------|----------|
| **JSON** | Human-readable, web-native | No schema enforcement | APIs, web apps |
| **RDF/Turtle** | Semantic web, linked data | Verbose, complex | Semantic web, reasoning |
| **Protocol Buffers** | Compact, fast serialization | Binary, language-dependent | gRPC, internal services |
| **SQL** | Queryable, normalized | Rigid schemas, complex joins | Relational databases |
| **Graph (Neo4j)** | Native relationships, efficient queries | High memory, specialized tools | Knowledge graphs |

## Information Architecture Principles

### Principle 1: Clarity
**Information should be unambiguous.** Avoid:
- Homonyms (words with multiple meanings)
- Implicit relationships (spell out "reports_to" not just "id:1")
- Undefined abbreviations (spell "UUID" once, then reuse)

### Principle 2: Consistency
**Same concept = same representation.** Avoid:
- Spelling variations ("color" vs. "colour")
- Inconsistent type encoding (sometimes string IDs, sometimes UUIDs)
- Mixed naming conventions (camelCase vs. snake_case)

### Principle 3: Completeness
**Information should be sufficient for its purpose.** Avoid:
- Missing required fields (causes crashes)
- Insufficient precision (storing coordinates with 1m error when 1cm required)
- Orphaned data (no way to relate back to context)

### Principle 4: Efficiency
**Information should be organized for intended access patterns.** Consider:
- Query types (lookups, aggregations, traversals)
- Read vs. write frequency
- Scale (10 items vs. 10 billion items)
- Consistency requirements

### Principle 5: Evolution
**Schemas change. Plan for it.** Techniques:
- Versioning (v1, v2, v3 coexist temporarily)
- Extensibility (extra fields can be added)
- Deprecation (graceful removal of old fields)
- Backward compatibility (new code reads old data)

## Example: Mapping Concepts

### Concept: "Person"

**Hierarchical (SQL):**
```sql
CREATE TABLE person (
  id UUID PRIMARY KEY,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  birth_date DATE,
  created_at TIMESTAMP
);
```

**Graph (RDF):**
```turtle
<urn:person:alice> a foaf:Person ;
  foaf:name "Alice Smith" ;
  foaf:givenName "Alice" ;
  foaf:familyName "Smith" ;
  foaf:birthDate "1990-05-15" ;
  dct:created "2026-01-01T00:00:00Z" .
```

**Semi-structured (JSON):**
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "type": "Person",
  "names": {
    "first": "Alice",
    "last": "Smith",
    "full": "Alice Smith"
  },
  "birth_date": "1990-05-15",
  "created_at": "2026-01-01T00:00:00Z",
  "metadata": {
    "source": "manual_entry",
    "confidence": 0.95
  }
}
```

Each representation suits different use cases.

## Design Patterns

### Pattern 1: Hierarchical Classification
Use when: Clear parent-child relationships exist

```
Document Type (hierarchy)
├── Report
│   ├── Financial Report
│   ├── Status Report
│   └── Incident Report
├── Policy
│   ├── Security Policy
│   └── Data Policy
└── Procedure
    ├── Hiring Procedure
    └── Termination Procedure
```

### Pattern 2: Attribute-Based Tagging
Use when: Objects have multiple independent characteristics

```
Document
  id: "doc_123"
  tags: ["financial", "urgent", "2026-Q1", "regulatory"]
  categories: ["report", "external"]
  security_level: "confidential"
```

### Pattern 3: Relationship Networks
Use when: Many-to-many connections exist

```
Person A ──[colleague]──> Person B
  ↓                          ↑
  [works_on]              [reviews]
  ↓                          ↓
Project X ──[depends_on]─> Project Y
```

### Pattern 4: Temporal Versioning
Use when: Information changes over time, history matters

```
Invoice v1 (2026-01-15): amount = $1000
Invoice v2 (2026-01-20): amount = $1050 (correction)
Invoice v3 (2026-02-01): status = paid

Each version links to previous, audit trail preserved
```

### Pattern 5: Hybrid Schemas
Use when: Some parts structured, others flexible

```
{
  "type": "MedicalRecord",
  "patient_id": "uuid_1",           # Rigid
  "structured_data": {
    "birth_date": "1990-01-01",     # Rigid
    "vitals": {
      "hr": 72,
      "bp": "120/80"
    }
  },
  "notes": "Patient reports fatigue",  # Flexible
  "attachments": [...]                # Flexible
}
```

## Recommended Reading Path

1. **Start here:** `docs/architecture.md` — Foundational concepts
2. **Then choose your domain:**
   - Medical? → `docs/schemas/medical.md`
   - Semantic? → `docs/schemas/semantic.md`
   - Temporal? → `docs/schemas/temporal.md`
3. **Learn patterns:** `docs/design_patterns/`
4. **Explore examples:** `implementations/` folder
5. **Compare formats:** `docs/comparison.md`
6. **Plan your design:** Adapt examples for your use case

## Contributing

Areas where contributions are valued:

1. **New Schema Examples** — Add domain-specific implementations
2. **Design Patterns** — Document patterns you've successfully used
3. **Tools** — Extend schema validation, visualization, migration tools
4. **Documentation** — Clarify concepts, add examples, translate to other languages
5. **Benchmarks** — Compare performance across formats
6. **Case Studies** — Document real-world information architecture decisions

**Process:**
1. Fork the repository
2. Create feature branch: `git checkout -b feat/your-feature`
3. Add documentation or code
4. Run tests: `pytest tests/`
5. Push and open pull request

## Related Projects

- **info140** — MERIDIAN (semantic visualization via ring oscillation)
- **info150** — Triage4 (medical decision-support with 14 domain siblings)
- **info20dd** — Claude Code extensibility guide
- **infod10** — Jupyter-based data analysis
- **meta0** — AI-driven code generation with formal verification

## Technical Stack

- **Languages:** Python 3.11+, possibly JavaScript/TypeScript
- **Testing:** pytest, hypothesis
- **Formats:** JSON, RDF/Turtle, Protocol Buffers, SQL
- **Tools:** jsonschema, pySHACL, Protobuf compiler
- **CI/CD:** GitHub Actions
- **License:** AGPL-3.0

## FAQ

**Q: Isn't this just database design?**  
A: Database design is one application. Information architecture is broader—it covers how information is *represented*, *transmitted*, *understood*, and *reasoned about* across any system (not just databases).

**Q: When should I use a hierarchy vs. a graph?**  
A: Hierarchies (trees) are simpler, faster to query, but rigid. Graphs are flexible but require more complex reasoning. Use hierarchy if relationships are truly tree-like. Otherwise, use graphs.

**Q: How do I evolve my schema without breaking existing code?**  
A: Use versioning + deprecation. Keep old schema alongside new. Mark old fields as "deprecated" (readable but discouraged). Transition gradually.

**Q: What's the relationship between information architecture and semantic web?**  
A: Semantic web (RDF, OWL, SPARQL) is *one* approach to information architecture—specifically focused on linked data and machine reasoning. info200 explores broader architectural principles.

**Q: Can I use this for AI training?**  
A: Yes! Well-structured information schemas make excellent training data. Unclear/contradictory schemas confuse AI systems. This repo helps you build schemas that ML systems can understand.

## License

**GNU Affero General Public License v3 (AGPL-3.0)**

- Source code must be shared if deployed as a service
- Modifications must be released to users
- Aligns with open-research philosophy

See `LICENSE` file for complete terms.

## Author & Contact

**Creator:** svend4 (ongoing research)

**GitHub:** https://github.com/svend4/info200  
**Issues:** Report bugs or request features  
**Discussions:** Architectural questions

---

**Last Updated:** December 2026  
**Version:** 1.0  
**Status:** Active Research  

**Core Insight:** *"Information is not data. It's data + structure + meaning + purpose. Good information architecture makes all four work in harmony."*