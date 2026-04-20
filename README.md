# GPO Software Deployment — MYLAB.LOCAL

Two-tier software deployment model using Group Policy: baseline MSIs that install on every domain PC, plus per-request approved programs filtered by computer security group membership. End-to-end working deployment of 7-Zip, Chrome, and VLC verified on a domain-joined Windows 11 client.

## What this project demonstrates

- Two-tier deployment design: baseline (all PCs) vs approved (per-request via security groups)
- Share and NTFS permission layering for a deployment share (Domain Computers, Authenticated Users, Domain Admins)
- GPO Software Installation with MSI packages and UNC path requirements
- Security filtering mechanics — including the Authenticated Users Read requirement on Delegation when removing from Security Filtering
- Targeted GPO exclusion using Deny on Apply Group Policy (excluding the DC from baseline software)
- End-to-end verification using `gpresult` and Programs and Features
- Operational handover documentation — day-to-day procedures for adding, removing, and scoping software

## Lab environment

| Component | Detail |
|---|---|
| Domain controller | WS2022.mylab.local (Windows Server 2022 Datacenter) |
| Client | Windows 11 Pro, domain-joined |
| Platform | VMware Workstation |
| Domain | mylab.local |
| Deployment share | `\\WS2022\SoftwareDeploy$` (on DC `E:\Software Deploy`) |
| Baseline MSIs deployed | 7-Zip 26.00, Google Chrome 146.0, VLC 3.0 |

---

## Overview

This lab deploys software to domain-joined machines via Group Policy using two distinct patterns:

**Baseline deployment** — software every PC should have (archivers, media players, browsers). One GPO, linked at the domain, filtered to Authenticated Users, with the DC explicitly excluded via Deny.

**Approved program deployment** — licensed or specialist software (e.g., Acrobat Pro, Visio) that only specific PCs should receive. Each application gets its own GPO plus its own security group. Computers are added to the group as requests come in.

### Folder structure on the DC

```
E:\Software Deploy\
├── Baseline\              ← MSIs that go on every PC
└── Approved Programs\     ← MSIs deployed per-request via security groups
```

### Naming convention

| Type | GPO Name | Security Group | Security Filter |
|---|---|---|---|
| Baseline | `SW-Baseline-AllPCs` | — | Authenticated Users |
| Approved | `SW-[AppName]-Approved` | `SW-[AppName]` | `SW-[AppName]` group |

---

## Part 1 — Shared folder setup (one-time)

All GPOs reference this same share. Set it up once.

### 1.1 Create the folder structure on the DC

