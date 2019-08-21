# Couchbase key mappings

## Static rules:
- `objectClass` -> `oc`

## Dynamic rules:
We use `_` as marker since luckily it's not used in current schema:

### Drop prefix
- `gluu` -> ``
  Example: `gluuAttributeType` -> `attr_t`
- `oxAuth` -> ``
  Example`oxAuthAppType` -> `app_t`

### Shortcuts with markers
- `Group` -> `_g`
- `Type` -> `_t` (we have a lot of `Type`, so keep it 2 chars shorter seems to worth it)
  Examples
  - `oxAuthLogoutSessionRequired` -> `logoutSessionRequired`

### Shortcuts without markers
- `Request` -> `Req`
- `Response` -> `Resp`
- `Attribute` -> `Attr`