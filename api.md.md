# API Overview (Non-sensitive)

This document provides a high-level overview of Omnexa’s API architecture.
It is intended for internal reference and onboarding purposes only.

> ⚠️ Note: This document does NOT contain sensitive credentials, secrets, or internal tokens.

---

## API Philosophy

Omnexa APIs are designed to be:
- RESTful
- Scalable
- Tenant-aware
- Secure by default

Each request is scoped to a **specific tenant**, either by:
- Subdomain
- Token payload (tenantId)
- Middleware validation on the backend

---

## General API Structure

