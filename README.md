# Tornveil · Organic Design

**Public taxonomy preview · In development**

Organic forms, botanical composition and decorative textile studies. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart TD
  subgraph BlackCanvas[" "]
  P["Tornveil · Organic Design"]
  P --> F0["Organic Studies"]
  P --> F1["Ornamental Composition"]
  P --> F2["Figurative Organics"]
  P --> F3["Pattern & Textile Engine"]
  P --> F4["Decorative Mockups"]
  F0 --> V1["Botanical Anatomy"]
  F0 --> V2["Flowers"]
  classDef default fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef project fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef capability fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef department fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef tool fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef process fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef result fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef system fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  linkStyle default stroke:#C1FF29,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
%%{init: {"themeCSS":""}}%%
flowchart LR
  subgraph BlackCanvas[" "]
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
  classDef default fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef hub fill:transparent,stroke:#FFFFFF,color:#FFFFFF,stroke-width:2px;
  classDef agent fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef project fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef capability fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef department fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef tool fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef process fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef result fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  classDef system fill:transparent,stroke:#C1FF29,color:#C1FF29,stroke-width:2px;
  linkStyle default stroke:#C1FF29,stroke-width:2px;
  end
  style BlackCanvas fill:#000000,stroke:#000000,filter:none;
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Growth direction, organic rhythm, weave and over-under relationships.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.

## Graph color convention

Project accent: `#C1FF29`. Graph nodes use a neutral dark surface, with the project accent on outlines, labels and arrows. Arrow labels and direction carry the relationship meaning. White is reserved for exceptional critical highlights; it is not a project color.
