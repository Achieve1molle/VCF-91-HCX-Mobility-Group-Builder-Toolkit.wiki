Welcome to the VCF-91-HCX-Mobility-Group-Builder-Toolkit- wiki!

# VCF 9.1 HCX Mobility Group Builder Toolkit Rev 2.2 Wiki

Detailed operator and technical reference for `VCF_9_1_HCX_Mobility_Group_Builder_Toolkit_Rev_2.2.ps1`.

## Rev 2.2 Feature Summary

- **Automatic vTPM detection:** Source vCenter is authoritative; no vTPM input column is required.
- **vTPM-aware storage policy:** Separate standard and vTPM policies, effective per-VM visibility, and protected overrides.
- **Password resiliency:** Credentials remain available while the application is open and are purged on close.
- **Optional network-mapping CSV:** Validated source-to-destination mappings can be loaded before or after VM import.
- **Mapping precedence:** Per-VM Override, Imported Mapping, Automatic Exact Match, then Unresolved.
- **Detailed import reporting:** Scrollable, virtualized, color-coded findings for large VM batches.
- **Same format as source:** Default disk behavior in Phase I, CSV handoff, and Phase II.
- **Expanded Phase II storage controls:** Optional global changes plus per-VM datastore, policy, and disk overrides.
- **Improved Phase II navigation:** Collapsed optional settings, expanded grid, independent scrollbars, virtualization, and frozen identifiers.
- **Run-folder organization:** Logs, transcripts, debug data, payloads, requests, responses, and placement audits remain grouped by execution.
- **HCX authentication resiliency:** Refresh before submission and one retry after authorization failure.


## Detailed Architecture and Wire Workflow

