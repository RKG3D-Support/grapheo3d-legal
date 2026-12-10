---
layout: page
title: Privacy Policy
---

**Last updated:** December 2026

## 1. Who we are

Grapheo 3D ("the Application") is a desktop application for Windows published by **RKG3D** ("the developer"), which is also the data controller for the limited processing described below.

Contact: support.rkg3d@gmail.com

---

## 2. Summary

- The Application processes your files **locally**. It has no account system, no analytics, and no telemetry.
- The Application never sends data automatically. The only data it can send is a **diagnostic report after a technical issue, and only if you approve it**.
- The Application stores a minimal usage indicators locally on your device (see section 6) and never transmits them.
- The Application contacts the Microsoft Store to check for updates (see section 7).

---

## 3. Diagnostic reports

### When a report is offered

When the Application detects a recognizable technical issue, it may offer to send a diagnostic report. Each report requires your separate approval. Nothing is sent if you decline, and declining has no effect on the Application.

### What a report contains

- Timestamp (UTC)
- Application name and version
- Runtime, operating system, and system architecture
- Error origin, exception type, and exception message
- Exception stack trace
- List of modules (assemblies) loaded by the Application

An automatic filter attempts to remove file paths and user names from the text fields before the report is created. It cannot guarantee that no personal information remains, for example if an error message happens to quote a file name. Reports do not contain the files you process, your name, your email address, or any device identifier.

### What you see before sending

The Application shows you a preview of the report. The preview does **not** include the stack trace and the list of loaded modules. **By approving the submission, you authorize the sending of the complete report, including these two fields.**

### Report identifier

Each report receives a random identifier, displayed to you when the report is submitted. It is generated for that report only and is not linked to you or your device. 
You can find the identifiers of all your submitted reports at any time in the Sent Reports page. This page also provides a template to request the early deletion of a report (see section 4).

### Security, storage, and location

- The report is **encrypted on your device before it is sent**. The key needed to read it is held only by the developer, so the storage provider only holds encrypted data.
- The encrypted report is stored using Cloudflare (Workers and R2) in the European Union jurisdiction.
- Your IP address is necessarily visible to Cloudflare when your device connects to the server, and may be used by Cloudflare to deliver and protect the service (for example against abuse). The developer does not record it and it is not part of the report. Cloudflare's own handling is described in its privacy policy.
- Only the developer can access and decrypt reports. They are used solely to diagnose and fix technical issues in the Application.

### Legal basis and retention

The processing is based on your **consent** (Article 6(1)(a) GDPR), given each time you approve a report.

Reports are automatically deleted after **90 days** at most, and earlier once the issue is resolved. Copies downloaded by the developer for analysis are deleted on the same schedule.

---

## 4. Your rights

Under the GDPR you may request access to, or deletion of, a report you submitted, and you may withdraw your consent at any time by choosing not to approve further reports.
You can find all your submitted report identifiers in the **Sent Reports** page, which also allows you to initiate an early deletion request by email. Because reports are not linked to an identity, **please include the report identifier** in your request so that the developer can find it. Requests are answered within one month.

You also have the right to lodge a complaint with your data protection authority.

---

## 5. Support and feedback emails

The Application can open a pre-filled message in your default email application. It contains only a template and, depending on the template, the Application version, runtime, operating system, and architecture. Nothing is sent automatically: you can read, edit, or delete the message before sending it yourself.

If you send a message, the developer receives your email address and the content of your message, which are used only to reply to you and are kept only as long as needed to handle your request. Your email provider handles the message under its own privacy policy. Please avoid including unnecessary personal information.

---

## 6. Data stored locally on your device

The Application stores some information locally on your device. None of it is transmitted to the developer or to any third party, except as described in section 3 for diagnostic reports you approve.

**Settings and preferences.** The Application stores the data it needs to work, such as your default settings and preferences.

**Sent reports list.** The Application keeps the identifiers and submission dates of the diagnostic reports you have sent, so that you can find them in the Sent Reports page and request their deletion (see section 4). Entries are automatically removed from this list after 90 days, which matches the retention period of reports.

**Review suggestion.** To decide whether to suggest rating the Application on the Microsoft Store, the Application stores the date of first launch, the number of successful conversions, the date of last activity, the date of the last technical issue, the date the suggestion was last displayed, and your choice if you ask not to see it again. These indicators are not linked to your identity and are never transmitted.

This data is deleted when you uninstall the Application. If you choose to rate the Application, the review is handled entirely by the Microsoft Store (see section 7).

---

## 7. Third parties

**Cloudflare.** hosts the diagnostic report storage as a processor acting on the developer's instructions. Data may be processed under Cloudflare's data protection terms, including its safeguards for transfers outside the European Union. See [Cloudflare's privacy policy](https://www.cloudflare.com/privacypolicy/).

**Microsoft Store.** The Application queries the Microsoft Store to check for updates, which exposes your IP address and the Application's identity to Microsoft. When you download the Application through the Store, Microsoft may also collect diagnostic and purchase data. 
If you choose to rate the Application, the rating dialog or Store page is provided by Microsoft, and your review is published under your Microsoft account according to Microsoft’s privacy statement.
These processing activities are governed by [Microsoft's privacy statement](https://privacy.microsoft.com) and are outside the Application's control.

**Local components.** The Application relies on open-source components that run entirely on your device and do not send your files or any data to their developers. Their licenses are listed in the Application’s "Licenses & Legal Notices" page.

---

## 8. Children

The Application is not directed at children. It does not knowingly collect information from anyone under 15.

---

## 9. Changes to this policy

Changes will be posted at this URL, and the "Last updated" date above will be updated. Material changes will also be announced in the Application's release notes.