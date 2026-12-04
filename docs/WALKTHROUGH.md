# See TACPS run

These captures show TACPS running in a lab. The Print Spooler example uses stand-ins for the Windows service and queue files. Workflows can use the same screens through the TACPS script template.

## Find the right script

The catalog is searchable by task or application. Each entry says what the script does and whether it needs administrator access, before anything is started.

![TACPS catalog: a search for "Spooler" with the selected script's description and its administrator requirement](media/catalog.png)

## Preview: see every change before it runs

TACPS reads the machine's current state and lists each step with its target, the state it will set and whether that is a change. Here all three steps will change the machine, and the technician is told that pending print jobs will need to be sent again. Nothing has run yet; the technician confirms or cancels.

![TACPS preview: three steps, each marked "Will change", and a confirmation prompt](media/preview.png)

## Results: verified, not just finished

After the run, TACPS reads the state again. A step is marked *Verified* only when the machine now matches what the step required. All three passed, and no rollback was needed.

![TACPS results: three steps, each verified](media/results.png)

## Evidence: what was checked

Any step opens to its evidence: the state before, the state after and the state required. Here the service went from stopped to running, which is what the step required.

![TACPS evidence view: the service state before and after the restart, compared with the required state](media/evidence.png)

## Tampered scripts are blocked

This script was edited after it was signed. TACPS found that its signature no longer matched and refused to run it. The catalog shows the reason instead of a run button.

![TACPS catalog: execution blocked because the script's Authenticode signature no longer matches](media/signature-blocked.png)

## Restore review: what can be put back

Backups taken during runs can be restored later. Here two backed-up targets can be restored; an older backup without a restore record is shown, and skipped.

![TACPS restore review: two targets that can be restored and one older backup that cannot](media/restore-review.png)

[Back to the overview](../README.md) · [Security model](../SECURITY.md)