This wire-style sequence presents the interacting systems as lifelines and documents request, response, optional, alternate, loop, validation, retry, and shutdown paths from application launch through HCX draft review.

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Migration Operator
    participant Toolkit as Automation Host / Rev 2.2 Toolkit
    participant HCX as Source HCX Manager 9.1
    participant SrcVC as Source vCenter
    participant DstVC as Destination vCenter
    participant Repo as Per-Run Evidence Repository

    rect rgb(245, 242, 255)
        Note over Operator,Repo: Application startup, prerequisite validation, and secure connection
        Operator->>Toolkit: Launch PowerShell 7 WPF application in STA mode
        Toolkit->>Toolkit: Validate PowerShell, STA, WPF, and VCF.PowerCLI
        Toolkit->>Repo: Create timestamped run folder, log, transcript, and Debug-Artifacts
        Operator->>Toolkit: Enter or load HCX and vCenter connection details
        Note over Operator,Toolkit: Passwords remain only while the application is open and are purged on close
        Toolkit->>HCX: Authenticate through HCX REST
        HCX-->>Toolkit: Authenticated session and authorization state
        Toolkit->>SrcVC: Connect to source vCenter
        SrcVC-->>Toolkit: Source vCenter session
        Toolkit->>DstVC: Connect to destination vCenter
        DstVC-->>Toolkit: Destination vCenter session
        Toolkit->>HCX: Discover topology, site pair, direction, and Service Mesh
        HCX-->>Toolkit: Current-session migration topology
        Toolkit->>SrcVC: Retrieve VM inventory and source placement
        SrcVC-->>Toolkit: VMs, power state, compute, folders, datastores, and hardware
        Toolkit->>DstVC: Retrieve destination placement and policy inventory
        DstVC-->>Toolkit: Hosts, clusters, datastores, StoragePods, folders, networks, and SPBM policies
    end

    rect rgb(237, 245, 255)
        Note over Operator,Repo: Phase I - Prepare and validate Mobility Group input
        opt Source and destination network names differ
            Operator->>Toolkit: Import optional network-mapping CSV
            Toolkit->>DstVC: Resolve each destination network name against live inventory
            DstVC-->>Toolkit: Destination name, ID, and entity type
            alt Mapping CSV is valid
                Toolkit->>Toolkit: Activate case-insensitive source-to-destination mapping table
                Toolkit-->>Operator: Report imported and applied mapping counts
            else Missing, duplicate, conflicting, unresolved, or ambiguous mapping
                Toolkit-->>Operator: Reject mapping CSV and preserve prior active mapping table
                Toolkit->>Repo: Log line-level mapping validation details
            end
        end

        Operator->>Toolkit: Import VM CSV with VMName and optional MobilityGroupNumber
        loop Every imported VM
            Toolkit->>SrcVC: Resolve VM name case-insensitively
            alt VM is uniquely discovered
                SrcVC-->>Toolkit: VM identity, power state, source placement, and hardware
                Toolkit->>SrcVC: Detect vTPM with Get-VTpm
                alt Get-VTpm is available and succeeds
                    SrcVC-->>Toolkit: vTPM present or absent
                else Cmdlet unavailable
                    Toolkit->>SrcVC: Inspect VM hardware devices for virtual TPM
                    SrcVC-->>Toolkit: vTPM present or absent
                else Detection fails
                    SrcVC-->>Toolkit: Detection error
                    Toolkit->>Repo: Record fail-closed vTPM diagnostic
                end
                Toolkit->>SrcVC: Discover all VM network adapters and source backing IDs
                SrcVC-->>Toolkit: Adapter, source network, backing identifier, MAC address
                loop Every VM NIC
                    alt Per-VM override already exists
                        Toolkit->>Toolkit: Preserve per-VM destination selection
                    else Imported mapping matches source name
                        Toolkit->>Toolkit: Apply imported destination name and authoritative ID
                    else Exact destination name exists
                        Toolkit->>Toolkit: Apply automatic exact-name match
                    else No valid match
                        Toolkit->>Toolkit: Mark NIC mapping unresolved
                    end
                end
            else VM is missing or ambiguous
                SrcVC-->>Toolkit: No unique inventory object
                Toolkit->>Toolkit: Preserve row for operator review
            end
        end

        Toolkit-->>Operator: Display detailed scrollable VM Import Summary
        Note over Operator,Toolkit: Red indicates missing, ambiguous, or failed vTPM detection. Gold indicates powered off.
        Operator->>Toolkit: Select destination site, compute, datastore, folder, and migration type
        Operator->>Toolkit: Select standard policy and vTPM policy
        Operator->>Toolkit: Select disk format, default Same format as source
        Toolkit->>Toolkit: Apply standard policy to non-vTPM VMs
        Toolkit->>Toolkit: Apply vTPM policy to detected vTPM VMs
        Operator->>Toolkit: Review or set per-VM placement, policy, disk, group, and NIC overrides
        Operator->>Toolkit: Validate Phase I
        loop Every included VM
            Toolkit->>Toolkit: Validate VM state, vTPM result, group, placement, policy, disk, and every NIC
        end
        alt Any Phase I validation issue
            Toolkit-->>Operator: Block CSV creation and display row-level errors
            Toolkit->>Repo: Record validation failures
        else All included VMs pass
            Operator->>Toolkit: Create Mobility Group CSV
            Toolkit->>Repo: Write authoritative Phase I CSV with vTPM, policy, disk, and mapping provenance
            Toolkit-->>Operator: Report Phase I CSV location
        end
    end

    rect rgb(239, 255, 242)
        Note over Operator,Repo: Phase II - Restore, optionally revise, preview, and save drafts
        Operator->>Toolkit: Import approved Phase I CSV
        Toolkit->>DstVC: Refresh destination compute, storage, policy, and network inventory
        DstVC-->>Toolkit: Current destination inventory
        Toolkit->>HCX: Refresh destination network and topology context
        HCX-->>Toolkit: Current sites, Service Mesh, and available network metadata
        Toolkit->>Toolkit: Restore VM groups, placement, vTPM, policy, disk, and per-NIC mappings
        Toolkit-->>Operator: Display expanded scrollable VM grid with frozen identifying columns

        opt Approved destination changes are required after Phase I
            Operator->>Toolkit: Expand optional Destination Settings
            Operator->>Toolkit: Update compute, storage, standard policy, vTPM policy, or disk format
            Operator->>Toolkit: Apply destination defaults to applicable non-overridden rows
            Operator->>Toolkit: Set Phase II per-VM storage, policy, or disk overrides
        end

        Operator->>Toolkit: Set base group name, group count, migration, and switchover options
        Operator->>Toolkit: Validate Phase II
        Toolkit->>Toolkit: Verify topology, populated groups, included VMs, storage, policy, and network IDs
        alt Phase II validation fails
            Toolkit-->>Operator: Block Preview and Save and report failures
        else Phase II validation passes
            Operator->>Toolkit: Preview all selected Mobility Group payloads
            loop Group 1 through selected group count
                Toolkit->>Toolkit: Capture original Include state and select current group members
                Toolkit->>SrcVC: Re-read authoritative VM, NIC, backing, and disk details
                SrcVC-->>Toolkit: Current source workload details
                Toolkit->>Toolkit: Build group defaults and per-VM migration intents
                Toolkit->>Toolkit: Normalize host, cluster, datastore, and StoragePod IDs
                Toolkit->>Repo: Write payload JSON and placement audit JSON
            end
            Toolkit->>Toolkit: Restore original Include state
            Toolkit-->>Operator: Report preview success for every selected group
        end

        Operator->>Toolkit: Select Save Draft to HCX
        Toolkit->>HCX: Refresh authentication before submission
        HCX-->>Toolkit: Current authorization state
        Toolkit-->>Operator: Display complete draft summary and request confirmation
        loop Every successfully built Mobility Group
            Toolkit->>HCX: Submit one Mobility Group draft payload
            alt Draft request succeeds
                HCX-->>Toolkit: Draft creation result
                Toolkit->>Repo: Write request, response, and success log
            else Authorization failure
                HCX-->>Toolkit: Unauthorized or forbidden response
                Toolkit->>HCX: Refresh authentication and retry once
                HCX-->>Toolkit: Final draft creation result
                Toolkit->>Repo: Write retry evidence and final result
            else Other HCX failure
                HCX-->>Toolkit: Error response
                Toolkit->>Repo: Write sanitized request, response, and failure details
            end
        end
        Toolkit-->>Operator: Display created-draft summary and active run-folder location
        Operator->>HCX: Review each draft before starting migration activity
    end

    rect rgb(255, 248, 235)
        Note over Operator,Repo: Application shutdown
        Operator->>Toolkit: Close application
        Toolkit->>SrcVC: Disconnect source vCenter session
        Toolkit->>DstVC: Disconnect destination vCenter session
        Toolkit->>HCX: Clear HCX session and authorization headers
        Toolkit->>Toolkit: Clear password controls and in-memory credential state
        Toolkit->>Repo: Stop transcript and finalize run evidence
    end
