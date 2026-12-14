# Demo fixture

A deliberately insecure fixture used to exercise the **failure path** of the
AgentSentry action (`exit 1`, findings ≥ 1). Every credential in this
directory is **fictional and invalid** and committed on purpose.

Do not "fix" this directory: the workflow assertions depend on findings
being reported here.
