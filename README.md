# myaibench releases

Binary releases of **myaibench**, the terminal app that benchmarks local LLM engines
(llama.cpp, Ollama, vLLM, Unsloth, MLX, Strata) and uploads results to
[myaibenchmark.com](https://www.myaibenchmark.com).

This repository holds only the built binaries and their `SHA256SUMS`; the source lives in a
separate repository. Each release is tagged `tui-v<x.y.z>` and ships, per platform, a raw
executable (`myaibench-v<x.y.z>-<target>[.exe]`) and an archive (`.tar.gz`, or `.zip` on
Windows). Every file's SHA-256 is listed in `SHA256SUMS`.

## Installing

Use the install scripts on the site, which pick the right build, verify it and put it in
your user account (no administrator rights):

```sh
curl -fsSL https://www.myaibenchmark.com/install.sh | sh        # Linux and macOS
irm https://www.myaibenchmark.com/install.ps1 | iex             # Windows (PowerShell)
```

Or download a file from the [latest release](../../releases/latest) and check it against
`SHA256SUMS`. Keep it current with `myaibench update`.

Docs: https://www.myaibenchmark.com/docs · Issues and questions: support@myaibenchmark.com

## License

myaibench is licensed under the Apache License 2.0 — see `LICENSE` and `NOTICE`. Every release archive carries both files; the source archive `myaibench-v<x.y.z>-source.tar.gz` contains the full source of the app and the benchmark suite.
