<img src="assets/logo.png" width="112" height="112" alt="A streaked meadow pipit steps forward with one foot raised.">

# Pipit

Plan the next CLI batch from child exit codes and a failure allowance. This Blyx workflow framework is part of the command-line tools collection.

A batch script can erase an earlier error when the last child exits successfully. Use the whole exit trace to decide whether work should continue. [Python, subprocess exit status](https://docs.python.org/3/library/subprocess.html#subprocess.CompletedProcess.returncode)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-pipit](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-pipit.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-pipit)

## Editor extension

Install **RahulChaube.blyx-pipit** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-pipit-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/pipit#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-pipit-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-pipit-starter-0.1.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-pipit.git
cd blyx-pipit
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-pipit) · [Package page](https://www.blyx-lang.space/packages/pipit) · [Handbook](https://doc.blyx-lang.space/guide/pipit)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-pipit.git vendor/pipit
```

```blyx
use vendor::pipit::pipit;

fn main() {
    let codes = [0, 3, 0];
    let total = 8.0;
    let batch = 2.0;
    let tolerance = 1.0;
    let result = pipit_continue_batch(codes, total, batch, tolerance);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
3
2
1
3
```

## API

`pipit_continue_batch(codes, total, batch, tolerance)`

Returns [next offset, next count, failures, first nonzero exit]. The next count becomes zero once failures exceed the allowance. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| codes | Vector of values, each a whole byte in [0,255] |
| total | A nonnegative exact integer |
| batch | A positive exact integer |
| tolerance | A nonnegative exact integer |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- "0,3,0" 8 2 1
```

## Libraries

- [ExitPolicy](https://github.com/Rahulchaube1/blyx-exitpolicy/tree/v0.1.0) — Summarize portable process exit codes without losing the first failure.
- [BatchQuota](https://github.com/Rahulchaube1/blyx-batchquota/tree/v0.1.0) — Bound the next batch of an interrupted command.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-pipit/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/pipit/verify_install.blyx
```

On success it prints `pipit: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 8 checks from your own Blyx test program, import `vendor::pipit::verification` and call `pipit_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `pipit_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::pipit::batch` and call `pipit_batch_record(row)` to apply `pipit_continue_batch` to one tab-separated record. The columns, in order, are `codes`, `total`, `batch`, `tolerance`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/pipit/batch_cli.blyx -- vendor/pipit/batch_sample.tsv` from the extracted Nest package. The first line must match `pipit_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `codes, total, batch, tolerance`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `pipit_bind_columns(header)` once and pass the result to `pipit_bound_record(binding, row)` from `vendor::pipit::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/pipit/batch_cli.blyx -- vendor/pipit/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
