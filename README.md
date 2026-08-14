# pdn-agent

`pdn-agent` is an early prototype for optimizing Power Delivery Network (PDN) construction in physical design flows.

The first goal is to build a small repeatable loop:

```text
PDN parameters
-> generate Tcl
-> run EDA tool flow
-> collect reports
-> score results
-> choose better parametersgit config user.name
git config user.email