Welcome to the VCF-91-HCX-Mobility-Group-Builder-Toolkit- wiki!

# VCF 9.1 HCX Mobility Group Builder Toolkit Rev 2.2 Wiki

Operational and technical reference for `VCF_9_1_HCX_Mobility_Group_Builder_Toolkit_Rev_2.2.ps1`.

## Scope

The toolkit prepares HCX 9.1 Mobility Group drafts in a VMware Cloud Foundation 9 environment. It combines source workload discovery, automatic vTPM detection, destination placement, storage-policy handling, disk-format selection, optional bulk network mapping, Phase I validation, CSV handoff, Phase II restoration, multi-group payload construction, evidence generation, and HCX draft submission.

The toolkit does not replace application approval, capacity planning, backup verification, routing validation, change approval, rollback planning, or post-migration testing.

## Architecture

```mermaid
flowchart LR
    A[Connect to HCX and both vCenters] --> B[Discover topology and inventory]
    B --> C[Phase I import VMs]
    C --> D[Optional network mapping CSV]
    D --> E[Automatic vTPM and NIC discovery]
    E --> F[Apply defaults and per-VM overrides]
    F --> G[Validate and export Phase I CSV]
    G --> H[Phase II import and restore]
    H --> I[Optional destination revisions]
    I --> J[Validate and preview all groups]
    J --> K[Confirm and save HCX drafts]
```

### Source HCX Manager

Provides authentication, topology, direction, site-pair, Service Mesh, relevant inventory, and draft-creation operations.

### Source vCenter

Provides VM identity, power state, vTPM state, hardware, NICs, source network backing IDs, compute, folder, datastore, CPU, memory, and disk information.

### Destination vCenter

Provides hosts, clusters, datastores, StoragePods, folders, networks, and SPBM policies.

### Evidence repository

Each application launch creates an isolated run folder for logs, transcripts, debug artifacts, payloads, requests, responses, and placement audits.

## Phase I runbook

### Launch

```powershell
Set-Location C:\Script
pwsh.exe -NoProfile -ExecutionPolicy Bypass -STA `
    -File ".\VCF_9_1_HCX_Mobility_Group_Builder_Toolkit_Rev_2.2.ps1"
