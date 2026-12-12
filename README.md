# Social Sign

> Digital document management and signature solution for social care organizations.

**Repository status:** Public project showcase · Documentation only

## Overview

Social Sign is a document-oriented application designed to simplify signature collection workflows in social care and human services organizations. It focuses on making recurring administrative document processes easier for professionals and service users.

## Key Features

- Document-oriented signature workflow.
- Support for recurring document layouts through configurable templates.
- Signature area configuration for document-based processes.
- Designed around the operational needs of social care professionals.
- Document framing and configurable signature placement.
- Workflow design for service-user and professional signatures.

## Use Cases

- Administrative document workflows in social care settings.
- Recurring forms and signature collection.
- Reducing repetitive document preparation.

## Technical Architecture

The solution combines document handling, reusable layout configuration and a signature collection interface. Detailed implementation and deployment documentation are not included in this public repository.

Document preparation, signature placement and capture are treated as distinct workflow steps. Reusable templates and name-based placement rules are part of the design being refined.

```mermaid
flowchart LR
    D[Document] --> P[Signature area preparation]
    T[Template] -.-> P
    P --> S[Signature workflow]
    S --> O[Signed document]
```

## Technology Stack

Native Android, PDF processing, signature capture, SHA-256 document integrity checks and Android document-provider access (reviewed version 1.7).

## Engineering Focus

Document workflow digitization, reusable layouts and accessibility for non-technical professionals. No claim is made regarding qualified electronic signatures or regulatory certification.

### Implementation details

A prior static review of version 1.7 identified the following Android document-processing capabilities.

- **PDF handling:** multipage document reading, signature placement and export with page rotation handling.
- **Signature rendering:** transparent signature images are placed in the document while preserving the original text and pagination rather than rasterizing every page.
- **Integrity checks:** SHA-256 hashing and comparative rereading of exported PDFs were identified in the reviewed revision.
- **Document access:** Android's system document picker supports available document providers, including OneDrive or SharePoint where exposed on the device. This is not a direct Microsoft Graph integration.
- **Local handling:** temporary working documents use Android application storage; the reviewed workflow cleans up working copies when the session closes.
- **Workflow:** service-user and professional signature areas, reusable layouts, attestation, refusal and postponement handling, and printing were present in the reviewed version.

### Validation boundaries

The prior review identified limitations in print page selection and persistent evidence for attestation, refusal and postponement events. A SHA-256 digest is an integrity mechanism, not a digital certificate or proof of signer identity. The reviewed revision does not establish a certified audit trail, qualified signature status or regulatory compliance. These distinctions remain important before organizational deployment.

## Operational Value

Recurring documents in social care organizations can involve repetitive preparation, reading and signature collection. A document-centered digital workflow can simplify these steps.

- Supports the transition from paper-based forms to digital documents.
- More consistent preparation of recurring signature layouts.
- Reading and signing documents on suitable touch devices.

See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) for a representative workflow, process diagrams, limitations and evaluation criteria.

## Screenshots & Demonstrations

Visual demonstrations and screenshots will be added as the public documentation evolves.

## Project Status

**Functional application. Reusable template and signature-area workflow enhancements are under continued development.**

This repository is a public documentation showcase, not a software distribution. Source code, installers and downloadable builds are not included. Functional status does not imply universal hardware compatibility or independent certification.

## Roadmap

Refine template management, support multiple signature areas and document privacy, accessibility and security requirements. Legal qualification of signatures and regulatory compliance are not claimed here.

## Availability & Licensing

The application source code and binaries are not distributed through this repository. No software license or permission to use the underlying application is granted by this showcase.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
