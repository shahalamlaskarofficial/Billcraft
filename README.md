# BillCraft — Offline Android Bill & Receipt Generator

A complete, 100% offline Android billing, invoicing, and receipt application built with **Kotlin**, **Jetpack Compose (Material 3)**, **Room Database**, **DataStore**, and **Android PdfDocument**.

## Features
- **Dashboard**: Live Total Sales, Paid, and Pending statistics with quick actions and recent documents.
- **Invoice & Receipt Generator**: Multiple line items, quantities, rates, item-level & extra discounts, and automatic numbering.
- **GST & Non-GST Billing**: Supports Non-GST, intra-state **CGST + SGST** (50/50 split), and inter-state **IGST** with exact `BigDecimal` calculations.
- **PDF Engine**: Generates professional A4 Invoices (*Classic Navy*, *Modern Minimal*, *Executive Slate*) and compact Receipts with business logo, GSTIN, bank details, and signature.
- **PDF Actions**: In-app `PdfRenderer` preview, Share, Print (`PrintManager`), and Save to device storage.
- **Clients & Catalogue**: Local Room database for customers and products/services.
- **Offline Backup & Restore**: Export and import all data as a single local JSON file.
- **Themes**: Light, Navy Dark, and System themes.

## Tech Stack
- **Language**: Kotlin 2.0
- **UI**: Jetpack Compose + Material 3
- **Database**: Room + KSP
- **Preferences**: Jetpack DataStore
- **PDF**: Android `PdfDocument` & `PdfRenderer`
- **CI/CD**: GitHub Actions (JDK 17 + Gradle 8.7)

## How to Build the APK (GitHub Actions)
1. Open the **Actions** tab in this repository.
2. Select **Build BillCraft APK** and wait for the workflow to complete (or tap **Run workflow**).
3. Scroll down to **Artifacts** and download **`BillCraft-Debug-APK`**.
4. Extract the downloaded ZIP and install `app-debug.apk` on your Android device.

## Developer
**Shahalam Laskar**  
Email: shahalamlaskar.official@gmail.com
