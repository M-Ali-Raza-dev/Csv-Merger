# CSV Merger

A powerful, zero-dependency CSV file merger that automatically detects and normalizes columns across multiple CSV files with different structures.

## ✨ Features

- **🔍 Auto-Detection**: Automatically finds all CSV files in a folder
- **🧩 Smart Column Mapping**: Intelligently normalizes column headers (e.g., "email", "Email Address", "work email" → "Email")
- **📊 Union Headers**: Creates a superset of all columns across all input files
- **🎯 No Dependencies**: Pure Node.js - no external packages required
- **📝 Detailed Logging**: JSONL-formatted log file for debugging and auditing
- **🎨 Beautiful Console Output**: Clean, colorful CLI interface
- **⚡ RFC4180 Compliant**: Proper CSV parsing with quoted fields and escape handling

## 🚀 Quick Start

### Prerequisites

- Node.js v18 or higher

### Installation

Clone this repository:

```bash
git clone https://github.com/M-Ali-Raza-dev/Csv-Merger.git
cd csv-merger
```

### Usage

#### Basic Usage

Place your CSV files in the `./input` folder and run:

```bash
node merger.js
```

This will merge all CSV files in `./input` and create `merged.csv` in the same folder.

#### Custom Input Folder

```bash
node merger.js --input "./path/to/your/csvs"
```

#### Custom Output File

```bash
node merger.js --out "combined_data.csv"
```

#### Custom Log File

```bash
node merger.js --log "custom-log.jsonl"
```

#### Combine Options

```bash
node merger.js --input "./data" --out "final.csv" --log "merge.jsonl"
```

## 📁 Project Structure

```
csv-merger/
├── input/                          # Sample input CSV files
│   ├── contacts_2024.csv           # Sample: standard contact format
│   ├── leads_europe.csv            # Sample: European leads with LinkedIn
│   ├── prospects_asia.csv          # Sample: Asian prospects with domains
│   └── example_merged_output.csv   # Example of merged result
├── merger.js                       # Main merger script
├── merger-log.jsonl                # Generated log file (after running)
├── merged.csv                      # Generated output (after running)
├── package.json                    # Package metadata
├── LICENSE                         # MIT License
└── README.md                       # This file
```

## 🎯 How It Works

### Column Normalization

The merger intelligently handles different column naming conventions:

| Input Variations | Normalized To |
|-----------------|---------------|
| `email`, `Email Address`, `work email` | `Email` |
| `first name`, `firstname`, `First Name` | `First Name` |
| `company`, `Company Name`, `organization` | `Company` |
| `linkedin`, `LinkedIn URL`, `person linkedin url` | `LinkedIn URL` |
| `phone`, `Phone Number` | `Phone` |

### Example

**Input File 1** (`contacts_2024.csv`):
```csv
Email,First Name,Last Name,Company
john@example.com,John,Doe,Acme Corp
```

**Input File 2** (`leads_europe.csv`):
```csv
work email,firstname,lastname,Organization,LinkedIn URL
jane@example.com,Jane,Smith,Tech Inc,https://linkedin.com/in/jane
```

**Output** (`merged.csv`):
```csv
Email,First Name,Last Name,Company,LinkedIn URL
john@example.com,John,Doe,Acme Corp,
jane@example.com,Jane,Smith,Tech Inc,https://linkedin.com/in/jane
```

## 📊 Sample Data

The `input/` folder contains three sample CSV files demonstrating different column structures:

1. **contacts_2024.csv** - Standard US contacts with basic fields
2. **leads_europe.csv** - European leads with LinkedIn URLs and websites
3. **prospects_asia.csv** - Asian prospects with international phone numbers and domains

Run the merger to see how it handles diverse column structures!

## 🔧 Configuration

Edit the constants at the top of `merger.js`:

```javascript
const DEFAULT_INPUT_DIR = "./input";
const DEFAULT_OUT_FILE = "merged.csv";
const DEFAULT_LOG_FILE = "merger-log.jsonl";
```

### Column Aliases

Customize column normalization in the `ALIASES` Map:

```javascript
const ALIASES = new Map([
  ["email", "Email"],
  ["email address", "Email"],
  // Add your own mappings...
]);
```

## 📝 Log File

The merger creates a JSONL (JSON Lines) log file with detailed information:

```json
{"ts":"2026-01-15T10:30:00.000Z","type":"run_start","inputDir":"./input","outFile":"merged.csv"}
{"ts":"2026-01-15T10:30:00.100Z","type":"file_parsed","file":"contacts_2024.csv","rows":5,"headers":["Email","First Name","Last Name","Company","Job Title","Phone"]}
{"ts":"2026-01-15T10:30:00.150Z","type":"file_appended","file":"contacts_2024.csv","appended":5}
{"ts":"2026-01-15T10:30:00.300Z","type":"run_done","files":3,"totalRowsIn":13,"emptyRowsSkipped":0,"outputRows":13}
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with pure Node.js (no external dependencies!)
- RFC4180 CSV parsing implementation
- Designed for handling diverse CSV structures from various sources

## ⚠️ Important Notes

- **No Deduplication**: This tool appends ALL rows from all files. If you need deduplication, you'll need to implement it separately.
- **Empty Rows**: Completely empty rows are automatically skipped.
- **Encoding**: UTF-8 with BOM detection support.
- **Memory**: All data is loaded into memory - be mindful with very large files.

## 🐛 Troubleshooting

### No CSV files found
- Ensure your CSV files have the `.csv` extension
- Check that the input folder path is correct

### Unexpected column mapping
- Review the `ALIASES` Map in the code
- Check the log file to see how headers were normalized

### Memory issues with large files
- Process files in batches
- Consider streaming approaches for very large datasets

## 📮 Contact

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Made with ❤️ for CSV wrangling**