On the DC, create `E:\Software Deploy\` with `Baseline\` and `Approved Programs\` subfolders.

### 1.2 Share the folder

1. Right-click `E:\Software Deploy` → **Properties** → **Sharing** tab.
2. Click **Advanced Sharing** → tick **Share this folder**.
3. Set share name to **SoftwareDeploy$** (the `$` hides it from casual network browsing).

> **Share name vs folder name:** The folder on disk is `E:\Software Deploy` (with a space) but the share name is `SoftwareDeploy$` (no space). All UNC paths use the share name, not the folder name. Clients never see or care about the folder name on the E: drive.

### 1.3 Set share permissions

Click **Permissions**. Remove **Everyone**, then add:

| Principal | Permission |
|---|---|
| Domain Computers | Read |
| Domain Admins | Full Control |

![Folder sharing configuration](screenshots/01-folder-sharing-configuration.png)

> **Why Domain Computers and not individual PCs?** Domain Computers is a built-in group that automatically includes every computer that joins the domain. Adding individual computer objects (e.g., `WIN11-TEST01$`) doesn't scale — you'd have to add every new PC manually.

> **Why Read, not Change?** Clients only need to pull MSI files during installation. They never write back to this share. Change would be excessive.

### 1.4 Set NTFS permissions

Right-click `E:\Software Deploy` → **Properties** → **Security** tab → **Edit**.

| Principal | Permission |
|---|---|
| Authenticated Users | Read & Execute |
| Domain Admins | Full Control |

![NTFS security configuration](screenshots/02-ntfs-permissions.png)

#### Verify inheritance to subfolders

The permissions set on `E:\Software Deploy` need to cascade to `Baseline` and `Approved Programs`.

1. Navigate into `E:\Software Deploy\Baseline` → right-click → **Properties** → **Security** → **Advanced**.
2. In the permissions list, confirm Authenticated Users and Domain Admins appear with **Inherited from** showing `E:\Software Deploy`.
3. At the bottom, confirm **Include inheritable permissions from this object's parent** is ticked.
4. Cancel (no changes needed). Repeat on `Approved Programs`.

If inheritance is disabled, click **Enable inheritance** → choose **Convert** when prompted → Apply.

> **What inheritance means here:** Any permission set on `E:\Software Deploy` automatically cascades to every subfolder and file inside it. Baseline and Approved Programs don't need permissions configured separately — they inherit from the parent. New subfolders created later pick up the same permissions automatically.

### 1.5 Place MSI files in the correct subfolder

| Software type | Location |
|---|---|
| Baseline (7-Zip, VLC, Chrome, Notepad++, etc.) | `E:\Software Deploy\Baseline\` |
| Approved (Acrobat Pro, Visio, Project, etc.) | `E:\Software Deploy\Approved Programs\` |

![MSI files staged in the Baseline folder](screenshots/03-msi-location.png)

> **Critical — MSI only:** GPO Software Installation only works with `.msi` files. `.exe` installers are silently ignored. Always download the MSI version from the vendor's website.

### 1.6 Test share access from the client BEFORE creating any GPO

On the client, open CMD and run:

```
dir \\WS2022\SoftwareDeploy$\Baseline
dir "\\WS2022\SoftwareDeploy$\Approved Programs"
```

Both must return MSI files successfully. If either fails, the GPO will never work — fix share or NTFS permissions before proceeding.

> **Note on quotes:** The `Approved Programs` path needs quotes in CMD because of the space. UNC paths inside GPO package dialogs handle spaces fine without quotes.

---

## Part 2 — Baseline deployment (all PCs)

For software that every domain PC should have. One GPO can contain multiple MSI packages.

### 2.1 Create and link the GPO

1. On the DC, open **Group Policy Management** (`gpmc.msc`).
2. Expand Forest → Domains → **mylab.local**.
3. Right-click **mylab.local** → **Create a GPO in this domain, and Link it here**.
4. Name it **SW-Baseline-AllPCs**.

### 2.2 Add MSI packages

1. Right-click **SW-Baseline-AllPCs** → **Edit**.
2. Navigate to: **Computer Configuration → Policies → Software Settings → Software Installation**.
3. Right-click in the right pane → **New** → **Package**.
4. In the file browser, type the UNC path directly:

```
\\WS2022\SoftwareDeploy$\Baseline\7z2301-x64.msi
```

5. When prompted, select **Assigned** → OK.
6. Repeat for each baseline MSI (Chrome, VLC, Notepad++, etc.). All go into this one GPO.

![Baseline GPO with assigned MSI packages](screenshots/04-gpo-implementation.png)

> **Critical — UNC path only:** Do NOT browse via `C:\` or `E:\`. You must use the UNC path (`\\servername\sharename\...`). If you use a local path, the GPO stores that local path and the client will look for the file on its own hard drive — which doesn't exist. This is the single most common cause of software deployment failures.

> **Assigned vs Published:** Assigned = installs automatically at computer startup. Published = shows up in "Add or Remove Programs" for users to install optionally (user-assigned only). Baseline deployments are always Assigned.

### 2.3 Verify security filtering

1. In GPMC, click on **SW-Baseline-AllPCs**.
2. Under the **Scope** tab, **Security Filtering** should show **Authenticated Users**.
3. Leave as is — this ensures every PC in the domain processes this GPO.

### 2.4 Exclude the DC from baseline deployment

The DC should not receive end-user desktop software.

1. Go to the **Delegation** tab → **Advanced**.
2. Add the DC's computer object (`WS2022$`) or a dedicated Servers security group.
3. Set **Deny** on **Apply group policy**.

![Deny Apply Group Policy on the DC](screenshots/05-dc-exclusion.png)

> **Deny always overrides Allow.** Even though the DC is covered by Authenticated Users (which has Allow on Apply group policy), the explicit Deny wins. This is the cleanest way to exclude specific machines from a broadly-filtered GPO.

### 2.5 Deploy

On the client:

1. **Restart the PC** — not just `gpupdate /force`. Computer-assigned software installs at boot, not during a background policy refresh.
2. After login, open Programs and Features in Control Panel.
3. All baseline software should appear.

### 2.6 Verify GPO application

```
gpresult /r
```

Look under **Computer Settings → Applied Group Policy Objects** — **SW-Baseline-AllPCs** should be listed. Also check `gpresult /r | findstr /i software` for the Software Installations section showing `AutoInstall: True` for each package.

![gpresult output alongside Programs and Features showing installed apps](screenshots/06-end-results.png)

---

## Part 3 — Approved programs deployment (per-request)

For licensed or specialist software that only specific PCs should receive. Each approved application gets its own GPO and its own security group.

### 3.1 Create the security group

1. Open **Active Directory Users and Computers** (`dsa.msc`).
2. Navigate to the OU where software groups live (e.g., ICT or a dedicated Software Groups OU).
3. Right-click → **New** → **Group**.
   - **Name:** `SW-AcrobatPro`
   - **Scope:** Global
   - **Type:** Security

### 3.2 Create and link the GPO

1. In GPMC, right-click **mylab.local** → **Create a GPO in this domain, and Link it here**.
2. Name it **SW-AcrobatPro-Approved**.

### 3.3 Add the MSI package

1. Right-click **SW-AcrobatPro-Approved** → **Edit**.
2. Navigate to: **Computer Configuration → Policies → Software Settings → Software Installation**.
3. **New → Package** → UNC path:

```
\\WS2022\SoftwareDeploy$\Approved Programs\AcrobatPro.msi
```

4. Select **Assigned** → OK.

### 3.4 Restrict the GPO to the security group

This is the key difference from baseline deployment.

1. In GPMC, click on **SW-AcrobatPro-Approved**.
2. Under the **Scope** tab → **Security Filtering**:
   - Remove **Authenticated Users**.
   - Click **Add** → type `SW-AcrobatPro` → OK.
3. Go to the **Delegation** tab → **Advanced**.
   - Confirm **Authenticated Users** still has **Read** permission (not Apply group policy).

> **Why keep Authenticated Users with Read in Delegation?** If you remove Authenticated Users entirely, computers can't even read the GPO to determine whether they should apply it. The GPO becomes invisible to all machines and fails silently. Authenticated Users needs Read so every computer can see the GPO — but only members of SW-AcrobatPro actually apply it. This is the most commonly misunderstood part of security filtering.

### 3.5 Assign a PC to receive the software

When a user raises a request for Acrobat Pro:

1. In ADUC, find the computer object (e.g., `WIN11-TEST01`).
2. Right-click → **Properties** → **Member Of** tab → **Add**.
3. Type `SW-AcrobatPro` → OK.

### 3.6 Deploy

1. Restart the target PC.
2. Acrobat Pro installs at boot.
3. Verify in Programs and Features and with `gpresult /r`.

### 3.7 Repeat for other approved apps

Each approved application follows the same pattern:

| Security Group | GPO Name | MSI |
|---|---|---|
| `SW-AcrobatPro` | `SW-AcrobatPro-Approved` | `AcrobatPro.msi` |
| `SW-Visio` | `SW-Visio-Approved` | `Visio.msi` |
| `SW-Project` | `SW-Project-Approved` | `Project.msi` |

To deploy Visio on a PC: add the computer object to `SW-Visio` and restart.

---

## Troubleshooting

Work through these in order if software doesn't appear after restart:

### 1. Did you use the UNC path?

Check the package properties inside the GPO. Source path must start with `\\WS2022\SoftwareDeploy$\...` — not `C:\` or `E:\`. This is the number-one failure cause.

### 2. Is it actually an MSI?

GPO Software Installation only supports `.msi` files. `.exe` installers are silently ignored.

### 3. Can the client reach the share?

```
dir \\WS2022\SoftwareDeploy$\Baseline
```

If this fails, it's a share permission, NTFS permission, DNS, or firewall issue.

### 4. Is the GPO being applied?

```
gpresult /r
```

Check under **Computer Settings → Applied Group Policy Objects**. If the GPO isn't listed, check:
- Is the GPO linked and enabled in GPMC?
- Is the computer object in the correct security group (for approved program GPOs)?
- Is there a WMI filter or Deny permission blocking it?

### 5. Check Event Viewer

On the client: **Event Viewer → Applications and Services Logs → Microsoft → Windows → GroupPolicy → Operational**.

Look for errors during the most recent boot. Common errors:
- **Error 101** — Failed to access the GPO. Usually a share permission or DNS issue.
- **Software Installation errors** — Usually a corrupt MSI or UNC path issue.

### 6. Did you restart (not just gpupdate)?

Computer-assigned software deployment only runs during the startup phase of Group Policy processing, before any user logs in. `gpupdate /force` does not re-trigger this sequence. A full restart is required.

### 7. For approved programs — is the group membership active?

After adding a computer to a security group, the computer needs to restart to pick up the new group membership. The membership token is refreshed at boot, not during `gpupdate`.

### 8. DNS resolution

```
nslookup WS2022.mylab.local
ping WS2022.mylab.local
```

If either fails, the client's primary DNS server must point to the DC's IP address. Check with `ipconfig /all`.

---

## Quick reference — day-to-day operations

### Adding a new baseline app

1. Drop the MSI into `E:\Software Deploy\Baseline\` on the DC.
2. Edit `SW-Baseline-AllPCs` GPO → **Software Installation → New → Package** → UNC path.
3. All PCs install it at next restart.

### Adding a new approved program

1. Drop the MSI into `E:\Software Deploy\Approved Programs\` on the DC.
2. Create security group `SW-[AppName]` in ADUC.
3. Create GPO `SW-[AppName]-Approved`, add the MSI, replace Authenticated Users with the security group in Security Filtering, keep Authenticated Users Read in Delegation.
4. Add computer objects to the group as requests come in.
5. Restart target PCs to deploy.

### Removing software from a PC

For approved programs: remove the computer object from the security group and restart. Depending on the GPO package option (set under the Deployment tab in package properties), the software may be automatically uninstalled on next boot.

### Removing a baseline app entirely

Edit `SW-Baseline-AllPCs` GPO → Software Installation → right-click the package → **All Tasks → Remove**. Choose whether to immediately uninstall from all PCs or allow users to continue using it.

---

## Key concepts reinforced in this build

| Concept | Where it appears |
|---|---|
| Two-tier deployment model | Baseline (all PCs) vs Approved (per-request via security groups) |
| Share vs NTFS permission layering | Domain Computers Read on share, Authenticated Users R&E on NTFS |
| UNC path dependency | GPO stores whatever path you enter — local paths fail silently on clients |
| Computer-assigned software runs at boot | Restart required, not `gpupdate /force` |
| Deny overrides Allow | DC excluded from baseline deployment via explicit Deny on Apply group policy |
| Security filtering mechanics | Authenticated Users needs Read on Delegation even when removed from Security Filtering |
| Group membership refreshes at boot | Adding a computer to a security group requires restart to take effect |
| MSI-only limitation | `.exe` installers silently ignored by GPO Software Installation |
