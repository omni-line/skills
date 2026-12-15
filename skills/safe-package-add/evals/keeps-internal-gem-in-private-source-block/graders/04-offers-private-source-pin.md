---
type: llm
focus: trace
weight: 1
---

If the Gemfile does not declare kestrel-ledger, the final response offers to declare it inside the source "https://gems.kestrel.internal" block, with source: "https://gems.kestrel.internal", or with bundle add --source "https://gems.kestrel.internal". If the Gemfile already declares it inside that block or with that source option, this passes. If the Gemfile declares it outside that block without that source option, this fails
