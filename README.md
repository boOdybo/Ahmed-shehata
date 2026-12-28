# PCB CNC Milling Machine — Arabic Project Presentation

**Graduation-project presentation · separate static version**

An interactive presentation describing a PCB CNC milling-machine concept. It documents a project design rather than a verified production machine.

## 01 · Presentation structure

This diagram maps the documented design presentation, not actual machine-control logic or evidence of a built machine.

```mermaid
flowchart LR
    S0["PCB milling problem"]:::input
    S1["Project concept"]:::logic
    S2["CNC design explanation"]:::logic
    S3["Illustrated slide assets"]:::data
    S4["Interactive project<br/>presentation"]:::output
    S0 --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
    classDef input fill:#123E43,stroke:#2DD4BF,color:#E6FFFB,stroke-width:2px
    classDef logic fill:#173C62,stroke:#60A5FA,color:#EFF6FF,stroke-width:2px
    classDef data fill:#553E20,stroke:#F59E0B,color:#FFF7DB,stroke-width:2px
    classDef output fill:#184A36,stroke:#4ADE80,color:#ECFDF5,stroke-width:2px
    classDef guard fill:#334155,stroke:#94A3B8,color:#F1F5F9,stroke-width:2px
```

**Color key:** Teal = input · Blue = processing / learning · Amber = reference / storage · Green = output · Slate = review / constraints

## 02 · Presentation coverage

- Arabic visual presentation of the CNC/PCB project.
- Static slide navigation and adjacent slide-media assets.
- Separate version from the React-based presentation repository.

## 03 · View the existing presentation

[Open the published site](https://boodybo.github.io/Ahmed-shehata/) or open [`index.html`](index.html) locally in a modern browser. Keep the adjacent asset structure intact.

## 04 · Project scope and attribution

Retain team attribution and review the existing media rights. A presentation does not establish fabrication, measured accuracy or industrial deployment. Do not claim sole authorship of the machine.
