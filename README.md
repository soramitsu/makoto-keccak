# Keccak permutations

Keccak-f[1600] and Keccak-p[1600] with zero to 24 rounds.

## Modules

- [keccak](src/keccak.spec.mkt) · [implementation](src/keccak.mkt)

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `keccak`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-keccak.git keccak
kamotsu --package keccak check
kamotsu --package keccak test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
keccak = { path = "../keccak" }
```

## License

[Apache License 2.0](LICENSE).
