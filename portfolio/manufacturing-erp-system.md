---
title: "Manufacturing ERP System (SEM)"
title_id: "Sistem ERP Manufaktur (SEM)"
role: "Fullstack Web Dev"
scope: "Supplier portal, procurement review, master data, and inventory enhancements"
scope_id: "Portal pemasok, review pengadaan, data master, dan peningkatan inventaris"
experience: "PT. Mobilus Interactive"
platform: ["Web App"]
tech_stack: ["TypeScript", "Angular", "RxJS", "Playwright", "Java", "Spring Boot", "MySQL", "Bootstrap", "Git"]
---

## Overview
Supports manufacturing operations through procurement, inventory, bill of materials, production, and vendor portal modules. The system includes automated tests to keep critical flows stable when the frontend changes.

## Problem
Frontend changes could break critical flows, so the E2E suite had to follow the module structure.

## My Contributions
* Built ERP modules in the Angular frontend for currency and exchange rate master data, data search, and HTTP response handling.
* Designed Playwright E2E flows with fixtures and mock data for authentication, the supplier portal, Bill of Materials, and quality control reports.
* Kept E2E tests in sync with frontend structure changes so critical flows could still be re-run.
* Built the supplier self-service portal: email or user ID login, registration for domestic and overseas suppliers, and a profile covering basic info, contacts, addresses, documents, multiple bank accounts, and product/service categories.
* Implemented the procurement review and account activation workflow, including a return-to-maker amendment mode and 30-day activation token expiry.
* Added RIC master data management and RIC validation during supplier registration.
* Extended inventory and procurement modules with searchable item lookup, location-aware summary cards, and in-browser attachment preview and download.

## Technical Highlights
Fixtures are separated from specs so each module owns its Playwright E2E flows. Business flows were mapped manually before writing the tests. Supplier portal flows span an Angular frontend and a Spring Boot backend, with profile data, bank accounts, and categories synchronized through master APIs.

## Ringkasan
Mendukung operasi manufaktur melalui modul pengadaan, inventaris, bill of materials, produksi, dan portal vendor. Sistem mencakup pengujian otomatis untuk menjaga alur penting tetap stabil saat frontend berubah.

## Masalah
Perubahan frontend dapat merusak alur penting, sehingga rangkaian E2E harus mengikuti struktur modul.

## Kontribusi Saya
* Membangun modul ERP di frontend Angular untuk data master mata uang dan kurs, pencarian data, serta penanganan respons HTTP.
* Merancang alur E2E Playwright dengan fixture dan data tiruan untuk autentikasi, portal pemasok, Bill of Materials, dan laporan kendali mutu.
* Menjaga E2E tetap sinkron dengan perubahan struktur frontend agar alur penting dapat dijalankan ulang.
* Membangun portal mandiri pemasok: login dengan email atau user ID, registrasi pemasok domestik dan luar negeri, serta profil berisi info dasar, kontak, alamat, dokumen, multi rekening bank, dan kategori produk/jasa.
* Menerapkan alur review pengadaan dan aktivasi akun, termasuk mode amendment return-to-maker dan masa berlaku token aktivasi 30 hari.
* Menambahkan pengelolaan data master RIC dan validasi RIC saat registrasi pemasok.
* Memperluas modul inventaris dan pengadaan dengan pencarian item, summary card dinamis per lokasi, serta preview dan unduh lampiran di browser.

## Sorotan Teknis
Fixture dipisahkan dari spesifikasi sehingga setiap modul memiliki alur E2E Playwright sendiri. Alur bisnis dipetakan secara manual sebelum pengujian ditulis. Alur portal pemasok membentang di frontend Angular dan backend Spring Boot, dengan data profil, rekening bank, dan kategori disinkronkan melalui API master.
