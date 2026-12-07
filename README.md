# Data Structure File Manager

![Python](https://img.shields.io/badge/python-3.6%2B-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A Python CLI utility that manages line-delimited plain-text records using a custom singly linked list instead of Python's built-in list. It parses records from `data/Proyecto1.txt`, classifies each value's type with regular expressions, renders tabular views via `tabulate`, and tracks index changes across insertions and deletions in `data/Availables.txt`.

> University coursework — CEUTEC, Data Structures II (May 2022).

## Overview

This project was built to practice applying custom data structures to flat-file record management. Rather than loading rows into standard Python lists, every record in `data/Proyecto1.txt` is stored as a node in a custom `LinkedList` abstraction wrapped by a `Content` manager, with dedicated `Read`, `Write`, and `Menu` classes separating file I/O from console interaction.

The original coursework specification covered fixed-length plain-text records with reading, writing, positional deletion, an available-space list, file compaction, and primary indexing. The implemented version (`v0.8`) delivers interactive record browsing, detail lookup by index, appending, positional insertion, positional deletion, regex-based type detection, and post-mutation index tracking (`data/Availables.txt`); slot-reuse compaction and a separate primary-index file remain unimplemented placeholders (`deleted` and `freeSpace` attributes on `Content`).

## Features

- **Custom singly linked list (`LinkedList`)**: Supports tail append, insertion at an arbitrary 0-based position, deletion by value or position, and traversal (`getFirst`, `getLast`, `getInPosition`).
- **Plain-text file I/O (`Read`, `Write`)**: Validates `.txt` file extensions, loads newline-delimited records into memory, and writes updated record lists back to disk.
- **Regex-based field type classification**: Automatically labels each record as `Int Number`, `Float Number`, `String`, `Alphanumeric`, `Date` (`YYYY-MM-DD`), or `Other` using Python's built-in `re` module, alongside its character length.
- **Tabular console UI (`Menu`, `tabulate`)**: Prints all records, single-record details by index, and index-change tables in PostgreSQL-style (`psql`) ASCII grids.
- **Post-mutation index tracking**: After adding, inserting, or deleting a record, diffs the reloaded record list against the previous state, populates `Content.availables` with `(Index, Last Index, Value)`, and persists the values to `data/Availables.txt`.

## Architecture

```mermaid
classDiagram
    class Node {
        +int index
        +object record
        +Node next
    }

    class LinkedList {
        +Node first
        +add(index, record)
        +addInPosition(record, position)
        +delete(record)
        +deleteInPosition(position)
        +getFirst()
        +getLast()
        +getInPosition(position)
    }

    class Record {
        +str value
        +bool avaible
        +str type
        +int len
    }

    class Availables {
        +int currIndex
        +str value
        +int lastIndex
    }

    class Content {
        +LinkedList records
        +LinkedList availables
        +LinkedList deleted
        +freeSpace
        +addRecord(index, value)
        +addRecordInPosition(index, value)
        +deleteRecord(index)
        +printAll()
        +printDetail(index)
        +printAvaibles()
        +stringLLate(linkedList)
        +setType(value)
        +updateAvaibles(content)
    }

    class Read {
        +str file
        +str filename
        +str ext
        +Content content
        +readFile()
    }

    class Write {
        +str file
        +str filename
        +str ext
        +str content
        +writeFile()
    }

    class Menu {
        +printIntro()
        +printOpts()
        +validateOption(opt)
    }

    LinkedList "1" o-- "*" Node : chains
    Content "1" *-- "3" LinkedList : manages
    Content ..> Record : creates
    Content ..> Availables : tracks
    Read --> Content : populates
    Write ..> Content : writes serialized text
```

| Component | Responsibility |
|---|---|
| `main.py` | Orchestrates startup (loads `data/Proyecto1.txt`), runs the interactive menu loop, and coordinates `Read`, `Write`, `Content`, and `Menu`. |
| `src/LinkedList.py` | Implements `Node` and `LinkedList` with positional insert, positional/value delete, and indexed traversal. |
| `src/Content.py` | Defines `Content`, `Record`, and `Availables`; manages in-memory lists, regex type detection, `tabulate` formatting, serialization (`stringLLate`), and index diffing (`updateAvaibles`). |
| `src/Read.py` | Validates `.txt` inputs and loads lines from disk into a `Content` instance. |
| `src/Write.py` | Validates `.txt` outputs and writes serialized record strings to disk. |
| `src/Menu.py` | Renders the intro banner and menu table, and validates menu option input via regex. |

## Usage

On launch, `main.py` loads `data/Proyecto1.txt` (11 sample 10-character records) and displays the full table followed by the interactive menu:

| Option | Action |
|---|---|
| `1` | Print all records (`Index`, `Value`, `Available`, `Type`, `Len`) |
| `2` | Prompt for a 0-based index and print that record's detail table |
| `100` | Append a new record to `data/Proyecto1.txt`, reload, and update `data/Availables.txt` |
| `101` | Insert a new record at a given 0-based index, rewrite `data/Proyecto1.txt`, and update `data/Availables.txt` |
| `102` | Delete the record at a given 0-based index, rewrite `data/Proyecto1.txt`, and update `data/Availables.txt` |
| `200` | Print the in-memory `availables` table (`Index`, `Last Index`, `Value`) populated after a mutation |
| `201` | Print the index list (currently delegates to the same `printAvaibles()` view as option `200`) |

> **Note:** Option `0` is displayed as *Exit* in the menu, but `Menu.validateOption()` requires `int(opt) > 0`; pressing Enter on an empty prompt (or `Ctrl+C`) exits the loop. Options `200` and `201` require at least one add, insert, or delete during the current session before printing, since `Content.availables` starts empty at launch.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.6+ |
| Data structures | Custom singly linked list (`src/LinkedList.py`) |
| Pattern matching | Python standard library `re` |
| CLI formatting | [`tabulate`](https://pypi.org/project/tabulate/) (`psql` table format) |
| Storage | Plain-text `.txt` files (`data/Proyecto1.txt`, `data/Availables.txt`) |

## Getting started

### Prerequisites

- Python 3.6 or newer
- `pip`

### Install and run

```bash
git clone https://github.com/benedetto597/Data_Structure_File_Manager.git
cd Data_Structure_File_Manager
python -m venv .venv
source .venv/bin/activate      # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install tabulate
python main.py
```

`re` is part of the Python standard library, so `tabulate` is the only external package required. Run `python main.py` from the repository root so the relative `data/Proyecto1.txt` and `data/Availables.txt` paths resolve properly.

## Project structure

```text
Data_Structure_File_Manager/
├── main.py                # CLI entry point and interactive menu loop
├── src/
│   ├── LinkedList.py      # Custom Node and singly LinkedList implementation
│   ├── Content.py         # Content, Record, Availables, regex typing, and table formatting
│   ├── Menu.py            # Intro banner, option menu, and input validation
│   ├── Read.py            # Plain-text (.txt) file reader
│   └── Write.py           # Plain-text (.txt) file writer
├── data/
│   ├── Proyecto1.txt      # Sample line-delimited plain-text records (11 entries)
│   └── Availables.txt     # Output file updated after add, insert, and delete operations
└── LICENSE                # MIT License
```

## Roadmap

- Fix menu option `0` in `Menu.validateOption()` so it exits cleanly instead of being rejected as invalid, and add bounds checks on record indices.
- Implement fixed-width slot deletion markers, free-space reuse from `Availables.txt` on startup, and file compaction.
- Separate primary-index lookup (option `201`) from the available-space list (option `200`).
- Add `pytest` unit tests covering `LinkedList` edge cases, regex type detection, and file persistence.

## License

[MIT](LICENSE) © 2022 Edgar Benedetto
