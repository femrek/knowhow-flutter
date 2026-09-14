---
trigger: model_decision
description: "When touching analysis_options.yaml or lint configuration"
---
> **Suggested Antigravity activation:** Model Decision — `when touching analysis_options.yaml or lint configuration`. Set this in the Customizations panel for this rule file.

---

## 14. Standard Analysis Options

Ensure the following `analysis_options.yaml` is strictly maintained. Do not modify these core rules unless necessary for project compilation:

```yaml
include: package:very_good_analysis/analysis_options.yaml

analyzer:
  exclude:
    - build/**
    - android/**
    - ios/**
    - web/**
    - windows/**
    - macos/**
    - linux/**
    - "**/*.g.dart"
    - "**/*.freezed.dart"
    - "**/*.gr.dart"
    - "modules/openapi/**"

linter:
  rules:
    public_member_api_docs: false
    document_ignores: false
```
