# glib 0.18.5 with the VariantStrIter fix

GTK 0.18 requires glib 0.18. This directory contains the original
[glib 0.18.5 crate](https://static.crates.io/crates/glib/glib-0.18.5.crate)
(SHA-256 `233daaf6e83ae6a12a52055f568f9d7cf4671dabb78ff9560ab6da230ce00ee5`)
with the two-line change from [gtk-rs-core PR 1343](https://github.com/gtk-rs/gtk-rs-core/pull/1343),
[merged as 05dff0e](https://github.com/gtk-rs/gtk-rs-core/commit/05dff0ee696f9bcd8617cd48c4b812d046d440cb).
Only `src/variant_iter.rs` differs from the published code. The output pointer
now uses a mutable reference. The package version and license are unchanged.

The workspace selects this directory with Cargo's `[patch.crates-io]`.
Run `cargo tree --locked -i glib` at the workspace root to check the resolved
path. To run the upstream string iteration tests without changing the workspace,
copy this directory to a temporary location outside it and run
`cargo test --lib test_variant_str_iter` there.

[RUSTSEC-2024-0429](https://rustsec.org/advisories/RUSTSEC-2024-0429.html)
lists 0.20.0 as the first patched upstream release. Scanners that rely on the
version alone may still flag this copy. Review upstream advisories when
updating GTK. Remove the override and this directory when the dependency
tree supports a fixed upstream release, then regenerate the lockfile.
