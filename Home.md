Welcome to the VCF-91-HCX-Mobility-Group-Builder-Toolkit- wiki!

# VCF 9.1 HCX Mobility Group Builder Toolkit Wiki

Operational and technical reference for `VCF_9_1_HCX_Mobility_Group_Builder_Toolkit_Rev_3.4.2-Completion-and-Policy-Fix.ps1`.

## Contents

- [Operating Model](#operating-model)
- [Architecture and Detailed Workflow](#architecture-and-detailed-workflow)
- [Connection and Discovery](#connection-and-discovery)
- [VM Import](#vm-import)
- [Network Mapping](#network-mapping)
- [Destination and Storage](#destination-and-storage)
- [Scheduler](#scheduler)
- [Save and Create](#save-and-create)
- [Payload Contract](#payload-contract)
- [Evidence and Logging](#evidence-and-logging)
- [Troubleshooting](#troubleshooting)
- [Security and Change Control](#security-and-change-control)

## Operating Model

The toolkit prepares VMware HCX 9.1 Mobility Group drafts in a VMware Cloud Foundation 9 environment. The application discovers current inventory, validates VM and destination selections, builds one payload for each populated Mobility Group, records evidence, and submits drafts to HCX Manager.

The application does not start migrations. An administrator must review each draft in HCX Manager before manually starting migration activity.

The interface follows seven tabs:

1. **VM Import**
2. **Network Mappings**
3. **Destination**
4. **Storage**
5. **Scheduler**
6. **Save and Create**
7. **Logging and Output**

## Architecture and Detailed Workflow

The following diagram uses GitHub-compatible Mermaid sequence syntax. The messages intentionally avoid semicolons because GitHub Mermaid treats a semicolon as a statement separator in a sequence diagram message.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Migration Administrator
    participant App as PowerShell WPF Utility
    participant HCX as HCX Manager 9.1
    participant SrcVC as Source vCenter
    participant DstVC as Destination vCenter
    participant Evidence as Per-Run Evidence

    Note over Admin,Evidence: Phase 1 - Application startup and inventory discovery
    Admin->>App: Launch in PowerShell 7 STA
    App->>App: Validate PowerShell WPF STA and VCF.PowerCLI
    App->>Evidence: Create run folder log transcript and debug artifacts
    Admin->>App: Enter or load connection details
    App->>HCX: Authenticate with HCX REST
    HCX-->>App: Return authorization state
    App->>SrcVC: Connect to source vCenter
    SrcVC-->>App: Return source session
    App->>DstVC: Connect to destination vCenter
    DstVC-->>App: Return destination session
    App->>HCX: Discover site pair direction Service Mesh and migration types
    HCX-->>App: Return current topology and capabilities
    App->>SrcVC: Retrieve source VM inventory
    SrcVC-->>App: Return VMs power state vTPM NICs and placement
    App->>DstVC: Retrieve destination inventory
    DstVC-->>App: Return networks compute storage folders and policies
    App-->>Admin: Display connection states and inventory summary

    Note over Admin,Evidence: Phase 2 - VM import and inventory assessment
    Admin->>App: Import VM CSV
    loop Every imported VM
        App->>SrcVC: Resolve VM name case-insensitively
        alt VM is uniquely discovered
            SrcVC-->>App: Return identity power hardware and placement
            App->>SrcVC: Detect vTPM
            SrcVC-->>App: Return vTPM result
            App->>SrcVC: Read VM NICs and source backing IDs
            SrcVC-->>App: Return adapters networks and MAC addresses
            loop Every VM NIC
                App->>App: Apply per-VM imported or exact-name mapping
            end
        else VM is missing or ambiguous
            App->>App: Preserve row and mark for administrator review
        end
    end
    App->>Evidence: Save VM inventory findings CSV
    App-->>Admin: Display themed VM Import Summary
    Note over Admin,App: Red highlights missing or failed rows
    Note over Admin,App: Powered-off rows are highlighted for review

    Note over Admin,Evidence: Phase 3 - Destination storage and policy configuration
    Admin->>App: Select migration type and destination defaults
    Admin->>App: Select Standard and vTPM storage policies
    Admin->>App: Review compute storage folder disk and NIC mappings
    App->>App: Preserve explicit per-VM overrides
    Admin->>App: Validate Configuration
    alt Configuration validation fails
        App-->>Admin: Display row-level findings
        App->>Evidence: Record validation errors
    else Configuration validation passes
        App-->>Admin: Display Configuration Pass
    end

    Note over Admin,Evidence: Phase 4 - Per-group Scheduler
    Admin->>App: Refresh groups or import Scheduler CSV
    App->>App: Resolve scheduling capability by migration type
    alt HCX vMotion or HCX Assisted vMotion
        App->>App: Disable Transfer schedule fields
        App->>App: Offer Switchover modes
    else RAV or Bulk Migration
        App->>App: Offer Transfer and Switchover controls
    end
    Admin->>App: Select calendar dates and 24-hour times
    Admin->>App: Validate Schedules
    App->>App: Validate chronology and convert to epoch milliseconds
    alt Scheduler validation fails
        App-->>Admin: Display detailed group findings
    else Scheduler validation passes
        App-->>Admin: Display Scheduler Pass
    end

    Note over Admin,Evidence: Phase 5 - Save preview and create drafts
    Admin->>App: Use Current VM List or import saved data
    App->>App: Preserve Scheduler rows and validated epoch values
    Admin->>App: Validate Mobility Groups
    Admin->>App: Preview Payload
    loop Every populated Mobility Group
        App->>SrcVC: Re-read current VM NIC and disk details
        SrcVC-->>App: Return current workload data
        App->>App: Build group defaults and migration intents
        App->>App: Normalize compute and storage identifiers
        App->>App: Validate network placement and collection contracts
        App->>Evidence: Save payload and placement audit
    end
    Admin->>App: Create Mobility Group Drafts in HCX
    App->>HCX: Refresh authentication
    loop Every validated payload
        App->>HCX: Submit one Mobility Group draft
        alt Draft request succeeds
            HCX-->>App: Return Mobility Group and migration IDs
            App->>Evidence: Save request response and success evidence
        else Authorization failure
            HCX-->>App: Return unauthorized response
            App->>HCX: Refresh authentication and retry once
            HCX-->>App: Return final request result
        else Other HCX failure
            HCX-->>App: Return error response
            App->>Evidence: Save sanitized failure evidence
        end
    end
    App-->>Admin: Display themed draft creation summary
    Admin->>HCX: Review every draft before manual execution

    Note over Admin,Evidence: Phase 6 - Application shutdown
    Admin->>App: Close application
    App->>SrcVC: Disconnect source vCenter session
    App->>DstVC: Disconnect destination vCenter session
    App->>HCX: Clear HCX authorization state
    App->>App: Clear password controls and in-memory credentials
    App->>Evidence: Stop transcript and finalize run evidence
```

## Connection and Discovery

The Prerequisites panel reports the PowerShell version, STA mode, VCF.PowerCLI availability, HCX API state, source vCenter state, and destination vCenter state.

After connection, the toolkit retrieves:

- Source VM inventory
- Source VM power state and vTPM status
- Destination networks
- Destination compute objects
- Datastores and datastore clusters
- VM folders
- Storage policies
- HCX topology and migration direction
- Eligible Service Mesh inventory
- HCX-supported migration types

Connection profiles do not contain passwords. Password values remain in memory only while the application is open and are cleared during shutdown.

## VM Import

### VM CSV

```csv
VMName,MobilityGroupNumber
appserver01,1
secureapp01,2
```

`VMName` is required. `MobilityGroupNumber` is optional. VM matching is case-insensitive.

### Inventory outcomes

- **Discovered and PoweredOn:** Normal row styling
- **PoweredOff:** Highlighted for administrator review
- **NotFound:** Highlighted red
- **Ambiguous:** Highlighted red
- **vTPM detection failure:** Highlighted red and blocked while included

The administrator can clear **Include** or remove an affected row before validation.

### vTPM detection

The toolkit uses `Get-VTpm` when available and VM hardware inspection as a fallback. A failed or unknown result is not converted to no-vTPM.

## Network Mapping

Mapping precedence is:

1. Per-VM override
2. Imported network-mapping CSV
3. Automatic exact-name match
4. Unresolved

### Network mapping CSV

```csv
SourceNetworkName,DestinationNetworkName
Legacy-App-Network,New-App-Network
Legacy-Database-Network,New-Database-Network
```

The importer rejects missing values, duplicate source entries, conflicting destinations, unresolved destination names, and ambiguous destination matches.

## Destination and Storage

### Migration types

The migration-type list is populated from HCX and normalizes the following values when available:

- Replication-assisted vMotion
- HCX vMotion
- HCX Assisted vMotion (Direct)
- Bulk Migration
- Cold Migration
- OS Assisted Migration

### Storage policy behavior

- VMs without vTPM use the Standard policy unless overridden.
- VMs with vTPM use the vTPM policy unless overridden.
- Per-VM policy selections take precedence over global defaults.
- Inventory refresh restores existing choices by case-insensitive policy name.
- The initial Standard policy fallback is **Datastore Default Storage Policy**.
- The initial vTPM policy remains unselected until explicitly selected or restored.

### Disk formats

- Same format as source
- Thin Provision
- Thick Provision Lazy Zeroed
- Thick Provision Eager Zeroed

## Scheduler

The Scheduler operates independently for each Mobility Group.

### HCX vMotion and HCX Assisted vMotion

Transfer scheduling is not applicable. Available Switchover modes are:

- Start After Transfer
- Set Switchover Schedule
- Defer Switchover

### Replication-assisted vMotion and Bulk Migration

Transfer and Switchover schedules can be configured independently.

### Scheduler CSV

```csv
MobilityGroupNumber,TransferMode,TransferStartDate,TransferStartTime,TransferExpiryDate,TransferExpiryTime,SwitchoverMode,SwitchoverStartDate,SwitchoverStartTime,SwitchoverEndDate,SwitchoverEndTime
1,Not Applicable,,,,,Set Switchover Schedule,2026-09-20,21:00,2026-09-21,01:00
2,Set Transfer Schedule,2026-09-20,18:00,2026-09-21,06:00,Set Switchover Schedule,2026-09-21,21:00,2026-09-22,01:00
```

Accepted dates are `yyyy-MM-dd`, `M/d/yyyy`, and `MM/dd/yyyy`. Times use 24-hour `HH:mm` format. Unsupported Transfer fields are ignored when the selected migration type does not support Transfer scheduling.

Validated dates, times, epoch values, and validation status are preserved when the Save and Create working set is synchronized.

## Save and Create

Recommended sequence:

1. Select **Use Current VM List** or **Import Saved Data**.
2. Set the Base Group Name and starting suffix.
3. Validate Configuration.
4. Validate Mobility Groups.
5. Preview Payload.
6. Review generated payload and audit evidence.
7. Select **Create Mobility Group Drafts in HCX**.
8. Review each draft in HCX Manager.

Draft creation submits one group at a time. A failure stops later submissions while preserving previously generated evidence.

## Payload Contract

Each payload includes source and destination endpoints, migration type, Service Mesh, Transfer parameters, Switchover parameters, placement, storage, policy, group network mappings, and per-VM migration intents.

The toolkit verifies:

- `transferProfile` is a JSON array.
- `switchoverProfile` is a JSON array.
- Compute and storage IDs use HCX-compatible forms.
- Group mappings and per-VM NIC mappings are consistent.
- Every populated group contains included VMs.

### Identifier normalization

```text
ClusterComputeResource-domain-c9 -> domain-c9
HostSystem-host-123               -> host-123
Datastore-datastore-1020          -> datastore-1020
StoragePod-group-p45              -> group-p45
```

## Evidence and Logging

Each launch creates a timestamped run directory:

```text
HCX91-MobilityCSV-Run-YYYYMMDD-HHMMSS\
├── HCX91-MobilityCSV-*.log
├── HCX91-PowerShell-Transcript-*.log
├── HCX91-VM-Import-Inventory-Findings-*.csv
├── HCX91-Host-StoragePod-Audit-*.json
├── HCX91-<Group>-Payload.json
├── HCX91-<Group>-Request.json
├── HCX91-<Group>-Response.json
└── Debug-Artifacts\
    ├── REST-REQUEST-*.json
    ├── REST-RESPONSE-*.json
    └── EXCEPTION-*.json
```

Authorization headers and secrets are redacted from intended diagnostic artifacts.

## Troubleshooting

### Mermaid reports a parse error near a Note

Avoid semicolons inside Mermaid sequence diagram messages. GitHub Mermaid can interpret a semicolon as the end of the current statement.

Use two notes:

```mermaid
sequenceDiagram
    actor Admin
    participant App
    Note over Admin,App: Red highlights missing or failed rows
    Note over Admin,App: Powered-off rows are highlighted for review
```

Do not use this form:

```text
Note over Admin,App: Red highlights missing rows; powered-off rows are highlighted
```

### Mermaid source appears below a failed diagram

GitHub displays the Mermaid source when rendering fails. Correcting the Mermaid parser error removes both the red error panel and the source-code fallback display.

### Scheduler CSV date is rejected

A value such as `920/2026` is invalid. Use `9/20/2026` or `2026-09-20`.

### HCX rejects transferProfile

`transferProfile` must remain an array, even when only one option is included:

```json
"transferProfile": [
  {
    "option": "removeISOs",
    "value": true
  }
]
```

### Storage policy changes after reconnect

The current revision restores an existing selection by name and uses **Datastore Default Storage Policy** as the initial Standard policy fallback.

### VM is missing or powered off

Review the highlighted VM row. Clear **Include** or remove the row when the workload should not be included.

## Security and Change Control

- Use an approved administrative workstation.
- Restrict write access to scripts and evidence.
- Never commit passwords or live authorization headers.
- Treat VM names, endpoints, inventory IDs, payloads, and logs as sensitive operational data.
- Validate changes in a nonproduction environment.
- Retain a known-good prior revision for rollback.
- Review every draft before manually starting migration activity.
- Follow approved change, rollback, stakeholder, and application-validation procedures.

## Release Notes

### Rev 3.4.2

- Corrected the themed completion summary to use the active payload collection.
- Added an explicit all-drafts-created success log before showing the completion dialog.
- Corrected initial Standard and vTPM policy selection behavior.

### Rev 3.4.1

- Corrected themed-dialog PowerShell parsing.

### Rev 3.4

- Added themed connection-ready and draft-creation dialogs.
- Added deterministic storage-policy restoration.

### Rev 3.3.2

- Enforced array serialization for Transfer and Switchover profiles.
- Added pre-submission payload collection validation.

### Rev 3.3

- Preserved Scheduler state through Save and Create.
- Suppressed Scheduler refresh during payload naming.
- Moved Scheduler validation to the upper action area.
