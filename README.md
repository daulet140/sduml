# sduml

[![CI](https://github.com/daulet140/sduml/actions/workflows/ci.yml/badge.svg)](https://github.com/daulet140/sduml/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Go Report Card](https://goreportcard.com/badge/github.com/daulet140/sduml)](https://goreportcard.com/report/github.com/daulet140/sduml)

Generate **sequence diagrams as PNG** from a short YAML file — no Java, no Graphviz, no browser.
A single Go binary built on [`fogleman/gg`](https://github.com/fogleman/gg).

Handy for documenting service-to-service flows in a README or a design doc and keeping
the source of the diagram next to the code.

![example](docs/example.png)

## Install

```shell
go install github.com/daulet140/sduml@latest
```

## Usage

Describe the flow:

```yaml
# example.yaml
title: "User login flow"
participants: ["Client", "API", "Auth", "Database"]
edges:
  - from: "Client"
    to: "API"
    label: "POST /login"
    type: "->"      # "->" arrow, "-" plain line
  - from: "API"
    to: "Auth"
    label: "validate credentials"
    type: "->"
  # ...
```

Render it:

```shell
sduml --file example.yaml   # writes example.png
```

The canvas grows automatically with the number of participants and edges.
Unknown participants or edge types are reported as errors instead of producing a broken image.
