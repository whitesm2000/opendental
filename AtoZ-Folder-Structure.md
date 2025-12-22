# OpenDental AtoZ Folder Structure

This document explains how OpenDental organizes files within the AtoZ folder structure.

## Overview

The AtoZ folder is OpenDental's file storage system. It contains two types of folders:

1. **Patient-Specific Folders** - Organized alphabetically by patient name
2. **System-Level Folders** - Shared folders for various application features

## Patient-Specific Folders

These are the only folders that appear in the patient's **Imaging module**.

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| Patient Documents | `AtoZ/[A-Z]/[LastFirstPatNum]/` | `document` | X-rays, images, PDFs, scans |
| Thumbnails | `AtoZ/[A-Z]/[PatientFolder]/Thumbnails/` | `document` | Cached thumbnail images |

### Patient Folder Naming Convention

Patient folders are named using: `LastName + FirstName + PatNum`

**Example:** Patient "John Smith" with PatNum 1234 → `SmithJohn1234`

Folders are organized under the first letter of the last name:
```
AtoZ/
├── A/
│   ├── AndersonMary5678/
│   └── ...
├── B/
├── ...
├── S/
│   ├── SmithJohn1234/
│   │   ├── document1.jpg
│   │   ├── xray.dcm
│   │   └── Thumbnails/
│   └── ...
└── Z/
```

## System-Level Folders

These folders store files that are **not** visible in the patient's Imaging module, even if they relate to specific patients.

### Insurance & Claims

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| EOBs | `AtoZ/EOBs/` | `eobattach` | Explanation of Benefits attachments from insurance payments |

**Note:** EOB files are linked to `ClaimPaymentNum`, not to individual patients. One EOB check can cover multiple patients.

### EHR (Electronic Health Records)

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| Amendments | `AtoZ/Amendments/` | `ehramendment` | EHR amendment attachments |

### Email

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| EmailAttachments/In | `AtoZ/EmailAttachments/In/` | `emailattach` | Incoming email attachments |
| EmailAttachments/Out | `AtoZ/EmailAttachments/Out/` | `emailattach` | Outgoing email attachments |
| EmailImages | `AtoZ/EmailImages/` | (not tracked) | Email template images (logos, signatures) |

### Sheets & Forms

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| Forms | `AtoZ/Forms/` | (not tracked) | Blank form templates for import |
| SheetImages | `AtoZ/SheetImages/` | (not tracked) | Static images for sheets/forms |
| SheetImages/[ClinicNum] | `AtoZ/SheetImages/[ClinicNum]/` | (not tracked) | Clinic-specific sheet images |
| SheetPatImages | `AtoZ/SheetPatImages/` | `document` | Patient images used in sheets |

### Staff & Providers

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| ProviderImages | `AtoZ/ProviderImages/` | (not tracked) | Provider/staff profile photos |

### Lab Integration (HL7)

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| MedLabEmbeddedFiles | `AtoZ/MedLabEmbeddedFiles/` | `medlab` | Embedded files from lab results |
| MedLabHL7 | `AtoZ/MedLabHL7/` | (not tracked) | HL7 message archive |
| MedLabHL7/Processed | `AtoZ/MedLabHL7/Processed/` | (not tracked) | Processed HL7 messages |

### Payment Processing

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| PayConnect | `AtoZ/PayConnect/` | (not tracked) | PayConnect transaction logs |
| PaySimple | `AtoZ/PaySimple/` | (not tracked) | PaySimple transaction logs |

### System & Maintenance

| Folder | Path | Database Table | Purpose |
|--------|------|----------------|---------|
| Plugins | `AtoZ/Plugins/` | (not tracked) | Plugin DLL files |
| UpdateFiles | `AtoZ/UpdateFiles/` | (not tracked) | Application update packages |
| DBMLogs | `AtoZ/DBMLogs/` | (not tracked) | Database maintenance logs |
| DropIndexLogs | `AtoZ/DropIndexLogs/` | (not tracked) | Index operation logs |

## Database Tables Summary

| Table | Tracks Files In | Key Fields |
|-------|-----------------|------------|
| `document` | Patient folders | DocNum, PatNum, FileName, DocCategory, ImgType |
| `eobattach` | EOBs folder | EobAttachNum, ClaimPaymentNum, FileName |
| `ehramendment` | Amendments folder | EhrAmendmentNum, FileName |
| `emailattach` | EmailAttachments folder | EmailAttachNum, EmailMessageNum, ActualFileName |
| `medlab` | MedLabEmbeddedFiles | MedLabNum, FileName |

## File Storage Modes

OpenDental supports three storage modes (configured via `PrefC.AtoZfolderUsed`):

| Mode | Description |
|------|-------------|
| **LocalAtoZ** | Files stored in local/network AtoZ folder |
| **Cloud** | Files stored in cloud provider (AWS, Azure, etc.) |
| **InDatabase** | Files stored as Base64 in the `RawBase64` field |

## Key Code References

- [ImageStore.cs](OpenDentBusiness/Imaging/ImageStore.cs) - Main folder management and file operations
- [EobAttaches.cs](OpenDentBusiness/Data%20Interface/EobAttaches.cs) - EOB attachment handling
- [EmailAttaches.cs](OpenDentBusiness/Data%20Interface/EmailAttaches.cs) - Email attachment handling
- [SheetUtil.cs](OpenDentBusiness/SheetFramework/SheetUtil.cs) - Sheet image paths

## Why Files Don't Appear in Patient Imaging

The Imaging module only displays records from the `document` table that are linked to the selected patient via `PatNum`. Files stored in other folders (EOBs, EmailAttachments, etc.) use different database tables and are accessed through their respective features, not through the Imaging module.
