# Social Sign

> PDF preparation and handwritten signature workflow for social care organizations.

**Repository status:** Public project showcase · Documentation only  
**Reviewed implementation:** Local Android application version 1.10 (static source review).

## Overview

Social Sign helps social care professionals prepare recurring documents, present them for reading, collect service-user and professional signatures, and export signed PDFs. The interface is designed for phone and tablet use, including portrait and landscape layouts.

## Operational features in version 1.10

- Import one or more PDFs through Android's system document picker. Files exposed by a provider such as OneDrive or SharePoint can be selected when that provider is available on the device.
- Select documents directly in the **Documents in progress** list. Actions adapt to the selected document states: frame, sign, preview, share, print, save or remove.
- Place and resize page-relative signature zones for the service user or professional. Multiple zones and pages are supported.
- Save reusable framing profiles. An optional case-insensitive substring rule applies a unique, page-compatible profile during import; the longest matching rule takes priority. A profile can also be chosen manually regardless of the filename. Different page dimensions prompt a placement check during manual application.
- Present a full-screen, zoomable PDF. The reader advances to a signature pad with a reading acknowledgement on the same screen. Each configured zone is signed separately; refusal and postponement are available.
- Append transparent handwritten images to the PDF without rasterizing its pages. The PDF engine accounts for page rotation and rejects PDFs that already contain a digital signature dictionary.
- Return to the document list after signing. Preview signed output, share it through Android, print it, or save it through a document provider. A single PDF uses **Create document**; multiple PDFs use a selected folder.
- Reread each saved PDF and compare its SHA-256 digest with the local signed copy. Only a verified save removes the working copy from the list; failures leave it available. Removing a document or ending the workflow deletes application-managed copies, not the original import or an already exported PDF.

## Technology and architecture

| Area | Reviewed implementation |
| --- | --- |
| Platform | Native Android, Kotlin 2.2.20, Android Gradle Plugin 8.13.0, Java 17 target; minimum API 26, target/compile API 35 |
| Interface | Programmatic Android views in a single `MainActivity`; dedicated views for PDF zoom, zone placement and the signature pad; system-bar insets and orientation handling |
| PDF | Android `PdfRenderer` for preview; `pdfbox-android` 2.0.27.0 for image placement and multi-document print merging |
| State and files | JSON document/profile metadata in private `SharedPreferences`; imported and signed working PDFs in application-private storage; background single-thread executor for file work |
| Android integration | Storage Access Framework `content://` URIs, `FileProvider` sharing, `PrintManager` printing |

The workflow is local: document provider → private working copy → framing profile and zones → reading and signatures → signed PDF → share, print or verified export. Profiles persist after working documents are cleared. Legacy saved frames are migrated into profiles without a filename rule.

```mermaid
flowchart LR
    A[Android document provider] --> B[Private PDF copy]
    P[Reusable framing profile] --> B
    B --> C[Read and sign each zone]
    C --> D[Signed PDF]
    D --> E[Preview / share / print]
    D --> F[Provider export + SHA-256 reread]
```

## Protocols and engineering choices

Android's Storage Access Framework provides import and export access; Social Sign has no direct Microsoft Graph or OneDrive API integration. Android share intents expose temporary read access to selected PDFs through `FileProvider`. Printing uses the installed Android print service. SHA-256 verifies that an exported copy matches the local signed file; it does not authenticate the signer.

This architecture addresses repetitive placement on recurring forms, keeps document reading in the signing flow, preserves existing PDF text and pagination, and prevents an unverified export from silently clearing the working document.

## Validation boundaries and planned work

The described capabilities are present in the reviewed source; this documentation does not claim independent hardware qualification or regulatory certification. DOCX conversion is not built in: convert DOCX to PDF before import. Cloud-provider visibility, writing and printing depend on installed Android providers and services. The current print adapter writes the complete selected PDF or merged PDFs even if a print service requests a page subset.

The handwritten image and acknowledgement are not a certificate-backed electronic signature or a certified audit trail. The application does not independently prove signer identity or persist a separate evidentiary record for acknowledgement, refusal or postponement. Organizational privacy, retention and legal requirements need their own assessment.

**Experimental or future scope:** integrated DOCX conversion, direct cloud API synchronization, broader device/provider qualification and regulated-signature workflows are not operational features of version 1.10.

## Operational value and use cases

The application supports recurring administrative forms, document reading and touch-based signature collection in social care. Reusable placement reduces repeated setup without implying a measured time saving. See the [workflow and operational impact case study](docs/BUSINESS-IMPACT.md) for a representative process and evaluation criteria.

## Screenshots

These are real application screens captured on a Zebra TC22 with a fictional demonstration PDF. Tap an image for a full-size view. No service-user or customer document is shown.

| Home | Framing | Saved profile |
| --- | --- | --- |
| <a href="docs/screenshots/home.png"><img src="docs/screenshots/home.png" alt="Social Sign home screen" width="180"></a> | <a href="docs/screenshots/framing.png"><img src="docs/screenshots/framing.png" alt="PDF signature zone framing" width="180"></a> | <a href="docs/screenshots/profiles.png"><img src="docs/screenshots/profiles.png" alt="Reusable framing profile" width="180"></a> |
| **Document reading** | **Signature pad** | **Signed document actions** |
| <a href="docs/screenshots/reading.png"><img src="docs/screenshots/reading.png" alt="Full-screen PDF reading" width="180"></a> | <a href="docs/screenshots/signature.png"><img src="docs/screenshots/signature.png" alt="Reading acknowledgement and signature pad" width="180"></a> | <a href="docs/screenshots/signed-documents.png"><img src="docs/screenshots/signed-documents.png" alt="Signed PDF preview, share, print and save actions" width="180"></a> |

## Project status and availability

**Functional application; this repository is a documentation showcase, not a software distribution.** Source code, installers, executable builds, secrets and customer documents are not published here. No software license or permission to use the underlying application is granted by this showcase.

## Author

Developed by [EddyDoss](https://github.com/EddyDoss).
