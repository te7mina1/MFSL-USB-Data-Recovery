# USB Data Recovery

A practical **Digital Forensics / DFIR home-lab project** involving the forensic acquisition and examination of an 8 GB USB flash drive using **Guymager and Autopsy**.

The project was designed as a small real-world organizational case study in which I received a removable storage device for forensic examination. The investigation focused on identifying files and artifacts, recovering deleted data, examining metadata, and determining what activity could reasonably be established from the evidence.

> **Note:** Meridian Financial Services Ltd. (MFSL), its personnel, records, credentials, and organizational data used in the scenario are fictional/synthetic and created strictly for educational and portfolio purposes.

---

## Case Overview

| **Case ID:** | `MFSL-DFIR-2026-001` |
| ------------ | -------------------- |
| **Evidence ID:** | `MFSL-E-001` |
| **Evidence:** | 8 GB USB Flash Drive |
| **Device:** | VendorCo ProductCode |
| **Linux Device:** | `/dev/sdb` |
| **Reported Size:** | 8,053,063,680 bytes (7.50 GiB / 8.05 GB) |
| **Sector Size:** | 512 bytes |
| **Image Format:** | Expert Witness Format (E01) |
| **Acquisition Tool:** | Guymager 0.8.13 |
| **Examination Tool:** | Autopsy 4.23.1 | 

The USB was prepared as a controlled home-lab evidence source containing a mixture of ordinary organizational material and potentially relevant artifacts such as business documents, spreadsheets, images, credential-related text, scripts, archives, and deleted files.

---

## Investigation Objectives

The examination was designed to determine:

1. What files and directories were present on the USB?
2. What potentially sensitive organizational or personal information could be identified?
3. Were deleted or recoverable files present?
4. What file metadata and timestamps could be established?
5. What potentially suspicious or unusual artifacts were present?
6. Could the available evidence support a meaningful forensic timeline?
7. What conclusions could be made without going beyond the evidence contained in the USB image?

---

## Forensic Workflow

```text
Physical USB
    |
    v
Evidence Identification
    |
    v
Forensic Acquisition
    |
    +--> Guymager
    |
    v
E01 Forensic Image
    |
    v
Hash Calculation / Verification
    |
    v
Autopsy 4.23.1
    |
    +--> File System Analysis
    +--> Deleted File Analysis
    +--> File-Type Analysis
    +--> Metadata Examination
    +--> Keyword / Text Review
    +--> Image Review
    +--> Timeline Analysis
    |
    v
Findings and Evidence Interpretation
```

---

## Tools Used

| Tool | Version | Purpose |
|---|---|---|
| **Guymager** | 0.8.13 | Forensic acquisition of the USB into E01 format; MD5, SHA-1 and SHA-256 calculation; image verification |
| **Autopsy** | 4.23.1 | Examination of the forensic image, file-system analysis, deleted-file review, artifact discovery and content analysis |

---

## Acquisition Summary

The USB was identified by Guymager as:

```text
Serial Number: 3379921132852783077
Linux Device: /dev/sdb
Model: VendorCo ProductCode
Size: 8,053,063,680 bytes
Sector Size: 512 bytes
```

The image was acquired in **Expert Witness Format (E01)** with split image segments:

```text
MFSL_001.E01
MFSL_001.E02
MFSL_001.E03
MFSL_001.E04
```

Guymager was configured to calculate:

- MD5
- SHA-1
- SHA-256

and to perform **image verification after acquisition**.

---

<img width="977" height="633" alt="1-formattedDisk" src="https://github.com/user-attachments/assets/1be8ffe6-77ae-45a7-bcfc-60afb5f8415a" />
<img width="1282" height="653" alt="3-fileFormat" src="https://github.com/user-attachments/assets/5b89bed1-c76b-4172-b801-584aaee5c457" />
<img width="1253" height="610" alt="4-imagingDisk" src="https://github.com/user-attachments/assets/92adf0e0-b93d-426e-a6bd-84e5d9b79dcf" />
<img width="1001" height="635" alt="5-images" src="https://github.com/user-attachments/assets/40ae0680-61a1-4110-bfa2-cb670ee89e8f" />

---

## Artifacts Recovered / Identified

Autopsy identified a broad range of artifacts from the image.

