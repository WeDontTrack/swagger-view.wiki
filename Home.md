# Welcome to the swagger-view Wiki

`swagger-view` is a privacy-centric, high-performance Visual Studio Code extension designed for seamless previewing and management of API specifications. It allows developers to visualize Swagger 2.0 and OpenAPI 3.x files directly within their workspace while maintaining a strict "no tracking" policy.

### Quick Navigation
[[Core-Features]] 
* Learn about the preview and cleanup tools.
* Technical overview of the service-oriented structure.
* Our commitment to the "WeDontTrack" mission.
* How to build, install, and contribute.

### Core Philosophy
1. Privacy First: All rendering is done locally using an embedded Swagger UI with zero external callbacks.
2. Performance: Optimized with 400ms debounced updates and multi-layered caching (MD5 hashing and LRU caches).
3. Maintainability: Refactored to adhere to SOLID principles to ensure a robust and extensible codebase.