```

Standalone source: `VCF_9_1_HCX_Mobility_Group_Builder_Toolkit_Rev_2.2_Wiki_Wire_Workflow.mmd`.

## Architecture Contracts

### Automation host

Runs the PowerShell 7 WPF interface, validates prerequisites, coordinates HCX and vCenter requests, constructs payloads, and organizes per-run evidence.

### Source HCX Manager

Provides the authenticated REST session, topology, direction, site-pair, Service Mesh context, relevant network information, and Mobility Group draft submission.

### Source vCenter

Provides case-insensitive VM resolution, power state, vTPM and hardware inventory, NICs, backing IDs, compute, folder, storage, CPU, memory, and disk information.

### Destination vCenter

Provides hosts, clusters, datastores, StoragePods, folders, networks, and SPBM storage policies.

### Evidence repository

The active timestamped run folder receives operational, diagnostic, payload, request, response, and placement-audit evidence.

## Phase I Operator Runbook

### Connect and discover

Launch the final Rev 2.2 script in an interactive PowerShell 7 STA session. Enter HCX and both vCenter credentials, connect, and confirm topology, direction, Service Mesh, and destination inventory.

### Optional mapping CSV

Use `SourceNetworkName,DestinationNetworkName`. Source-name comparison is case-insensitive. Destination names must resolve uniquely against current inventory. Duplicate, conflicting, missing, unresolved, and ambiguous records are rejected before replacing the active mapping table.

### Import VMs

Use `VMName` or `Name`; `MobilityGroupNumber` is optional. The toolkit preserves missing and powered-off rows for review and displays a detailed scrollable summary.

### Automatic vTPM

Live source-vCenter inventory is authoritative. Detection uses `Get-VTpm`, then VM hardware inspection. Detection failure is fail-closed.

### Global and per-VM settings

Set destination site, compute, datastore or datastore cluster, standard policy, folder, migration type, vTPM policy, and disk format. Disk format defaults to Same format as source. Per-VM policy selections become protected overrides.

### Network precedence

```text
Per-VM Override
Imported Mapping
Automatic Exact Match
Unresolved
```

### Validate and export

Validation covers VM identity and state, vTPM result, group allocation, placement, effective policy, disk format, and every NIC. CSV creation is blocked until all included rows pass.

## Phase I CSV Contract

Principal fields include VM identity, power state, source placement, destination placement, Mobility Group number, automatic vTPM result and source, effective policy and assignment, disk format and source, validation state, mapping-file path, and `DestinationNetworkMappingsJson`.

The mapping JSON preserves adapter, source network name and ID, destination network name, ID and type, match status, match detail, and mapping source.

## Phase II Operator Runbook

### Restore

Import the approved Phase I CSV. Phase II restores group, placement, vTPM, policy, disk, and network values.

### Optional destination changes

Destination Settings are collapsed by default. Expand the section only for approved changes to compute, storage, standard policy, vTPM policy, or disk format.

### VM grid

The grid supports multiple visible rows, vertical and horizontal scrolling, row virtualization, frozen identifying columns, and per-VM storage, policy, and disk overrides.

### Validate and preview

Phase II verifies current topology, populated groups, source and destination context, included workload count, destination storage, effective policy, and network IDs. Preview builds all groups locally and restores the original Include state after iteration.

### Submit

Before submission, authentication is refreshed. Authorization failure triggers one refresh and retry. Drafts are submitted sequentially only after all selected local payloads build successfully.

## Placement Contracts

```text
Compute:
  host       host-<integer>
  cluster    domain-c<integer>