| Artifact Category | Evidence Observed | Forensic Relevance |
|---|---:|---|
| Images | **70** | Visual evidence, possible metadata/EXIF and content review |
| Office documents | **18** | Word/Excel and other organizational documents |
| Archives | **19** | Potentially relevant compressed data and nested files |
| Plain text | **51** | Notes, credentials, configuration and keyword-rich material |
| Executables | **9 `.exe`** | Requires examination for relevance/suspicious content |
| Batch files | **3 `.bat`** | Script/activity analysis |
| Deleted File System entries | **123** | Potential deleted/recoverable evidence |
| Deleted/All artifacts | **3,788** | Additional recoverable artifact population identified by Autopsy |
| Encryption Suspected | **1** | Artifact requiring further examination |

The counts above are based on the Autopsy examination view captured during the project and represent the state of the case at the time of analysis.

---

<img width="1338" height="766" alt="7-autopsyImage" src="https://github.com/user-attachments/assets/e3d1545f-29c9-41e3-bb3d-1f116c7fc5dc" />
<img width="1325" height="778" alt="8-autopsyDatasource" src="https://github.com/user-attachments/assets/421d1d2e-0ec1-43ac-af68-bf13e7590a37" />
<img width="1918" height="968" alt="10-autopsyRecovery1" src="https://github.com/user-attachments/assets/1c7d73d0-bd5a-404f-b2e7-8d393306a646" />
<img width="1919" height="925" alt="11-autopsyRecovery2" src="https://github.com/user-attachments/assets/1420fced-bd3f-4c18-ac85-36ada4478438" />

---

## Key Artifact Types Examined

The evidence set included examples of:

```text
DOCX / Office documents
XLSX spreadsheets
PDF documents
PNG / JPG images
TXT files
ZIP archives
BAT / PowerShell scripts
Credential-related notes
Personal information
Organizational information
Deleted files / carved artifacts
```

Examples of relevant synthetic evidence included financial records, employee information, credential-related notes, an employee ID image, scripts, backup data, and archived files.

---

## Deleted Evidence

A controlled portion of the lab data was deleted before acquisition so that recovery could be evaluated during forensic examination.

Autopsy subsequently exposed deleted/unallocated artifacts, including document, text and image remnants.

This was used to demonstrate the difference between:

- allocated files,
- deleted files,
- carved/recovered artifacts, and
- other file-system remnants.

---

## Findings Approach

The project deliberately used a **forensic-first approach** rather than assuming that an incident had occurred.

Evidence was interpreted in three stages:

**Observation**  
What Autopsy or the forensic image directly showed.

**Interpretation**  
What the artifact could reasonably indicate.

**Conclusion**  
What could be supported by the available evidence.

For example, the presence of a credential-related text file was treated as a potentially sensitive artifact, not automatically as proof of compromise or malicious activity.

---

## Limitations

This was a controlled home-lab investigation.

- The organization and associated identities are fictional.
- Supporting organizational data is synthetic.
- No real employee credentials or personal information were used.
- No external endpoint logs were relied upon for the forensic conclusions.
- Conclusions are limited to artifacts recoverable from **Evidence E-001** and the controlled laboratory environment.
- A file's presence on removable media does not, by itself, establish who created, copied, or accessed it.

---

## Evidence Integrity

The forensic image was acquired with cryptographic hashing enabled:

```text
MD5:      Generated during acquisition
SHA-1:    Generated during acquisition
SHA-256:  Generated during acquisition
```

The final report should record the exact hash values produced by the acquisition process and retain the original Guymager `.info` file with the E01 image set.

---

## Evidence and Screenshots

The repository can include screenshots documenting the major forensic stages:

1. USB identification and preparation
2. Guymager device identification
3. E01 acquisition configuration
4. Imaging progress
5. Completed forensic image set
6. Autopsy case creation
7. Autopsy data-source addition
8. File-system and artifact analysis
9. Deleted/recovered file examination
10. Image and metadata review

---

## Project Outcome

This project demonstrates practical experience with a complete removable-media forensic workflow:

- Evidence identification and handling
- Forensic disk imaging
- E01 acquisition
- Cryptographic hashing
- Image verification
- File-system examination
- Deleted-file recovery
- Artifact classification
- Metadata analysis
- Keyword/content review
- Basic timeline-oriented analysis
- Evidence interpretation and documentation

The goal was not simply to locate files, but to demonstrate how a forensic examiner can **acquire, preserve, examine, interpret, and document digital evidence in a controlled investigation**.


> **Do not upload the raw E01 forensic image or any sensitive-looking evidence files directly to a public GitHub repository.** Keep the forensic image locally/private and publish only the report, selected screenshots, sanitized notes, hashes where appropriate, and synthetic/non-sensitive sample artifacts.
