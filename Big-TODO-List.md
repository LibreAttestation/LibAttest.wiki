# Architecture

- [ ]  `no_std` / `forbid(unsafe)` -- Make the `formats/`, `attester/`, `verifier/` work in no_std. A lot of the stuff for handling claims lists and converting data back and forth to DER, etc really do need alloc, so maybe we need to either find or impl a custom arena allocator.
- [ ] Is the current architecture of one monolithic crate with sub-modules the right architecture, or should we break it into separately-publishable crates?
- [ ] Publish as Python, Java, and wasm / js packages.

# Features

- [ ] Attestation Result format (is there a standards-based one?)
- [ ] Config file for the CLI
- [ ] Sample apps for an attester / verifier.
- [ ] Proper rustdocs.
- [ ] SoftHSM (As a separate repo under `github.com/LibreAttestation/SoftHSM`?)
- [ ] More formats.
    - [ ] EAT
    - [ ] WebAuthn
        - [ ] FIDO2
        - [ ] Passkey
        - [ ] Windows Hello
    - [ ] Android Google Play
    - [ ] Apple App
    - [ ] tpm2 attest_certify
    - [ ] PKIC PACKeM
    - [ ] Proprietary HSM Key Attestation formats (documentation and sample data should be findable online)
        - [ ] Crypto4A
        - [ ] nShield
        - [ ] Thales
        - [ ] Utimaco
    - [ ] Do some research into formats used by the [C2PA](https://c2pa.org/) (and maybe also start participating directly in the C2PA @Jason ??)
    - [ ] ...
- [ ] Presenter
    - [ ] Start supporting "drivers" to discover and communicate with local hardwark to extract attestations (will likely require contacting these companies and signing an NDA for access to a simulator / VPN access to a test machine).
        - [ ] TPM
        - [ ] Crypto4A
        - [ ] nShield
        - [ ] Thales
        - [ ] Utimaco

# CI/CD

- [ ] Github based CI/CD
    - [ ] cargo build
    - [ ] cargo test
- [ ] Github badges on the main readme.md
- [ ] Push to crates.io (as soon as we have something minimally functional, might as well publish)
- [ ] Also publish python / java bindings to pip / maven.

# Project Governance

- [ ] Quality and style guide
- [ ] Contributor policy

# Administrative

- [ ] Follow up with accountant on Government of Canada grants
- [ ] Hire OpenSSL's graphic artist for logos for both Cryptic Forest and LibAttest ?