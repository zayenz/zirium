# Compatibility and local wheel checks

Zirium 0.7.0 requires Rust 1.88 or newer. Wheels support conventional CPython
3.11 through 3.14 on Linux x86_64 and macOS arm64; CI checks both platforms.
Wheels use version-specific ABIs, without `abi3` or `abi3t`. Other platforms and
free-threaded CPython 3.14 are unsupported, though source builds may work.

## CLI binaries

Standalone CLI archives target Linux x86_64 with static musl (kernel 3.2 or
newer) and macOS arm64 (macOS 11 or newer). They require no Python, Rust, or
LLVM installation. Binary release jobs build with Rust 1.88.0, test the
extracted binary on Ubuntu 22.04 and macOS 15, and check that a strict
StableHLO query runs outside the checkout. The minimum OS versions are build
baselines, not separate CI runners. Other CLI platforms require a source build.

See [installation](../README.md#cli-binaries) for downloads and
[releasing](releasing.md#cli-archives) for packaging details.

## Rust checks

Run these commands from the repository root. They match the CI jobs:

```sh
cargo +stable fmt --all -- --check
cargo +1.88.0 test --workspace --all-targets --all-features -- --test-threads=1
cargo +1.88.0 clippy --workspace --all-targets --all-features -- -D warnings
cargo +stable test --workspace --all-targets --all-features -- --test-threads=1
cargo +stable clippy --workspace --all-targets --all-features -- -D warnings
cargo +stable test --doc --workspace --all-features
RUSTDOCFLAGS="-D warnings" cargo +stable doc --workspace --all-features --no-deps
```

Zirium 0.7.0 depends on the published Zirql 0.3.0 crate. The
[release guide](releasing.md#zirql-dependency-and-source-distributions) describes
the registry dependency and sdist contents. Run
`cargo +stable package -p zirium --locked` to check the Rust archive against
crates.io; the release workflow runs this check before publication.

## CPython compatibility

With `uv` installed, run the formatter, linter, type checker, and package tests
against each supported interpreter. `uv` downloads a missing interpreter
automatically.

```sh
for version in 3.11 3.12 3.13 3.14; do
  env_dir="target/python-$version"
  UV_PROJECT_ENVIRONMENT="$env_dir" uv sync --locked --python "$version"
  UV_PROJECT_ENVIRONMENT="$env_dir" uv run --locked --no-sync maturin develop --locked --manifest-path crates/zirium-python/Cargo.toml
  "$env_dir/bin/ruff" format --check python
  "$env_dir/bin/ruff" check python
  "$env_dir/bin/ty" check --python "$env_dir/bin/python" python
  "$env_dir/bin/pytest" -q
done
```

Parsing, file I/O, lowering, edit commit, verification, printing, and
structural comparison release the Python GIL during Rust work. The test suite
covers concurrent semantic reads and edits. Free-threaded interpreters are
outside the supported release matrix.

## Build and import a local wheel

Build a wheel, then install it in a clean environment. Its filename must have
a version-specific tag such as `cp314-cp314`, without `abi3` or `abi3t`. CI
repeats this check across the supported interpreter and platform matrix.

Wheel builds invoke maturin directly because its PEP 517 path does not run the
Linux wheel audit. Linux CI builds inside a manylinux2014 container and rejects
any wheel without a manylinux tag. macOS CI requires a native arm64 runner and
rejects any wheel without a macOS arm64 tag. `uv build` works for the sdist.

```sh
uv sync --locked --python 3.14
uv run --locked --no-sync maturin build --release --locked --compatibility pypi \
  --interpreter python --out target/wheels
wheel=$(find target/wheels -name 'zirium-*.whl' -print -quit)
case "$wheel" in
  *abi3*) echo "unexpected stable-ABI wheel: $wheel" >&2; exit 1 ;;
esac
check_dir=$(mktemp -d)
uv venv --python 3.14 "$check_dir/venv"
uv pip install --python "$check_dir/venv/bin/python" "$wheel"
(cd "$check_dir" && ./venv/bin/python -I -c \
  'import zirium, zirium._zirium; from zirium.query import ops; assert zirium.__version__ == "0.7.0"; print(zirium._zirium.__file__); d=zirium.parse_text("\"test\"() : () -> ()").lower_strict().document; assert d is not None; assert d.query(ops().names().tally()) == {"test": 1}')
```

Replace `3.14` with any supported conventional interpreter version to build and
test that wheel. Build an sdist and check its metadata with:

```sh
uv build --sdist --python 3.14 --out-dir target/sdist --clear
uv run --locked --no-sync twine check target/sdist/*
```

Install the sdist into another fresh environment and repeat the isolated query:

```sh
sdist_check=$(mktemp -d)
uv venv --python 3.14 "$sdist_check/venv"
uv pip install --no-cache --python "$sdist_check/venv/bin/python" target/sdist/zirium-0.7.0.tar.gz
(cd "$sdist_check" && ./venv/bin/python -I -c \
  'import zirium; from zirium.query import ops; assert zirium.__version__ == "0.7.0"; d=zirium.parse_text("\"test\"() : () -> ()").lower_strict().document; assert d is not None; assert d.query(ops().names().tally()) == {"test": 1}')
```

The [release guide](releasing.md#zirql-dependency-and-source-distributions) records
the registry dependency and sdist requirements.

## Resource limits

Rust callers pass `ParseLimits` to `ParsedFile::parse_with_limits`. The CLI
accepts `--max-file-bytes N` and reads at most one byte past that boundary from
each path or standard input, so growing files and streams cannot bypass it. The
limit counts bytes, including UTF-8 bytes encoded from text. Python's
`parse_bytes`, `parse_text`, and `parse_file` accept the full set of limits as
keyword-only arguments: `max_file_bytes`, `max_tokens`, `max_delimiter_depth`,
`max_payload_bytes`, `max_numeric_literal_bytes`, `max_attribute_depth`, and
`max_alias_expansion_depth`. Omitted limits use their defaults.

Exceeding `max_file_bytes` rejects the input before lexing
(`ParseFileError::ResourceLimit` in Rust, `ResourceLimitError` in Python).
Other syntax limits return a lossless parsed file with diagnostics. Exceeding
the attribute-depth limit during lowering produces an invalid attribute
placeholder; strict lowering returns no document, while best-effort lowering
returns one only if its structure remains valid. The alias expansion limit
defaults to 64 and shares one budget across type, attribute, affine, memref,
and location aliases. Exceeding it produces an invalid semantic value and the
diagnostic `alias expansion depth exceeds limit of 64`, with the active limit
substituted.

Semantic diff covers Zirium's represented operation, type, attribute, region,
CFG, and SSA structure. It rejects incomplete documents, resource-backed
attributes, and unrepresented trailing file metadata, and compares opaque
retained values byte-for-byte. See [semantic diff](semantic-diff.md).
