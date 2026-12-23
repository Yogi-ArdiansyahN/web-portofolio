---
title: "Hospital Information System (SIMRS)"
title_id: "Sistem Informasi Rumah Sakit (SIMRS)"
role: "Fullstack Web Dev"
scope: "Medical master data, pharmacy workflows, and interunit distribution"
scope_id: "Data master medis, alur farmasi, dan distribusi antarunit"
experience: "PT. Mobilus Interactive"
platform: ["Web App"]
tech_stack: ["PHP", "Laravel", "Inertia.js", "React", "TypeScript", "Git"]
---

## Overview
A hospital information system being migrated from a legacy application to Laravel. The system supports medical master data, pharmacy operations, and interunit distribution.

## Problem
* Medical and pharmacy master data require consistent validation across different entities.
* Legacy pharmacy workflows need to be migrated while preserving existing operational data.
* Stock requests, issuance, and receipts need to remain coordinated across hospital units.
* Pharmacy stock counts and reconciliation require consistent handling of physical stock and recorded balances.

## My Contributions
* Improved medical and pharmacy master-data validation, including unique values, automatic codes, and localized validation messages.
* Migrated interunit request, issuance, receipt, and stock mutation workflows for pharmacy and other hospital units.
* Migrated pharmacy front-desk and sales workflows, including stock reservation and batch deduction.
* Migrated stock opname and reconciliation workflows for pharmacy, warehouse, and satellite units.
* Added routing and database tests for pharmacy workflows, and feature tests for master-data validation.

## Technical Highlights
Laravel controllers and repositories support pharmacy workflows against existing hospital data. Stock distribution separates reservation from physical batch deduction, while stock opname records count differences and reconciliation.

## Ringkasan
Sistem informasi rumah sakit yang sedang dimigrasikan dari aplikasi lama ke Laravel. Sistem mendukung data master medis, operasional farmasi, dan distribusi antarunit.

## Masalah
* Data master medis dan farmasi membutuhkan validasi yang konsisten pada berbagai jenis data.
* Alur farmasi dari sistem lama perlu dimigrasikan dengan tetap mempertahankan data operasional yang ada.
* Permintaan, pengeluaran, dan penerimaan stok perlu terkoordinasi antarunit rumah sakit.
* Penghitungan dan rekonsiliasi stok farmasi membutuhkan penanganan yang konsisten antara stok fisik dan catatan sistem.

## Kontribusi Saya
* Meningkatkan validasi data master medis dan farmasi, termasuk nilai unik, kode otomatis, dan pesan validasi berbahasa Indonesia.
* Memigrasikan alur permintaan, pengeluaran, penerimaan, dan mutasi stok antarunit farmasi serta unit rumah sakit.
* Memigrasikan alur front desk dan penjualan farmasi, termasuk reservasi stok dan pengurangan stok berdasarkan batch.
* Memigrasikan alur stock opname dan rekonsiliasi untuk unit farmasi, gudang, dan satelit.
* Menambahkan pengujian rute dan database untuk alur farmasi serta pengujian fitur untuk validasi data master.

## Sorotan Teknis
Controller dan repository Laravel mendukung alur farmasi menggunakan data rumah sakit yang sudah ada. Distribusi stok memisahkan reservasi dari pengurangan stok fisik per batch, sedangkan stock opname mencatat selisih penghitungan dan rekonsiliasi.
