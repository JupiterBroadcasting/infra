# Move docs.lol certificate renewal to HTTP-01

## Goal

Keep HedgeDoc and Paste on the existing Traefik instance, with automatic certificates that do not require a Cloudflare DNS credential. Leave the current Cloudflare DNS-01 resolver in place for every other router. This draft includes the proposed Traefik and HedgeDoc changes. Paste is not part of the diff and remains a preflight gate. Nothing has been deployed.

## Preflight

- Confirm both hostnames resolve consistently from independent public resolvers and that external port 80 reaches the intended Traefik instance. They are DNS-only records. Direct port-80 checks returned the expected HTTPS redirect, but that does not prove public DNS or ACME validation has finished settling.
- On `jb-core`, verify the running Traefik version, ports, Compose source, relevant router labels and existing ACME storage path. Identify the source of the Paste router; it is not defined in the checked-in Ansible config. If another proxy owns it, stop and determine that proxy's renewal path instead.
- Record the current public certificate serial/expiry and the expected HTTP response for both hosts. Back up the deployed definitions and existing ACME state privately. Do not copy credentials, keys, or ACME state into Git.
- Choose a short window where shared-proxy interruption is acceptable. Render the production Compose configuration for review and inspect a redacted diff. Do not run the entire core provisioning play just for this change.

## Proposed change

The draft adds these flags to the Traefik command list in [`ansible/group_vars/core.yaml`](../ansible/group_vars/core.yaml), reusing the existing mounted ACME directory:

```yaml
- --certificatesresolvers.docs-http.acme.httpchallenge.entrypoint=web
- --certificatesresolvers.docs-http.acme.storage=/letsencrypt/docs-http.json
```

Use the operator-approved ACME contact from managed configuration if one is set for this resolver. Keep the new state persistent and restricted to mode 0600. Do not overwrite the existing `acme.json`. Traefik supports the existing HTTP-to-HTTPS redirect with HTTP-01; Let's Encrypt must still be able to reach port 80.

The draft switches the HedgeDoc TLS router to `tls.certresolver=docs-http`. If preflight confirms Paste is on this instance, make the equivalent change in the source that defines that router. Leave host rules, service ports, application configuration, redirects, and all other resolver assignments unchanged.

## Deploy and verify

1. Review the rendered diff and confirm it changes only the new resolver and the intended routers, including the separately reviewed Paste change if needed. Recreate only the necessary services: Traefik for the static flags, and any router container whose Compose labels changed. No host reboot or database work.
2. Confirm successful issuance in Traefik logs and check the certificate actually **served** for each SNI name from outside the host. Expect a new trusted certificate with the right SAN and a later expiry; HTTP 200 alone is not enough since the previous certificate may still be served.
3. Verify HedgeDoc loads and its realtime connection works, Paste loads, and one representative unrelated HTTPS route still works. After issuance, check that the new ACME store is persistent and record the new expiry. If old-resolver logs still show retries for the previous certificates, handle that as separate cleanup. Do not edit or remove the shared certificate store during this rollout.

## Rollback

If either host shows a default/invalid certificate, fails application checks, or unrelated routes regress, restore the previous router labels and Traefik flags from the saved configuration and recreate only the affected services. Leave both ACME stores intact and verify that the previous valid certificates and application behavior return. Diagnose failed issuance before retrying; do not repeatedly recreate the proxy.

Reference: [Traefik HTTP-01 and redirects](https://doc.traefik.io/traefik/reference/install-configuration/tls/certificate-resolvers/acme/#httpchallenge).
