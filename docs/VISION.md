# How TACPS works

TACPS provides a reusable interface for the PowerShell scripts an organization supplies. A script describes its task and any checks it defines. The console provides the catalog, the screens technicians use to run the script, and the views they use to review the result.

## A run, stage by stage

A workflow that declares preflight checks and planned changes can move through **Select → Preflight → Preview → Execute → Results.**

1. **Select.** The catalog lists the scripts in the pack, grouped by application and task. Each shows its purpose and required access. With enforcement active, TACPS blocks scripts that fail signature checks.
2. **Preflight.** TACPS shows the checks the workflow declares. A failed check configured as blocking stops the run.
3. **Preview.** For each step the script declares, TACPS reads the current state of its target and shows what will change. Steps already in the required state are marked and skipped. The technician confirms or cancels.
4. **Execute.** Steps run in order with live progress. Steps that declare a backup are backed up just before they change anything. If a step fails or the technician cancels, completed steps with a rollback are undone.
5. **Results.** TACPS reads each target again and compares it with the required state. *Verified* means the machine matches; finishing without an error is not enough. Each step opens to its evidence, timeline and raw log.

## Records and restore

Local run records can include the script, ticket, and step results. The restore review shows the backed-up targets available for restore. See [what TACPS records](../SECURITY.md#logs-and-run-records).

## Command-line runs

The command-line runner selects one script and can associate a ticket number with the run. TACPS applies the relevant signature, authorization, and execution-context checks. The exit code reports `0` for a successful run, `1` for a failed, refused, or cancelled run, and `2` for invalid input.

## Signed packs

TACPS and its scripts are signed together into a pack, in one of two layouts: the executable with a `Scripts` folder beside it, or a single executable with the scripts sealed inside. Either way the trust policy travels inside the signed executable. See the [security model](../SECURITY.md).

[Back to the overview](../README.md)
