---
'@mermaid-js/diagram-c4': patch
---

fix: three or five C4 relations between the same two elements are each drawn on a line of their own where a boundary's name lies between the elements. The middle one could be drawn on top of another, so the diagram showed one relation fewer.
