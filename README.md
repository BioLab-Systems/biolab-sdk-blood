# BioLab.run SDK for Blood (experimental)

A client for the [BioLab.run public API](https://docs.biolab.run/development/api/)
in [Blood](https://blood-lang.org), version 0.1.0. **Experimental:** Blood itself
is pre-alpha (this was written and tested on Blood 0.0.23), so this SDK can
break with any Blood release.

It covers all 27 operations, follows pages, retries, downloads whole files with a
CRC32C check and verifies webhook signatures, as [CONTRACT.md](CONTRACT.md)
describes, with the differences listed at the end. `CONTRACT.md`,
`openapi/biolab-v1.json`, `testserver/server.py` and `testdata/webhooks.json` are
shared with the SDKs for the other languages.

## Install

Blood has no central registry; packages come from a Git tag:

```sh
blood pkg add github:BioLab-Systems/biolab-sdk-blood@v0.1.0 --path biolabrun
```

Give the dependency the capabilities it uses, as in `contract/package.blood`
(`.Clock`, `.Env`, `.Fs`, `.Net`, `.Process`, `.Random`, `.Scheduler`), and the
grants for Blood's `http` package shown in `workspace.blood`.

## Use

```blood
let c = biolabrun.Client.from_env(false)?          // reads BIOLAB_API_KEY; true = test platform
for ws in c.list_workspaces_all()? { ... }         // each record is the API's JSON text
let run = c.get_run("R-0003")?
let event = biolabrun.verify_webhook(secret, id, timestamp, signature, body, now_s, biolabrun.WEBHOOK_TOLERANCE_S)?
```

Every call `needs { http.Client, std.sys.Clock }`: the program provides
`http.ClientFetch(http.ClientFetchConfig.default())` (with `std.sys.Host` and
`http.DnsLookup`) around the calls. The default config refuses `http://` and private
addresses, so the API key only goes to a public HTTPS host. Failures are one enum,
`biolabrun.Error` (`Api` carries status, code, message, field and request id).

Records come back as JSON text, field for field, so a field a newer server adds
reaches you without an SDK update. Decode them with `std.json.decode<T>` into your
own `@derive(std.Json)` structs, or read fields with `std.json.Cursor`.

## Test

From the repository root, with Blood 0.0.23 and Python 3:

```sh
python3 testserver/server.py 8080 &
cd contract && BIOLAB_CONTRACT_BASE=http://127.0.0.1:8080 blood run
```

The contract program runs the shared checks (50) against the stand-in API and the
signature cases in `testdata/webhooks.json`.

## Differences from the other SDKs

- **TLS is Blood's own.** Blood's `http` package uses its own `tls` package, not
  OpenSSL or the platform's library. We checked that it reaches api.biolab.run
  and refuses a connection when it trusts no root certificates, but nobody has
  audited it. Don't use this SDK for patient data.
- **Retries wait without jitter.** The wait is `Retry-After`, otherwise 0.5 s ×
  2^attempt, capped at 8 s. Random jitter would need every call to also ask for
  Blood's random service.
- **`download_to` keeps the file in memory.** It writes the file only after the
  CRC32C matches. For large files, use `link_file`.
- **No byte upload.** As in the other SDKs, the upload calls start, resume and
  confirm, and you send the bytes to the returned session yourself.
