# Pack delivery configuration

`resource_pack.auto_send` offers the built-in version-selected pack on join. `required` controls whether the offered pack is required. `notify_admins` enables setup notices. The bundled auto-send value is false. This file does not supply a custom URL or SHA; see [[Resource-Pack]] for delivery, models, merging, and Bedrock setup.

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `resourcepack.yml`

```yaml
resource_pack:
  auto_send: false
  required: false
  notify_admins: true
```
