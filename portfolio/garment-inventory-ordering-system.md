---
title: "Garment Inventory & Ordering System (SIPG)"
title_id: "Sistem Inventaris & Pemesanan Garmen (SIPG)"
role: "Fullstack Web Dev"
scope: "Inventory tables, partner API, and sales search"
scope_id: "Tabel inventaris, API mitra, dan pencarian penjualan"
experience: "PT. Mobilus Interactive"
platform: ["Web App", "Mobile App"]
featured: true
displayOrder: 4
tech_stack: ["PHP", "CodeIgniter", "MySQL", "jQuery", "Java", "Git"]
---

## Overview
A web and Android system for garment operations, including raw materials, finished goods, orders, shipping, returns, and payments. The system also provides an API for partner transactions.

## Problem
* Large inventory, order, payment, and master-data lists need server-side processing.
* Repeated transaction queries can slow down the partner API.
* Sales records need to be searchable by shipment tracking number on mobile.

## My Contributions
* Converted inventory, vendor material stock, order, payment, and master-data tables to server-side DataTables.
* Added newest-first sorting and corrected the response format for material master tables.
* Reduced repeated queries in the partner API by fetching transactions together and grouping them by type and reference.
* Added tracking numbers to sales lists and implemented tracking-number search for online and offline store sales on Android.
* Grouped master-data navigation into a single sidebar dropdown.

## Technical Highlights
CodeIgniter controllers provide server-side data for DataTables. The partner API fetches related transactions in one query and groups them by type and reference. The Java-based Android sales interface supports tracking-number search.

## Ringkasan
Sistem web dan Android untuk operasi garmen yang mencakup bahan baku, barang jadi, pesanan, pengiriman, retur, dan pembayaran. Sistem juga menyediakan API untuk transaksi mitra.

## Masalah
* Daftar inventaris, pesanan, pembayaran, dan data master yang besar membutuhkan pemrosesan di server.
* Kueri transaksi yang berulang dapat memperlambat API mitra.
* Catatan penjualan perlu dapat dicari berdasarkan nomor resi di aplikasi mobile.

## Kontribusi Saya
* Mengonversi tabel inventaris, stok bahan vendor, pesanan, pembayaran, dan data master ke DataTables server-side.
* Menambahkan urutan data terbaru lebih dulu dan memperbaiki format respons pada tabel master bahan.
* Mengurangi kueri berulang pada API mitra dengan mengambil transaksi sekaligus dan mengelompokkannya berdasarkan jenis serta referensi.
* Menambahkan nomor resi pada daftar penjualan dan pencarian berdasarkan nomor resi untuk penjualan toko online dan offline di Android.
* Mengelompokkan navigasi data master dalam satu dropdown sidebar.

## Sorotan Teknis
Controller CodeIgniter menyediakan data server-side untuk DataTables. API mitra mengambil transaksi terkait dalam satu kueri dan mengelompokkannya berdasarkan jenis serta referensi. Antarmuka penjualan Android berbasis Java mendukung pencarian nomor resi.
