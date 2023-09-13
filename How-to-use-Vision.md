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

vision service create -n auth user-auth

vision service create -n content content-management
```

<img width="261" alt="Screenshot 2023-09-13 at 17 04 09" src="https://github.com/vision-cli/vision/assets/91621852/1a005dac-51b9-423f-a4a7-70bcc0c44e91">

