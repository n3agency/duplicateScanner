# DupeScan
#### Description:
DupeScan is a command-line duplicate file finder written in C, located inside 

the `project` directory. Real-world folders—such as Downloads, project directories, active workspaces, backup archives, 

and photo or document collections—often accumulate identical files under different names or nested subfolders over time. 

Reading and hashing every file in full from the start is slow and wasteful, especially when scanning large media files, 

archives, or deep directory trees with thousands of entries. DupeScan scans a directory tree safely, narrows down 

candidates in stages to avoid unnecessary file reads, reports duplicate sets and reclaimable disk space, and supports safe 

cleanup workflows without destructive surprises.

Rather than hashing every file from start to finish upfront, DupeScan uses 

a multistage filtering pipeline:

1.Safe Directory Traversal:
Recursively walks directories using `opendir`, `readdir`, and 

`lstat` so symbolic links do not create infinite loops or point to unintended targets outside the requested directory 

tree. Special entries such as `.` and `..` are skipped explicitly, and unreadable files, restricted subfolders, or 

transient filesystem errors are handled cleanly without aborting the entire scan.
2.Size Bucketing:
Groups regular files by 

exact byte size (`off_t`). Two files with different byte sizes cannot be byte-for-byte identical duplicates, so any file 

with a unique size in its bucket is eliminated immediately before opening or hashing file contents. Empty or single-item 

buckets incur zero disk reads beyond initial metadata inspection.
3.Stage-by-Stage Fingerprinting:
For files that share the 

same byte size, DupeScan compares smaller sample chunks (such as a leading block) before computing a full-file hash. Files 

whose initial bytes differ are ruled out immediately, reducing I/O overhead on large files and reserving full-file reads 

strictly for strong candidates that survive early filtering.
4.Duplicate Grouping & Space Calculation:
Clusters files with 

matching byte size, partial fingerprint, and full content fingerprint into verified duplicate groups. For each group of 

identical files, DupeScan calculates how many bytes can be reclaimed while preserving one canonical copy per group, giving 

an accurate picture of wasted storage before any files are touched.
5.Safe Cleanup Options:
Defaults to a non-destructive 

scan-and-report mode that displays duplicate sets and potential space savings without altering the filesystem. When 

cleanup is explicitly requested, DupeScan supports safer workflows—such as quarantining or moving redundant copies to a 

designated location or requiring confirmation before removal—to prevent accidental data loss.

Design Decisions & 

Implementation Details

Building a filesystem utility in C required careful attention to defensive I/O, path handling, and 

dynamic memory lifetimes. Because the number of directories, files, size buckets, and duplicate clusters is unknown prior 

to scanning, DupeScan dynamically allocates records as the directory tree is traversed and pairs every allocation path 

with deterministic cleanup routines so memory is released cleanly on both normal completion and error paths.

Using `lstat` 

instead of `stat` was an intentional safety decision: `lstat` inspects symbolic links themselves rather than dereferencing 

them, preventing directory cycles and ensuring DupeScan does not accidentally traverse or delete files outside the target 

folder. Similarly, separating metadata collection, staged hashing, grouping, and cleanup into distinct modules keeps each 

stage focused, easier to test, and straightforward to maintain.

Error handling is built around resilience rather than 

abrupt termination. In real filesystems, individual files or subdirectories may be locked, permission-denied, or modified 

mid-scan. When `opendir`, `lstat`, or file read calls fail on an individual entry, DupeScan reports the issue cleanly and 

continues processing the remainder of the scan rather than crashing or losing progress.

Project Structure

`project/Makefile` 

— Builds the `dupescan` binary inside `project/` with strict compiler warnings (`-Wall`, `-Wextra`, and related flags) and 

provides targets to clean object files and build artifacts.
`project/src/main.c` — Parses command-line options, validates 

target paths, coordinates the multistage scan pipeline, and prints human-readable reports summarizing duplicate groups and 

reclaimable space.
`project/src/walker.h` / `project/src/walker.c` — Recursive directory traversal logic, safe path 

joining, `lstat` file metadata collection, symbolic link filtering, and error-tolerant directory iteration.
`project/src/hash.h` / `project/src/hash.c` — Partial block hashing and full-file hashing routines designed to minimize 

redundant disk reads while verifying exact content matches.
`project/src/groups.h` / `project/src/groups.c` — Data 

structures and helper functions for organizing files by size and hash, building duplicate clusters, computing reclaimable 

byte totals, and freeing allocated memory cleanly.
`project/src/cleanup.h` / `project/src/cleanup.c` — Reclaimable space 

reporting and safe quarantine, move, or confirmed deletion helpers that keep destructive actions isolated from core 

scanning logic.

Building and Usage

From the `project` directory, run `make` to compile the `dupescan` executable. By 

default, running `./dupescan <directory>` performs a read-only scan and outputs each detected duplicate group alongside 

file sizes, file paths, and total reclaimable space. Once the report has been reviewed, optional cleanup flags can be used 

to quarantine or remove redundant copies safely.    
    
    
  Comment : You have right to copy anything from anywhere.

