# ABSENSI HMTEFTUNP

`Member attendance · web and Android`

ABSENSI HMTEFTUNP separates learning the check-in process from recording attendance as an authenticated member.

**Technology:** Flutter · Dart · Supabase · PostgreSQL · Python API

## What you can do

**Local educational mode** lets someone rehearse attendance without a member account. It is not a substitute for a backend-verified member check-in.

**Member mode** includes registration, authentication, schedules, attendance workflows and member statistics. QR and location inputs support verification where the client and device permit it.

| Client | Implemented verification inputs |
| --- | --- |
| Web | Browser QR scanning and browser location integration, subject to browser permissions. |
| Android | Native handlers for QR scanning, QR image import and location acquisition, connected to Flutter through platform channels. |

## How it fits together

Flutter presents the member and practice flows. The authenticated path uses Supabase for identity, a Python API for member operations and PostgreSQL for persistent records. The practice path does not require production credentials.

## Development status

Documented application version: **1.0.1+4**. The platform notes describe implemented paths, not device test results. No member identities, attendance records or operational configuration are included.

## Screenshots

No screenshots have been cleared for public display.

---

Developed by [Afriansyah](https://github.com/simplewebid). The application source is privately maintained; this repository contains portfolio documentation only.
