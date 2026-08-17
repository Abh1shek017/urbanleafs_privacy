# 🌿 UrbanLeafs — Privacy Policy Web Page

A modern, responsive, and standalone Privacy Policy web document designed for **UrbanLeafs** (Business & Plant Nursery Management Platform). Built for seamless public hosting (e.g., GitHub Pages) to satisfy **Google Play Store** and **Apple App Store** developer compliance requirements.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Compliance Highlights](#-key-compliance-highlights)
- [Policy Structure](#-policy-structure)
- [UI/UX & Design Features](#-uiux--design-features)
- [Hosting on GitHub Pages](#-hosting-on-github-pages)
- [Customization Guide](#-customization-guide)
- [File Structure](#-file-structure)
- [License & Notice](#-license--notice)

---

## 🌟 Overview

This repository contains the official standalone Privacy Policy for **UrbanLeafs**, tailored specifically to its architecture:
- Multi-tenant data sandboxing (`factoryId` isolation)
- Role-based access control (Admin, Manager, Regular Staff)
- Real-time cloud synchronization via Firebase
- Zero data monetization or brokering promise

---

## 🛡️ Key Compliance Highlights

| Regulation / Store Policy | Compliance Implementation |
| :--- | :--- |
| **Google Play User Data Policy** | Comprehensive breakdown of runtime permissions (`CAMERA`, `CALL_PHONE`, `INTERNET`) and why each is required. |
| **Account & Data Deletion** | Clear, step-by-step instructions for users and administrators to request complete account deletion and data erasure. |
| **Multi-Tenancy Isolation** | Details how organizations and nurseries are strictly segregated via unique factory tenant identifiers. |
| **GDPR / CCPA / DPDP Readiness** | Clear disclosures regarding user rights (access, rectification, portability, erasure) and data retention. |
| **Children's Privacy** | Explicit B2B adult-only operational scope statement. |

---

## 📑 Policy Structure

The document is organized into 12 structured, easy-to-navigate sections:

1. **Overview & Scope** — Context of UrbanLeafs B2B operations and core privacy promise.
2. **Information We Collect** — Account credentials, inventory, worker logs, customer dues, expenses, and device diagnostics.
3. **Device Permissions & Why We Need Them** — Camera, Phone Dialer, and Internet permissions table.
4. **How We Use Information** — Real-time reporting, role enforcement, and synchronization.
5. **Multi-Tenancy Sandboxing & Isolation** — Tenant segregation and Firestore database partitioning.
6. **Third-Party Services & Infrastructure** — Google Firebase Authentication, Firestore, and Cloud Storage disclosures.
7. **Data Security & Storage Retention** — TLS encryption, access control, and data retention lifecycles.
8. **Your Rights & Data Control** — User rights for data access, rectification, portability, and erasure.
9. **Account & Data Deletion** — In-app deletion workflows and support resolution within 7 business days.
10. **Children's Privacy** — Under-13/18 protection notices.
11. **Changes to This Privacy Policy** — Versioning and update protocols.
12. **Contact Us & Grievances** — Official in-app support and administrator channels.

---

## 🎨 UI/UX & Design Features

- 🌓 **Dark / Light Theme Toggle**: Automatic detection of OS color scheme with manual toggle and `localStorage` state persistence.
- 📌 **Sticky Table of Contents**: Sidebar navigation that dynamically highlights the active section as you scroll (Desktop).
- 📱 **Fully Responsive Design**: Optimized layout across mobile phones, tablets, and desktop displays.
- 🖨️ **Print-Ready Stylesheet**: Strips navigation bars, theme toggles, and interactive elements when printing or saving as PDF.
- ⚡ **Zero Heavy Dependencies**: Pure Vanilla CSS and lightweight Google Fonts (`Plus Jakarta Sans`).

---

## 🚀 Hosting on GitHub Pages

You can host this Privacy Policy for free using GitHub Pages to generate a public URL for your Google Play Console:

### Step 1: Create a GitHub Repository
1. Push this folder to a GitHub repository (e.g., `privacy-policy` or `UrbanLeafs-Legal`).

### Step 2: Enable GitHub Pages
1. Go to your repository on GitHub.
2. Click on **Settings** &rarr; **Pages** (under "Code and automation").
3. Under **Build and deployment**:
   - **Source**: Select `Deploy from a branch`.
   - **Branch**: Select `main` (or `master`) and folder `/ (root)`.
4. Click **Save**.

### Step 3: Access Your Public Policy URL
Within 1–2 minutes, your privacy policy will be live at:
```text
https://<your-github-username>.github.io/<repo-name>/privacy-policy.html
```

> **Tip:** If you rename `privacy-policy.html` to `index.html`, the URL becomes cleaner:
> `https://<your-github-username>.github.io/<repo-name>/`

---

## ✏️ Customization Guide

To modify this document for your application or business updates:

- **Application Name / Branding**: Search and replace `UrbanLeafs` in `privacy-policy.html`.
- **Effective / Last Updated Date**: Update the meta badges in the hero section (lines ~712–714).
- **Support Channels**: Update the contact details in Section 12 (lines ~970–990).
- **Primary Theme Colors**: Adjust CSS custom properties in the `:root` block (lines ~13–41).

---

## 📁 File Structure

```text
Privacy Policy/
├── privacy-policy.html   # Complete, self-contained Privacy Policy web page
└── README.md             # Repository documentation and deployment guide
```

---

## 📄 License & Notice

This Privacy Policy template and web page layout are provided for **UrbanLeafs**. Ensure all disclosures accurately reflect your current production data collection, database rules, and third-party integrations.
