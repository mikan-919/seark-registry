# seark-registry

Official Ed25519-signed pack catalog for [`mikan-919/seark`](https://github.com/mikan-919/seark).

Binary `.srk` v1 index artifacts are hosted on Hugging Face Hub at [`datasets/mikan-919/seark-packs`](https://huggingface.co/datasets/mikan-919/seark-packs), pinned by immutable 40-character Git commit SHA (`hf_rev`) and 32-byte BLAKE3 digests.

## Usage with `seark`

```bash
# List all remotely available packs & local install status
seark registry list

# Remotely fetch & verify any pack into your local store (~/.local/share/seark/store)
seark sync rust-std
seark sync seark

# Search immediately from the synced store
seark search "std::vec::Vec::retain"
```

## Public Verification Key (`SEARK001`)

```text
RWRTRUFSSzAwMQwjABVPgXqUGx2KUYCNqh+p+YTEOGiDlglkdK/OyGJ4
```

## License

Dual-licensed under `MIT OR Apache-2.0` ([`LICENSE-MIT`](LICENSE-MIT) / [`LICENSE-APACHE`](LICENSE-APACHE)).
