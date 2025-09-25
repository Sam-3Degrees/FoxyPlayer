# URGENT: Fix pCloud API Abuse in HeuristicDiscovery

**Objective**
Critical bug: HeuristicDiscovery.kt recursively scans user's entire pCloud storage from root directory, making hundreds of unnecessary API calls. App scans books, fonts, documents, build files instead of just music. Replace recursive root scanning with targeted music folder discovery using contenttype filtering. Fix path handling mixing local Android paths with pCloud API paths.

**Implementation Notes**

* Follow test-driven development approach
* Keep all domain code in single file for AI context optimization
* Use existing codebase patterns and conventions

**Definition of Done**

* Tests written and passing
* Core functionality implemented
* Integration validated with existing systems
* Code review completed
