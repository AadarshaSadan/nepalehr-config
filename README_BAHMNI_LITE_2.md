# NepalEHR Config — Bahmni Lite 2.0 Branch

Updated fork of `NepalEHR/nepalehr-config` organized to run cleanly alongside **modern Bahmni Lite 2.0** (`Bahmni/bahmni-docker`) while keeping legacy **NepalEHR 0.89** references and **20 Nepal HMIS/DHIS2 dataset mapping JSONs** intact.

> **Branch:** `bahmni-lite-2.0` (`master` remains untouched matching upstream `NepalEHR/nepalehr-config`).

---

## What's Inside

| Path | Purpose |
| :--- | :--- |
| `bahmni-lite-2.0/` | Tested Bahmni Lite 2.0 configuration baseline (`masterdata/`, `openmrs/`, `print-templates/`, including `v2/` apps & `command-palette/`). |
| `docker-compose.nepalehr.yml` | Docker Compose override to mount `bahmni-lite-2.0/` into `Bahmni/bahmni-docker/bahmni-lite` with `TZ=Asia/Kathmandu`. |
| `dhis2/` | **20 legacy Nepal HMIS / DHIS2 dataset JSON mappings** (Safe Motherhood, OPD, Hospital Summary, Indoor Services, Inpatient Morbidity, TB, HIV, Lab, etc.) preserved as a blueprint for DHIS2 `2.41` integration. |
| `openmrs/` | Legacy NepalEHR 0.89 reference configs (`apps/`, `i18n/`, `nepalehr standard templates/`, etc.) — port selectively rather than dropping directly onto Bahmni 2.0. |

---

## Quick Start (Docker)

```bash
# 1. Clone official Bahmni Docker + this fork
git clone --depth 1 https://github.com/Bahmni/bahmni-docker.git
git clone -b bahmni-lite-2.0 https://github.com/AadarshaSadan/nepalehr-config.git

# 2. Set Nepal timezone in Bahmni Lite .env
cd bahmni-docker/bahmni-lite
sed -i 's/TZ=UTC/TZ=Asia\/Kathmandu/' .env

# 3. Start Bahmni Lite 2.0 (EMR profile) with this config
NEPALEHR_CONFIG_PATH="$(pwd)/../../nepalehr-config" \
  docker compose --env-file .env \
  -f docker-compose.yml \
  -f ../../nepalehr-config/docker-compose.nepalehr.yml up -d
```

### Default URLs & Login
- **Bahmni Home:** `https://localhost/bahmni/home/`
- **Clinical:** `https://localhost/bahmni/clinical/`
- **Registration:** `https://localhost/bahmni/registration/`
- **Appointments:** `https://localhost/appointments/`
- **Implementer Interface:** `https://localhost/implementer-interface/`
- **FHIR R4 Metadata (for DHIS2 integration):** `https://localhost/openmrs/ws/fhir2/R4/metadata`
- **Default Login:** `superman` / `Admin123`

*(Note: First startup imports the MySQL seed dump inside `openmrsdb`, so OpenMRS/FHIR R4 returns `503` for a few minutes until the import finishes.)*

---

## Compatibility Notes (0.89 → Bahmni Lite 2.0)

- **Added in 2.0:** `command-palette/` and `v2/` subdirectories inside `home/`, `clinical/`, and `registration/`.
- **Legacy 0.89 only (not auto-mounted in Lite):** `adt/`, `orders/`, `incidentReporting/`, `beanshell/`, `openerp/`, `openelis/`, `playbooks/`, `scripts/vagrant-*.sh`, `offline/`.
- **Next steps:**
  1. Adapt Nepal branding, `openmrs/i18n/` labels, and address hierarchy into `bahmni-lite-2.0/openmrs/`.
  2. Adapt priority clinical forms (e.g. NCD / Mental Health / NMRTS) using Bahmni Lite's Implementer Interface.
  3. Map Bahmni FHIR R4 / REST outputs into DHIS2 `2.41` using `dhis2/` JSONs as reference.
