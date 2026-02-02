# Changelog

All notable changes to AgriOS are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-02-01

Initial stable release of AgriOS.

### Core Modules

- **agrios_farmer** - Farmer profile and group management
  - Individual farmer records with demographic data
  - Farmer groups (cooperatives, associations, schemes)
  - Household composition tracking
  - Interaction logging and history

- **agrios_plot** - Plot and land parcel management
  - Plot registration with GPS coordinates
  - Crop and variety tracking
  - Area calculations
  - Land tenure documentation support

- **agrios_training** - Training program management
  - Training session administration
  - Attendance tracking
  - Certification management
  - Training reports and analytics

- **agrios_trade** - Trade and transaction management
  - Purchase transactions from farmers
  - Sales transactions to buyers
  - Quality grading
  - Payment tracking
  - Traceability records

- **agrios_kobo** - KoBoToolbox integration
  - Form synchronization
  - Data import workflows
  - Field mapping configuration
  - Scheduled sync jobs

- **agrios_theme** - AgriOS visual branding
  - Custom color scheme
  - AgriOS icons and imagery
  - Dashboard widgets

### Platform

- Built on Odoo 18 Community Edition
- PostgreSQL 14+ database support
- Docker deployment support
- Cloudpepper hosting compatibility

### Documentation

- Comprehensive user guides
- Implementation methodology
- Developer documentation
- API reference

---

*For detailed information about each release, see the [GitHub releases page](https://github.com/advanceinsight/AgriOS/releases).*
