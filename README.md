# core-gen

Reserved crate name for the **backend-neutral core** of an on-device generative-media engine: the contract (generator / trainer / captioner / transform traits), host-side policy, and the provider registry — with **no tensor dependencies**.

This is the independent home of the contract currently housed in-monorepo as `sceneworks-gen-core`. Backend engines consume it: the Apple MLX backend (`mlx-gen`) and a Candle backend. This `0.0.0` release is a placeholder — the extraction/implementation is in progress.

## Status

Work in progress. Not yet usable.

## License

Apache-2.0.
