# TACPS security model

TACPS runs organization-approved PowerShell on a Windows endpoint. The organization controls the scripts, approved signers, and Windows accounts. This page describes the 0.6.1 alpha's credential, execution, and logging paths.

## Execution identity

Script metadata declares user or administrator context. A user-context run uses the Windows identity and privileges of the console process, including any privileges the process already has. For an administrator script requested from an unelevated console, Windows UAC starts a separate elevated TACPS process. That process checks the run request and independently validates a protected copy of the script before running it. A console unlock verifies authorization for the session. Windows grants the elevated process its actual privileges.

## Credential handoff

| Prompt | Where the credential goes |
| --- | --- |
| **TACPS sign-in or administrative unlock** | TACPS submits the entered credential to Windows for validation. Administrative unlock checks local Administrators membership. The code holds the password in a `SecureString`, clears the temporary Windows API buffer, and closes the validation token after the check. |
| **Windows UAC** | Windows collects any elevation credentials in its own prompt and starts the elevated process. The console sends the run request over a local named pipe. The elevated process checks the sending process identity. |
| **A script calls `Get-Credential`** | The process hosting the script opens Windows Credential UI. It clears the temporary native buffers and returns a PowerShell `PSCredential` with a `SecureString` password to the requesting script. Plaintext stays on the script host side of the console-to-broker connection. |
| **A workflow requests a PIN** | TACPS sends the PIN to the script host as AES-GCM ciphertext using a fresh ECDH key exchange for that prompt. The receiving side opens it into a `SecureString`. |

The organization trusts its approved scripts with any credentials those scripts request. Script authors are responsible for how they use the credentials and for keeping secrets out of script files, arguments, and output.

## Package and script integrity

TACPS Signer exports a signed executable with a signed package manifest and an approved signer list. The package can carry scripts beside the executable or embed them inside it. With enforcement active, TACPS checks both the script's Authenticode signature and whether the signer is approved by the package policy. The code holds the checked script against modification during use. The [lab capture](docs/WALKTHROUGH.md#tampered-scripts-are-blocked) shows a script blocked after its contents changed.

Protect the signing keys and review what goes into each package. Signing establishes provenance and integrity. Script approval still belongs to the organization deploying it.

## Logs and run records

TACPS records startup, security, and script run events locally. The bundled documentation lists `%ProgramData%\TAC\TACPS\Logs` as the log directory. A run record can include the endpoint, technician identity, execution account, ticket reference, script hash, signer information, and outcome when available. Diagnostic log detail depends on the logging configuration. TACPS masks recognized secret patterns and uses a hash chain to check the continuity of retained logs. Protect the log directory and collect records into separately controlled storage when independent retention is required.

## Reporting a vulnerability

Use the private contact in your evaluation invitation. If you need a contact, open a GitHub issue asking for one and share the report through the private channel. Include the build, the workflow, and what you observed. Redact credentials, hostnames, and company data.
