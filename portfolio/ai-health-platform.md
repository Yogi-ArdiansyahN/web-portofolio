---
title: "AI-Based Digital Health Platform (PKDA)"
title_id: "Platform Kesehatan Digital Berbasis AI (PKDA)"
role: "Fullstack Web Dev"
scope: "Health summary sharing, notifications, voice, and profile experience"
scope_id: "Berbagi ringkasan kesehatan, notifikasi, percakapan suara, dan pengalaman profil"
experience: "PT. Mobilus Interactive"
platform: ["Web App", "Mobile App"]
featured: true
displayOrder: 2
tech_stack: ["TypeScript", "React", "Expo", "Ruby on Rails", "Web Push", "Git"]
---

## Overview
A web and mobile health platform for health summaries, consultations, and nutrition guidance. Users can share health information with their care team and receive notifications.

## Problem
* Health summaries need different sharing modes for one-time and ongoing access.
* Eligible patients need to register for browser notifications.
* Guest history needs to remain specific to the feature being used.
* Health profile and voice features need to work across different screen sizes and audio devices.

## My Contributions
* Implemented health summary sharing options for one-time and ongoing access across the web interface and backend.
* Extended the backend sharing flow to resolve an initial snapshot or updated health information according to the selected mode.
* Implemented browser push subscription and cancellation flows, and updated backend eligibility for patients receiving wound care.
* Added microphone and speaker selection to the web voice feature, including microphone switching and fallback when a device disconnects.
* Improved health profile editing and responsive navigation across profile settings.
* Fixed guest history loading for nutrition checking and grocery planning.
* Maintained translations and tests for sharing, notifications, and voice interactions.

## Technical Highlights
The React interface connects to Ruby on Rails services for health summary sharing and notification subscriptions. Voice controls use WebRTC to switch microphone tracks, while tests cover key sharing, notification, and audio-device behavior.

## Ringkasan
Platform kesehatan berbasis web dan mobile untuk ringkasan kesehatan, konsultasi, dan panduan gizi. Pengguna dapat berbagi informasi kesehatan dengan tim perawatan dan menerima notifikasi.

## Masalah
* Ringkasan kesehatan membutuhkan pilihan berbagi sekali pakai dan akses berkelanjutan.
* Pasien yang memenuhi ketentuan perlu dapat mendaftarkan notifikasi browser.
* Riwayat pengguna tamu perlu tetap sesuai dengan fitur yang sedang digunakan.
* Fitur profil kesehatan dan percakapan suara perlu digunakan pada berbagai ukuran layar dan perangkat audio.

## Kontribusi Saya
* Menerapkan pilihan berbagi ringkasan kesehatan sekali pakai dan berkelanjutan pada antarmuka web dan backend.
* Mengembangkan alur backend untuk menampilkan snapshot awal atau informasi kesehatan terbaru sesuai mode berbagi yang dipilih.
* Menerapkan pendaftaran dan pembatalan langganan push di browser, serta memperbarui ketentuan backend bagi pasien perawatan luka.
* Menambahkan pilihan mikrofon dan speaker pada fitur percakapan suara di web, termasuk pergantian mikrofon dan fallback saat perangkat terputus.
* Mengembangkan pengalaman pengeditan profil kesehatan dan navigasi responsif pada pengaturan profil.
* Memperbaiki pemuatan riwayat pengguna tamu pada fitur pemeriksaan nutrisi dan perencanaan belanja.
* Memelihara terjemahan dan pengujian untuk alur berbagi, notifikasi, dan perangkat audio.

## Sorotan Teknis
Antarmuka React terhubung dengan layanan Ruby on Rails untuk berbagi ringkasan kesehatan dan langganan notifikasi. Kontrol suara menggunakan WebRTC untuk mengganti track mikrofon, sementara pengujian mencakup alur berbagi, notifikasi, dan perangkat audio.
