# Couchbase key mappings

### Static rules:
- `objectClass` -> `oc`

### Dynamic rules:
We use `_` as marker since luckily it's not used in current schema:
- `oxAuth` -> ``
  Examples
  - `oxAuthAppType` -> `appType`
  - `oxAuthLogoutSessionRequired` -> `logoutSessionRequired`
- `Request` -> `_req`
- `Response` -> `_resp`