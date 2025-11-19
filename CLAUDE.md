# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a complete static website copy of MIT OpenCourseWare Course 6.0001: Introduction to Computer Science and Programming in Python (Fall 2016). It's a pre-built Hugo static site containing lectures, assignments, videos, and all course materials.

## Commands

### Serving the Site Locally
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Using Ruby
ruby -run -ehttpd . -p8000
```

No build process is required - the site is pre-built and ready to serve.

## Architecture & Structure

### Key Directories
- **`/pages/`** - Course navigation pages (assignments, syllabus, readings, instructor insights)
- **`/resources/`** - All learning materials organized by:
  - Lectures: `lec1/` through `lec12/` and `lecture-1-what-is-computation/` format
  - Problem Sets: `ps0/` through `ps5/`
  - Topics: 100+ concept-specific resources (e.g., `strings/`, `list-operations/`, `recursion/`)
- **`/static_resources/`** - Media files with UUID prefixes:
  - Python source: `*.py` (12 lecture code files)
  - Lecture slides: `*.pdf` (81 files)
  - Captions: `*.srt` and `*.vtt` (193 total)
- **`/static_shared/`** - CSS, JavaScript, fonts, and MathJax assets

### Data Organization Pattern
Each resource follows this structure:
```
resource-name/
├── index.html    # Rendered HTML page
└── data.json     # Metadata (title, description, UIDs, file references)
```

### File Naming Patterns
- Static resources: `[32-char-hash]_[descriptor].[ext]` (e.g., `920cc911b6eb5747f2ccd431bbc4306b_lec1.py`)
- Lectures use dual naming: short (`lec1/`) and descriptive (`lecture-1-what-is-computation/`)
- Topics use kebab-case: `string-manipulations/`, `list-aliasing-mutation/`

## Technology Stack

- **Static Site Generator**: Hugo 0.142.0 (pre-built, no compilation needed)
- **Frontend**: HTML5 with hashed CSS/JS bundles for cache-busting
- **Offline Support**: `course_offline.a04cb.js` (1.3 MB bundle)
- **Math Rendering**: MathJax library included
- **Video**: References YouTube videos (requires internet for playback)
- **Analytics**: Google Tag Manager (GTM-NMQZ25T)

## Content Mapping

The repository includes `content_map.json` with 500+ UUID-to-path mappings for navigation. Key content:

- **12 Lectures**: Computation basics through searching/sorting algorithms
- **6 Problem Sets** (PS0-PS5): Progressive programming challenges
- **100+ Topic Resources**: Organized by programming concept
- **Video Content**: Lecture videos with SRT/VTT captions
- **Python Examples**: Working code for each lecture topic

## Working with Course Materials

### Python Source Files
Located in `/static_resources/`:
- `lec1.py` - Introduction to computation
- `lec2_branch_loops.py` - Control flow
- `lec3_strings_algos.py` - String manipulation
- `lec4_functions.py` - Functions and decomposition
- `lec5_tuples_lists.py` - Data structures
- `lec6_recursion_dict.py` - Recursion and dictionaries
- `lec7_debug_except.py` - Debugging and exceptions
- `lec8_classes.py` - Object-oriented programming
- `lec9_inheritance.py` - Class inheritance
- `lec10_complexity_part1.py` - Algorithm complexity
- `lec11_complexity_part2.py` - Advanced complexity
- `lec12_sorting.py` - Sorting algorithms

### Problem Sets
Each in `/resources/ps*/` as downloadable `.zip` files containing:
- Problem descriptions (PDF)
- Starter code (Python)
- Test cases
- Solution guidelines

## Notes

- Repository is a static mirror - all content is read-only
- Videos require internet access (YouTube external links)
- All URLs in HTML point to MIT OCW domain
- Single git commit history ("first commit")
- Licensed under CC-BY-NC-SA 4.0