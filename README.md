# CSV Merger (Auto-Detect Columns) — NO DEDUPE, NO DEPENDENCIES

A powerful, zero-dependency CSV file merger that automatically detects and normalizes columns across multiple CSV files with different structures. Designed for Apollo, LinkedIn, and various CRM exports.

## ✨ Features

- **🔍 Auto-Detection**: Automatically finds all CSV files in a folder
- **🧩 Smart Column Mapping**: Intelligently normalizes column headers with extensive alias support (e.g., "email", "Email Address", "work email", "person_email" → "Email")
- **📊 Union Headers**: Creates a superset of all columns across all input files
- **🎯 No Dependencies**: Pure Node.js - no external packages required
- **📝 Detailed Logging**: JSONL-formatted log file for debugging and auditing
- **🎨 Beautiful Console Output**: Clean, colorful CLI interface with progress tracking
- **⚡ RFC4180 Compliant**: Proper CSV parsing with quoted fields, escaped quotes, and newlines in fields
- **♻️ No Deduplication**: Appends ALL rows from all files - keeps your data intact
- **🔤 Flexible Header Normalization**: Automatically handles camelCase, snake_case, kebab-case, and spaced variations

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

The merger intelligently handles different column naming conventions with extensive Apollo/CRM support:

| Input Variations | Normalized To |
|-----------------|---------------|
| `email`, `Email Address`, `work email`, `work_email`, `person_email` | `Email` |
| `first name`, `firstname`, `First Name`, `person_first_name`, `given name` | `First Name` |
| `last name`, `lastname`, `Last Name`, `person_last_name`, `surname`, `family name` | `Last Name` |
| `company`, `Company Name`, `organization`, `sanitized_organization_name_unanalyzed` | `Company` |
| `linkedin`, `LinkedIn URL`, `person linkedin url`, `person_linkedin_url` | `LinkedIn URL` |
| `phone`, `Phone Number`, `person_phone`, `person_sanitized_phone` | `Phone` |
| `title`, `Job Title`, `person_title`, `person_title_normalized` | `Job Title` |
| `domain`, `company domain`, `website domain`, `companydomain` | `Domain` |
| `website`, `website url`, `company website`, `CompanyWebsite` | `Website` |

**Advanced Normalization Features:**
- **CamelCase Detection**: `PersonName` → `Person Name`
- **Underscore/Dash Handling**: `person_email`, `person-email` → both map to `Email`
- **Multiple Format Variants**: Automatically generates variations (snake_case, kebab-case, spaced, concatenated)
- **Duplicate Column Handling**: `Email`, `Email (2)`, `Email (3)` for files with duplicate headers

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

### Extensive Column Aliases

The merger includes a comprehensive alias system with 100+ variations for common CRM fields. Key alias categories:

**Person Identity:**
- Full Name, First Name, Last Name (with Apollo variations like `person_name_unanalyzed_downcase`)

**Contact Information:**
- Email (supports `person_email_analyzed`, `email_status`, etc.)
- Phone (handles `person_sanitized_phone`, `mobile`, `telephone`)
- LinkedIn URL (includes `person_linkedin_url`, `PersonLinkedIn`, etc.)

**Professional Details:**
- Job Title (maps `person_title_normalized`, `primary_title_normalized_for_faceting`)
- Seniority, Department/Function

**Location:**
- Location (includes `person_location_city_with_state_or_country`, geojson variations)
- Company Location

**Company Information:**
- Company (handles `sanitized_organization_name_unanalyzed`)
- Domain, Website, Company LinkedIn, Company Facebook
- Industry, Company Employees, Keywords

**Apollo-Specific Fields:**
- Apollo Person ID/URL
- Apollo Account ID/URL
- Job Start Date

To add custom aliases, edit the `ALIAS_DEFS` object in `merger.js`:

```javascript
const ALIAS_DEFS = {
  "Your Canonical Name": [
    "variation1",
    "variation2",
    "snake_case_variation",
    // The system auto-generates camelCase, snake_case, kebab-case variants
  ],
  // Add more...
};
```

## 📝 Log File

The merger creates a JSONL (JSON Lines) log file with detailed information about each run:

```json
{"ts":"2026-01-15T10:30:00.000Z","type":"run_start","inputDir":"./input","outFile":"merged.csv"}
{"ts":"2026-01-15T10:30:00.100Z","type":"file_parsed","file":"contacts_2024.csv","rows":5,"headers":["Email","First Name","Last Name","Company","Job Title","Phone"],"canonicalHeaders":["Email","First Name","Last Name","Company","Job Title","Phone"]}
{"ts":"2026-01-15T10:30:00.150Z","type":"file_appended","file":"contacts_2024.csv","appended":5}
{"ts":"2026-01-15T10:30:00.300Z","type":"run_done","files":3,"totalRowsIn":13,"emptyRowsSkipped":0,"outputRows":13,"outPath":"./input/merged.csv"}
```

**Log Event Types:**
- `run_start` - Merger initiated with configuration
- `file_parsed` - CSV file read and parsed with header mapping details
- `file_appended` - Rows successfully appended from a file
- `run_done` - Merge completed with final statistics
- `run_error` - Error occurred with stack trace
- `no_files` - No CSV files found in input directory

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
- RFC4180 CSV parsing implementation with proper quote and newline handling
- Designed for handling diverse CSV structures from Apollo, LinkedIn, Salesforce, HubSpot, and other CRM exports
- Extensive alias system with 100+ field variations for maximum compatibility

## 💡 Use Cases

Perfect for:
- **Merging Apollo.io exports** with different column formats
- **Combining CRM data** from multiple sources (Salesforce, HubSpot, Pipedrive, etc.)
- **Lead list consolidation** from various campaigns
- **Data migration** projects requiring column normalization
- **CSV cleanup** and standardization tasks
- **Multi-source contact databases** with inconsistent headers

## 📮 Contact

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Made with ❤️ for CSV wrangling and CRM data management**