```

### Connect

Enter source HCX, source vCenter, and destination vCenter details. Select **Connect and Load Inventory**. Confirm that automatic topology discovery reports Ready and that a direction and Service Mesh are shown.

### Optional network-mapping CSV

Use this file when source and destination network names are different:

```csv
SourceNetworkName,DestinationNetworkName
Legacy-App-Network,New-App-Network
Legacy-Database-Network,New-Database-Network
```

The file can be loaded before or after the VM CSV.

Validation rejects:

- Missing columns or values.
- Duplicate source network entries.
- Conflicting destinations for one source.
- Destination names missing from current inventory.
- Destination names resolving to multiple distinct objects.

Precedence:

```text
Per-VM Override
Imported Mapping
Automatic Exact Match
Unresolved
```

### VM import CSV

```csv
VMName,MobilityGroupNumber
appserver01,1
secureapp01,2
```

VM matching is case-insensitive. vTPM is not supplied by the CSV.

### VM Import Summary

The detailed popup supports large batches through vertical scrolling and row virtualization. Findings include:

- Present and powered on.
- Powered off, highlighted in gold.
- Missing, highlighted in red.
- Ambiguous, highlighted in red.
- vTPM detection failed, highlighted in red.

Import continues, but validation remains fail-closed.

### Global Destination Settings

Configure:

- Destination Site.
- Compute.
- Datastore or Datastore Cluster.
- Standard Storage Policy.
- Folder.
- Migration Type.
- vTPM Storage Policy.
- Disk Format.

Disk Format defaults to **Same format as source**.

### Per-VM review

Review:

- Include state.
- Mobility Group number.
- VM inventory status.
- vTPM status and detection result.
- Source placement.
- Destination compute and folder.
- Destination datastore or datastore cluster.
- Effective storage policy and assignment source.
- Disk format.
- All NIC mappings.

### Phase I validation

Validation checks each included VM for identity, group number, destination selections, effective policy, disk format, vTPM status, and every NIC mapping. Any relevant configuration change invalidates the previous pass.

## Automatic vTPM contract

### Authoritative source

Live source-vCenter inventory is authoritative.

### Detection order

1. `Get-VTpm`.
2. VM hardware-device inspection.

### Fail-closed behavior

A failed or unknown result is not converted to zero. The VM stays imported, but an included row cannot pass validation.

### Policy assignment

- vTPM detected: vTPM policy.
- vTPM not present: standard policy.
- Operator-selected effective policy: per-VM override.

Reapplying global settings does not cross-assign standard and vTPM policies and does not overwrite explicit per-VM policy overrides.

## Network-mapping contract

### Match source

Source network names are matched case-insensitively.

### Destination resolution

Destination names from the mapping CSV are resolved against live destination inventory before the mapping table becomes active.

### Per-NIC evidence

The Phase I output retains:

- Adapter.
- SourceNetworkName and SourceNetworkId.
- DestinationNetworkName and DestinationNetworkId.
- DestinationNetworkType.
- MatchStatus.
- MatchDetail.
- MappingSource.

### Clear behavior

Clearing the mapping CSV returns applicable imported mappings to automatic exact-name matching. Existing per-VM overrides remain authoritative.

## Storage-policy contract

### Standard policy

Applies to VMs without vTPM unless an individual override exists.

### vTPM policy

Applies to detected vTPM VMs unless an individual override exists. The operator is responsible for selecting an approved encryption-capable policy.

### Assignment labels

- Standard Global.
- vTPM Global.
- Per-VM Override.
- Phase II Per-VM Override.

### Phase II preservation

Phase II imports the effective policy from Phase I. Optional bulk changes do not overwrite Phase II per-VM policy overrides.

## Disk-format contract

Available values:

- Same format as source.
- Thin Provision.
- Thick Provision Lazy Zeroed.
- Thick Provision Eager Zeroed.

Default and legacy-CSV fallback:

```text
Same format as source
```

Payload value:

```text
sameAsSource
```

Precedence:

1. Phase II per-VM override.
2. Phase I exported value.
3. Same format as source fallback.

## Phase II runbook

### Import

Select **Import CSV** and choose the approved Phase I output. The toolkit restores the validated selections.

### Group naming

Provide a Base Group Name and group count. Generated names use a two-digit suffix. Every selected group must contain at least one originally included VM.

### Optional Destination Settings

The section is collapsed by default. Expand it only to change compute, storage, standard policy, vTPM policy, or disk format after Phase I.

### VM grid

The grid supports:

- Multiple visible rows.
- Vertical and horizontal scrolling.
- Row virtualization.
- Frozen identifying columns.
- Per-VM destination storage.
- Per-VM effective storage policy.
- Per-VM disk format.

### Migration settings

Review Retain MAC, virtual-hardware and tools upgrades, custom attributes, vCenter tags, ISO handling, security tags, and switchover behavior.

### Validate

Phase II validates current HCX topology, source and destination sites, group population, included VM count, storage, effective policy, and network IDs.

### Preview

Preview builds every selected group locally and saves evidence without submitting drafts.

### Save

The save workflow requires all local payloads to build first. It then refreshes authentication, displays the complete summary, and submits drafts sequentially.

## Mobility Group allocation

- Valid groups: 1 through 50.
- Group numbers are stored per VM.
- Group count must match populated groups.
- Original Include states are captured before iteration.
- Temporary selection is restored in a `finally` block.

## Placement contracts

### Compute

```text
host       host-<integer>
cluster    domain-c<integer>
```

### Storage

```text
datastore  datastore-<integer>
storagepod group-p<integer>
```

### Inheritance

A standard VM can inherit group-default storage. vTPM or explicit policy exceptions can carry per-VM storage information.

## Payload construction

Each payload includes:

- Group name.
- Source and destination resources.
- Migration type.
- Service Mesh ID.
- Transfer and switchover settings.
- Compute placement.
- Default storage and policy.
- Disk provisioning.
- Group network mappings.
- Per-VM intents and NIC mappings.

Consistency checks compare expected mapping pairs, group-default mapping count, per-VM NIC mappings, and included VM count.

## Logging, audit, and run folders

Run folder pattern:

```text
HCX91-MobilityCSV-Run-YYYYMMDD-HHMMSS
```

Typical evidence:

```text
HCX91-MobilityCSV-*.log
HCX91-PowerShell-Transcript-*.log
Debug-Artifacts\*.json
HCX91-<Group>-Payload.json
HCX91-<Group>-Request.json
HCX91-<Group>-Response.json
HCX91-Host-StoragePod-Audit-*.json
HCX91-ComputeId-Normalization-*.json
```

Host and StoragePod audit JSON is written to the active run folder.

## Credential lifecycle

### While open

Password controls retain values to support reconnect, validation, authentication refresh, and submission.

### On close

The application clears all password controls, disconnects sessions, stops the transcript, and clears HCX session and authorization state.

### Export restrictions

Passwords are not written to the connection profile, Phase I CSV, payload, or intended audit output.

## Troubleshooting

### Parser error at a CSV line message

Use braces when a variable is followed by a colon:

```powershell
"CSV line ${line}: $($resolved.Detail)"
```

### Mapping CSV is rejected

Ensure each source appears once and every destination name exists uniquely in current inventory.

### Imported mapping does not apply

Confirm that the VM NIC's source network name matches the source name in the mapping CSV. Matching is case-insensitive but otherwise exact.

### Per-VM mapping changes unexpectedly

Use the final Rev 2.2 release. Per-VM override is the highest-precedence mapping source.

### vTPM is unknown

Review source-vCenter permissions and the run log. Unknown status blocks validation.

### A vTPM VM has the standard policy

Review vTPM detection, selected vTPM policy, effective policy, assignment source, and per-VM override state.

### Phase II grid is compressed

Maximize the window, keep Destination Settings collapsed, and use the grid scrollbars.

### Same format as source is missing

Confirm that the final Rev 2.2 file is running. It is the expected default in both phases.

### Audit files appear in root

Confirm that the active run folder is writable and the final Rev 2.2 script is in use.

### Passwords clear before application close

Confirm the final Rev 2.2 script is running. Passwords should clear during application shutdown.

## Recovery workflow

1. Preserve the complete run folder.
2. Preserve the approved Phase I CSV and optional mapping CSV.
3. Review validation, transcript, and debug artifacts.
4. Correct inventory, placement, policy, or mapping input.
5. Relaunch and reconnect.
6. Re-import the approved inputs.
7. Validate both phases.
8. Preview every group.
9. Save only after complete preview success.

## Security and change management

- Use an approved administrative workstation.
- Restrict write access to scripts and evidence.
- Never commit passwords.
- Treat CSV, mapping, payload, log, audit, endpoint, and infrastructure-ID data as sensitive.
- Validate changes in nonproduction.
- Retain the prior release for rollback.
- Review every draft before migration execution.
- Follow approved change, rollback, stakeholder, and application-validation procedures.

## Release notes

### Rev 2.2

- Final release name: `VCF_9_1_HCX_Mobility_Group_Builder_Toolkit_Rev_2.2.ps1`.
- Automatic source-vCenter vTPM detection.
- No manual vTPM input column.
- Standard and vTPM storage-policy defaults.
- Effective per-VM policy display, validation, override, and export.
- Phase II vTPM and per-VM storage controls.
- Detailed, scrollable, color-coded VM import summary.
- Large-batch row virtualization.
- Same format as source default in both phases.
- Phase I disk-format selection and CSV handoff.
- Optional source-to-destination network-mapping CSV.
- Duplicate, conflict, unresolved, and ambiguous mapping validation.
- Mapping precedence, provenance, clear, example, and per-VM override behavior.
- PowerShell interpolation correction for mapping validation.
- Collapsible optional Phase II Destination Settings.
- Expanded virtualized Phase II VM grid with independent scrollbars and frozen columns.
- Application-lifetime password retention with purge on close.
- Host and StoragePod audit routing to the active run folder.
- Automatic topology, direction, site-pair, and Service Mesh discovery.
- Multi-group preview, evidence, and sequential HCX draft submission.

## Repository practices

- Use `README.md` for the repository landing page.
- Use `Wiki.md` for the GitHub Wiki home page.
- Protect the default branch.
- Require script review.
- Run a full PowerShell parser check in CI.
- Use PSScriptAnalyzer where allowed.
- Publish synthetic examples only.
- Tag the release as `rev-2.2`.
- Attach the exact released script and checksum.