Storage:
  datastore  datastore-<integer>
  storagepod group-p<integer>
```

A standard VM can inherit group-default storage. Detected vTPM workloads and explicit per-VM policy exceptions can carry per-VM storage objects.

## Disk Format Contract

Available values are Same format as source, Thin Provision, Thick Provision Lazy Zeroed, and Thick Provision Eager Zeroed. Precedence is Phase II per-VM override, Phase I exported value, then Same format as source fallback.

## Logging and Audit Contract

Run folder pattern: `HCX91-MobilityCSV-Run-YYYYMMDD-HHMMSS`.

Expected evidence can include:

- Main operational log.
- PowerShell transcript.
- Debug-Artifacts.
- Per-group payload JSON.
- HCX request and response JSON.
- Host and StoragePod audit JSON.
- Compute-ID normalization audit JSON.

Host and StoragePod audit files remain in the active run folder rather than the script root.

## Credential Lifecycle

Credentials remain in password controls while the application is open to support reconnect, validation, authentication refresh, and draft submission. Closing the application clears password controls, connected sessions, HCX session state, and authorization headers. Passwords are not intended to be exported to connection profiles, CSV, payloads, or audit files.

## Recovery Workflow

1. Preserve the complete run folder and approved input files.
2. Review validation, transcript, and debug evidence.
3. Correct inventory, placement, policy, mapping, or authentication issues.
4. Relaunch and reconnect.
5. Re-import the approved files.
6. Validate both phases.
7. Preview every selected group.
8. Save only after complete preview success.

## Troubleshooting

- **Parser error near a colon:** use `${line}:` rather than `$line:`.
- **Mapping CSV rejected:** remove duplicates or conflicts and confirm each destination exists uniquely.
- **Mapping not applied:** verify the VM NIC source name matches the CSV source name.
- **vTPM unknown:** review source-vCenter permissions and hardware-read results.
- **Incorrect policy:** review vTPM status, effective policy, assignment source, and overrides.
- **Compressed Phase II grid:** maximize the application and keep optional Destination Settings collapsed.
- **Audit JSON in root:** verify the final Rev 2.2 script and active run-folder permissions.
- **Passwords clear too early:** verify the final Rev 2.2 script is running.

## Security and Change Management

Run from an approved administrative workstation, restrict write access, store only sanitized examples, retain the prior release, preview all payloads, review every draft, and follow approved application, rollback, network, capacity, and stakeholder validation processes.

## Rev 2.2 Release Notes

The final release adds automatic vTPM discovery, vTPM-aware policy assignment, per-VM storage controls, detailed import findings, large-batch scrolling and virtualization, Same format as source defaults, optional validated network mappings, Phase II usability improvements, credential resiliency, run-folder audit organization, and HCX authentication refresh and retry behavior.

## Recommended Repository Practices

Use `README.md` as the repository landing page, `Wiki.md` as the GitHub Wiki source, protect the default branch, require PowerShell review, run parser validation in CI, use PSScriptAnalyzer where allowed, publish only synthetic examples, tag the release `rev-2.2`, and attach the exact released script and checksum.
