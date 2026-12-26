---
title: Plugin Configuration
---

# Plugin Configuration

AstroBox uses `manifest.json` to describe and configure a plugin. A valid `manifest.json` must include the following fields (all fields are required):

| Field | Description | Example |
| --- | --- | --- |
| name | Plugin name | ExamplePlugin |
| icon | Plugin icon (local file only, relative path) | icon.png |
| version | Plugin version | 1.0 |
| description | Plugin description | This is an example plugin |
| author | Plugin author | Example Studios |
| website | Plugin website (can also be an open-source GitHub repository) | https://xxx.com |
| entry | Plugin entry JS file | entry.js |
| api_level | Plugin API level | 1 |
| permissions | List of permissions required by the plugin | ["lifecycle", "event"] |
| additional_files | List of additional files required by the plugin at runtime (all dependencies other than `manifest.json`, `main.js` (`entry`), and `icon.png` (`icon`) must be listed) | ["com.xx.xx.rpk", "12345.bin", "assets/show.png"] |
