# FOSSBilling Modules

First-party extensions, published to the extensions directory at
[extensions.fossbilling.org](https://extensions.fossbilling.org) by CI.

## Layout

One directory per extension, named `Ucfirst(id)` to match the installed
layout (`Branding/` for id `branding`):

```text
Branding/
  manifest.json   # module manifest, v1 spec (required)
  README.md       # becomes the extensions directory readme (required)
  icon.svg        # optional package icon; at most one of icon.svg, icon.png, icon.webp, icon.avif
  Service.php, Api/, Controller/, templates/, ...
```

`manifest.json` follows the v1 spec (`manifest_version: 1`,
`type: "module"`). The canonical spec is
[`manifest.schema.json`](./manifest.schema.json); every package is
validated against it (plus semantic checks via `tools/bin/console manifest:validate`) by CI.

## Releasing

Tag the release `<extension-id>-v<semver>` (e.g. `branding-v0.8.9`, version
matching the package's `manifest.json`) and attach the distributable
`.zip` as a release asset. The zip must contain the package directory
contents and `manifest.json` at the archive root, with no wrapper folder.
The directory validates and serves the original ZIP bytes.
Publishing runs the trusted tooling from `.github/workflows/publish.yml` against
the package source checked out from the release tag. It uploads the single GitHub
ZIP asset by reserving an upload with `POST /package-uploads`. It sends the ZIP
to private storage using the returned PUT URL, then confirms it with
`POST /packages` to get a private job ID.
The publisher polls `GET /packaging-jobs/{jobId}` until it has an immutable artifact ID, SHA-256 and
download URL. A failed or timed-out job stops publication; a retry reuses queued
or completed work. The submitted
release references those values, preserving earlier managed artifacts and
external release history. New extensions wait for moderator approval. Updates to accepted extensions publish immediately when the client has both `extensions:publish` and local `can_publish`; otherwise they remain pending. The workflow makes no approval call.

Deploy the matching Extensions v2 API, including migration `0038`, before using this publisher in
production. Its queue, private storage and package mode must be configured
and smoke-tested first. The machine client must have
`extensions:push`, an active developer mapping and permission to publish for the
same developer. Package ZIPs remain private until the revision is published.

Stable releases become the selected latest release. Prereleases retain the
previous managed selection when one exists; the listing's manifest metadata
comes from that selected ZIP. The existing directory description is preserved.
Pending uploads can be replaced. After publication, retry with the same ZIP or
publish changed files under a new version.

The publisher refuses source ZIPs over 5 MiB, ambiguous releases with multiple ZIP
assets, unexpected artifact URLs and mismatched manifests. FOSSBilling, PHP and
module constraints remain unchanged. Existing release history may omit PHP;
new module manifests must still declare it. The readme, source and changelog links
are managed independently in the directory.

Publishing reads the mapped developer's owned detail, including delisted history, before constructing one `payload.json` and `payload-target.json`. The latter captures the publication revision from the same read. Updates send it as a strong `If-Match`; `412` stops the run so it can reload and rebuild the release history. A create conflict never falls back to an update without history. Pending proposals stop payload construction until their owner replaces them or a moderator reviews them. Updating a delisted extension keeps it hidden.

## Secrets

The publisher credentials live in the `production`
[environment](https://github.com/FOSSBilling/modules/settings/environments),
not as repository secrets:

| Secret | Purpose |
| --- | --- |
| `MODULES_PUBLISHER_CLIENT_ID` | OAuth client id from `auth.fossbilling.net` |
| `MODULES_PUBLISHER_CLIENT_SECRET` | Its `fba_cs_` secret |

Every publish run waits for an approval from a designated reviewer before
the job executes. That is deliberate: the workflow runs code from the
triggering ref, so without the gate a collaborator could dispatch a
modified workflow from another branch and exfiltrate the credentials.
Approve a run only after checking which tag and ref it is publishing.

The client authenticates with `client_credentials` and is bound to the
`fossbilling` developer profile with publish rights (see the API repo's
extensions v2 README, "Machine publishing"). Registration uses the profile's
UUID `id`; its public `identifier` remains `fossbilling`. Package manifests keep
their public extension `id`, while directory creation sends it as `identifier`.
If a publish fails with 409, a revision is already pending review — a moderator resolves it in the
review queue, then re-run the workflow.

Extension icons are discovered at the package root: include one of `icon.svg`, `icon.png`, `icon.webp`, or `icon.avif`. Omit the icon for the generic fallback. Icon filenames are not declared in `manifest.json`.
