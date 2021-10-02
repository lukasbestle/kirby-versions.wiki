You can customize the permissions for each role individually by creating a [user blueprint](https://getkirby.com/docs/guide/users/permissions#role-based-permissions-in-user-blueprints). The Versions plugin provides the following permissions that you can individually enable or disable:

```yaml
title: Editor
permissions:
  lukasbestle.versions:
    access: true
    create: true
    delete: true
    deploy: true
    export: true
```

If you want to allow read access but no changes, you can set the permissions like this:

```yaml
title: Editor
permissions:
  lukasbestle.versions:
    *: false
    access: true
```

You can also entirely disable the Versions view:

```yaml
title: Editor
permissions:
  lukasbestle.versions: false
```

If permissions are not configured at all, the user will have full permissions for every feature the plugin provides.
