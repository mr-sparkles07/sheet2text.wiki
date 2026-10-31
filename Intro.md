# Command-line Usage

sheet2text is a lightweight command-line tool for converting CSV, XLSX and ODS spreadsheets into plain text or Markdown.

It runs locally, requires no account or internet connection, and can be used in scripts or automated workflows.

## Getting started

Download the executable from the [Releases](../../releases) page.

On Linux, make the executable runnable:

```bash
chmod +x sheet2text
```

Run it against a spreadsheet:

```bash
./sheet2text data.csv
```

By default, the converted file is written to `results/processed.txt`.

## Usage

```text
sheet2text <file> [options]
```

| Option | Description | Default |
|---|---|---|
| `--importer` | Input format: `csv`, `xlsx`, `ods` | `csv` |
| `--format` | Output format: `text`, `markdown` | `text` |
| `--output-dir` | Output directory | `results` |

## Examples

**CSV to plain text**

```bash
./sheet2text data.csv
```

**CSV to Markdown**

```bash
./sheet2text data.csv --format markdown
```

**Excel to Markdown**

```bash
./sheet2text data.xlsx --importer xlsx --format markdown
```

**ODS with a custom output directory**

```bash
./sheet2text data.ods --importer ods --format markdown --output-dir output
```

## Output

The tool generates one file in the selected output directory:

- `processed.txt` — plain text output
- `processed.md` — Markdown output

The output directory defaults to `results`, relative to the current working directory.

## Other platforms

Currently, only Linux amd64 builds are provided and tested.

Need a build for another operating system or architecture? [Open a GitHub issue](../../issues/new) to request one. Additional builds are considered on demand.