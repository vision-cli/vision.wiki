1. Create a `vision` project:

```bash
vision project create myproject -r github.com/lukestratta/myproject -b master
```

2. Create services within the vision project

```bash
vision service create --namespace ( -n ) <namespace-of-service> <service-name>
```

For example:

```bash
vision project create vision-blog -r github.com/vision-corp/vision-blog -b master

cd vision-blog

vision service create -n auth user

vision service create -n content management
```

<img width="262" alt="vision-tree-structure" src="https://github.com/vision-cli/vision/assets/91621852/6c6ba087-e68f-4f60-9c64-44f77d89f720">
