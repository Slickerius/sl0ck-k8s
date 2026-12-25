# watchparty

Source: github.com/Slickerius/watchparty. Image: `ghcr.io/slickerius/watchparty:latest`, built by its CI.

Files: `ghcr-secret.yaml` and `basic-auth-secret.yaml` are SOPS-encrypted and applied by Flux. The TLS secret
`watchparty-tls` is written by the certbot deploy hook on vps-01 and is deliberately not in Git.

After a new image is pushed: `kubectl rollout restart -n watchparty deploy/watchparty`.
Videos are stored on vps-01 at the `videos` claim. Copy files in with `kubectl cp` or through the upload form.
