---
title: Project Structure
---
After creating the project, you will see the following file structure:

```bash
.
├── README.md
├── manifest.json
├── node_modules
│   ├── ...
├── package.json
├── pnpm-lock.yaml
├── rspack.config.ts
├── icon.png
├── src
│   └── index.ts
└── tsconfig.json
```

- `manifest.json`: Plugin configuration file. See [Plugin Configuration](../manifest) for details; it is automatically copied to `dist` after building.
- `icon.png`: Plugin icon; automatically copied to `dist` after building.
- `rspack.config.ts`: Rspack configuration file. See the [official documentation](https://rspack.rs/config/) for details.
- `tsconfig.json`: TypeScript configuration file. See the [official documentation](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html) for details.
- `src/index.ts`: Plugin entry TypeScript file.
