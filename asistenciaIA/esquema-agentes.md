# Esquema de agentes vigente

**Vigente desde 2026-12-03 (semana 4)** · Versiones y cambios: [.opencode/MANIFIESTO.md](../.opencode/MANIFIESTO.md) y [.opencode/CHANGELOG.md](../.opencode/CHANGELOG.md)

```mermaid
flowchart TD
    P["Persona"] -->|"/pendiente /paso /comprobar /validar"| G["Agente guia<br/>(solo lectura)"]
    P -->|"/documentar /documentar-agente"| D["Agente documentador<br/>(escribe con confirmación)"]
    P -->|"/auditar"| A["Agente auditoria<br/>(solo la bitácora)"]
    G -->|"carga"| S["Skills: diagnóstico, pasos de H1,<br/>diseño, entrega, comprobar y validar"]
    D -->|"usa"| S
    D -->|"con permiso"| F["docs/, README.md"]
    A -->|"escribe"| B["asistenciaIA/bitacora.md"]
    G -.->|"nunca escribe"| F
```

**Cómo leerlo:** la persona habla con uno de los tres agentes. `guia` solo lee y acompaña; `documentador` escribe la documentación con confirmación; `auditoria` escribe solo la bitácora. La línea de puntos indica lo que `guia` no puede hacer. La lista de piezas y sus versiones está en el manifiesto.
