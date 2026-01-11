### ecs_deploy

ecspressso + github actionsでデプロイを行うサンプル

#### ディレクトリ構成

```
ecs/
├── module-a/
│   ├── ecspresso.tmpl.yml
│   ├── taskdef.json
│   └── env/
│       ├── dev.env
│       ├── stg.env
│       └── prod.env
│
├── module-b/
│   ├── ecspresso.tmpl.yml
│   ├── taskdef.json
│   └── env/
│       ├── dev.env
│       ├── stg.env
│       └── prod.env
│
└── .github/
    └── workflows/
        └── deploy-ecs.yml
```