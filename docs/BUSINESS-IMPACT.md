# Social Sign — Workflow and Operational Impact

[Back to project overview](../README.md)

## Problem statement

Social care professionals often prepare recurring documents that must be read and signed by service users or staff. Re-entering signature positions and handling paper copies adds administrative steps.

## Representative workflow

This is an illustrative workflow, not a record of a customer deployment.

1. Import one or more PDFs through Android's document picker.
2. Select a document in **Documents in progress**. A unique compatible filename rule may apply a saved framing profile on import; otherwise place the zones manually or choose any saved profile in the framing screen.
3. Let the service user read and zoom the PDF. On the signature screen, they acknowledge reading and draw their signature. Collect a professional signature in its own zone when configured.
4. Review the signed PDF in the document list, then share, print or save it. A verified save removes the working copy; a failed save leaves it available.

```mermaid
flowchart LR
    A[Provider PDF] --> B[Working copy and signature zones]
    P[Optional saved profile] --> B
    B --> C[Read, acknowledge and sign]
    C --> D[Signed PDF]
    D --> E[Preview, share or print]
    D --> F[Verified provider export]
```

## Operational capabilities and problems addressed

- Reusable page-relative zones reduce repeated framing of recurring forms.
- A case-insensitive filename substring rule can apply one compatible profile automatically; manual choice remains available.
- Full-screen reading, zoom and a signature pad keep the service-user journey on the same device.
- Signed PDF preview supports a placement check before export.
- Android provider-based import/export works with available local or cloud-backed providers, without a direct cloud API integration.
- SHA-256 rereading prevents an unverified export from clearing the local signed PDF.
- Removing working documents does not delete the original imported file or a verified export.

## Operational scope versus experiments

**Operational in the reviewed version 1.10 source:** PDF import, selection, framing profiles, service-user/professional zones, reading acknowledgement, handwriting capture, refusal/postponement states, PDF placement, signed preview, Android sharing/printing and verified saving.

**Not operational or not qualified:** in-app DOCX conversion, direct Microsoft Graph synchronization, certificate-backed signatures, certified audit trails and universal device/provider compatibility. These should not be inferred from the workflow.

## Limits and evaluation

The handwritten mark is an image embedded in a PDF, not independent proof of identity or a qualified electronic signature. The acknowledgement and refusal/postponement states do not form a separately certified evidence trail. Android provider capabilities affect import and export; the print adapter currently sends complete PDFs rather than honoring a requested page subset. Existing digitally signed PDFs are rejected for image placement to avoid invalidating them.

Evaluate with representative forms and devices: profile placement across layouts, ease of reading and signing, successful provider exports, print behavior, retention and privacy procedures. No fixed throughput or time-saving claim is made.

## Publication scope

This case study is documentation only. It contains no source code, executable, secret, configuration credential or customer information.
