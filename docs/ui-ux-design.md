# Ui Ux Design · Inventory & Warehouse Management

## Primary surfaces

Display reserved, available and physical counts with labels. Scan receiving lines on mobile and make quantity exceptions visible. Adjustments require a reason and operator identity.

![Warehouse movement design concept](../assets/wireframes/workflow.png)

| State | Required interaction |
| --- | --- |
| Empty | Explain what the operator must create or select first. |
| Loading | Keep headings and labels visible and indicate the pending operation. |
| Validation error | Preserve the draft and attach a message to the relevant field. |
| Conflict | Show the current state and an explicit reload or review action. |
| Completion | Show the durable reference and the next authorized action. |

Use compact tables on wide screens, labeled cards on narrow screens, visible focus and headings in a navigable order. Provide a search or filter where operators may have many records. Require confirmation for irreversible business actions with a preview of their effects.
