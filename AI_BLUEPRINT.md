# Johnorg — Bookins.io AI Application Blueprint

- **Organization:** Johnorg
- **Live Origin:** `https://johnorg.apps.bookins.io`
- **Web Template / Archetype:** `default` (Standard PermSet Member Portal (Default MEAN + Nginx))
- **Theme Palette:** `midnight_slate`
- **Generation Engine:** Bookins Role-Aware Archetype Compiler

---

## 1. Configured PermSet Generation Roles (No-Code Bookins Registry)

These roles are automatically registered on your Bookins.io client record (`collections.clients.permsetRoles`) and appear in **Bookins.io -> Add Permset -> Creation Mode** without requiring any code changes:

- **Member** (`roleKey: "member"`, policy: `self_enroll`): Standard origin-scoped member access.

---

## 2. Web Template Questionnaire Answers

- Default template configuration.

---

## 3. Uploaded Brand & Image Assets (`src/assets/uploads/`)

- No custom image assets uploaded at provisioning time (add images to `src/assets/uploads/`).

---

## 4. Assembled Application Specification Prompt

```text
Build a full-stack MEAN + Nginx web application for "Johnorg" (Organization: "Johnorg", Origin: https://johnorg.apps.bookins.io).

1. SELECTED WEB TEMPLATE & PURPOSE: Standard PermSet Member Portal (Default MEAN + Nginx)
   - Headline: Johnorg
   - Primary Goal: Hello this is test
   - Theme Palette: midnight_slate

2. TEMPLATE QUESTIONNAIRE ANSWERS:
   - Standard multi-role PermSet member portal configuration

3. PERMSET PROTOCOL ROLES & ACCESS CONTROL:
   Every user must hold a public amihuman humanity badge plus one of these origin-scoped private PermSets (https://johnorg.apps.bookins.io):
  1. Standard Origin-Scoped Member PermSet (roleKey: "member")

4. KEY FEATURES & WORKSPACE BEHAVIOR (/home & /api/records):
   - Public landing page with PermSet Member Login and /join self-enrollment
   - Protected /home member workspace with isolated MongoDB CRUD (/api/records)
   - Top-right Disclosed Credentials dropdown showing public amihuman + private origin PermSet

5. UPLOADED BRAND & IMAGE ASSETS (src/assets/uploads/):
  - None uploaded yet (use clean CSS vector badges and cards)
```
