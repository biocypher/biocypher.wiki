Let's use mermaid diagrams if possible; only if not possible with mermaid, we go
to .drawio.svg files.

Example:


```mermaid
sequenceDiagram
    participant User/Primary Agent
    participant VectorDatabaseAgent
    participant Vector Database
    participant Documents

    Documents ->> Vector Database: embed text fragments
    User/Primary Agent ->> VectorDatabaseAgent: question
    VectorDatabaseAgent ->> VectorDatabaseAgent: generate artificial answer (optional)
    VectorDatabaseAgent ->> VectorDatabaseAgent: embed question or artificial answer
    VectorDatabaseAgent ->> Vector Database: submit search query embedding
    Vector Database ->> VectorDatabaseAgent: return most similar embedded fragments
    VectorDatabaseAgent ->> VectorDatabaseAgent: summarise (optional)
    VectorDatabaseAgent ->> User/Primary Agent: return results
```

If not possible, we link to a .drawio.svg file (in this case, in
`diagrams/write_mode.drawio.svg`):

![Write mode architecture](./diagrams/write_mode.drawio.svg)