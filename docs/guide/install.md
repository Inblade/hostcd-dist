# hostcd — install

hostcd is two binaries managed by systemd: `hostcd-server` (one per fleet) and `hostcd-agent` (one per managed host). Linux with systemd is required. The supported host families are Ubuntu/Debian and RHEL/Rocky.

## Install the control plane

Run on the machine that will be your control plane (needs root for the systemd unit):

```sh
curl -fsSL https://github.com/Inblade/hostcd-dist/releases/latest/download/install.sh \
  | sudo env HOSTCD_RELEASE_BASE=https://github.com/Inblade/hostcd-dist/releases/latest/download \
    sh -s -- server
```

The installer downloads the signed binary, **verifies it** against the release `SHA256SUMS` (and cosign provenance when cosign is installed), installs the `hostcd-server` systemd unit, and generates `/etc/hostcd/server.env` with a random admin password and a shared agent-enrolment token. By default the server listens on `127.0.0.1:8080` — put TLS or a reverse proxy in front, or pass `-tls-cert`/`-tls-key`, before exposing it.

Open the UI and sign in as `admin` with the generated password (read it from `/etc/hostcd/server.env`).

### Verify the installer before running it

`curl | sh` trusts the download. To check `install.sh` first, verify it against the offline release key. The maintainer signs each release's `SHA256SUMS` with that key outside GitHub, so this check holds even if the repository, its CI or a token were compromised. It needs only OpenSSL 3:

```sh
HOSTCD_VERSION=v0.3.32   # the release to install (pinned to the latest on hostcd.dev)
B=https://github.com/Inblade/hostcd-dist/releases/download/$HOSTCD_VERSION
curl -fsSLO "$B/install.sh" -fsSLO "$B/SHA256SUMS" -fsSLO "$B/SHA256SUMS.sig"
cat > hostcd-release.pem <<'EOF'
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAcMLwwVoobSQFWTG77NbPYyL7EzheqN7OyuExOKsW1SY=
-----END PUBLIC KEY-----
EOF
{ printf 'hostcd-release-sums-v1\n'; cat SHA256SUMS; } > sums.msg
base64 -d < SHA256SUMS.sig > sums.sig
openssl pkeyutl -verify -pubin -inkey hostcd-release.pem -rawin -in sums.msg -sigfile sums.sig
grep ' install.sh$' SHA256SUMS | sha256sum -c -
sudo env HOSTCD_RELEASE_BASE="$B" sh install.sh server
```

Expect `Signature Verified Successfully` and `install.sh: OK`; stop if either is missing. The same key is compiled into every agent, and the installer then verifies each binary it downloads against this same signed `SHA256SUMS`. Use `agent <URL> <TOKEN>` instead of `server` to enrol a host the same way.

## Enrol a host

The simplest path is **Add host → Install over SSH** from the UI: the server installs the agent over SSH and mints a per-host token automatically. To install by hand on the host instead:

```sh
curl -fsSL https://github.com/Inblade/hostcd-dist/releases/latest/download/install.sh \
  | sudo env HOSTCD_RELEASE_BASE=https://github.com/Inblade/hostcd-dist/releases/latest/download \
    sh -s -- agent https://<control-plane-host>:8080 <TOKEN>
```

The agent writes its token to `/etc/hostcd/agent.env`, starts dialing out, and appears in **Hosts** within seconds.

![hostcd Hosts screen showing managed hosts with labels, targeting applications, per-host sync and health, agent version, and last check-in](../screenshots/hosts.jpg)

## Verify a download yourself

Every release publishes `SHA256SUMS` and a keyless cosign bundle. To check an artifact before trusting it:

```sh
cosign verify-blob SHA256SUMS \
  --bundle SHA256SUMS.cosign.bundle \
  --certificate-identity-regexp '^https://github.com/Inblade/hostcd/\.github/workflows/release\.yml@refs/tags/v.+$' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
sha256sum -c SHA256SUMS
```

The public mirror is not re-signed, so the cosign identity stays the source repository's release workflow regardless of which mirror you downloaded from.

## Air-gapped / private mirror

Point `HOSTCD_RELEASE_BASE` at your own mirror (it may be plain HTTP on a trusted network). Pin the manifest out of band with `HOSTCD_EXPECTED_SHA256SUMS_SHA256=<sha256 of SHA256SUMS>` so the installer fails closed if the mirror is wrong or tampered.

Next: [concepts](concepts.md) · [operations](operations.md) · [security](security.md).
