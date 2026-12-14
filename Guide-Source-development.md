# Source development

```bash
npm ci --legacy-peer-deps --ignore-scripts
npm run type-check
npm test
npm run build
npm pack
```

CI checks locked dependencies, tests, build and package artifacts. Publication is a separate workflow (publish.yml) using npm Trusted Publishing when configured. See [LICENSE](https://github.com/TejaratShayan/nest-exception/blob/main/LICENSE) (MIT). Issues: [GitHub](https://github.com/TejaratShayan/nest-exception/issues).

---
[Home](https://github.com/TejaratShayan/nest-exception/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-exception/wiki/API-Index)
