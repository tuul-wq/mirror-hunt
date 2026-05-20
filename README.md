# Mirror Hunt

Mirror Hunt is a command-line tool for finding visually identical or near-identical images across one or more directories.

The project is intended for cleaning up large photo collections, backup folders, download directories, and other image-heavy archives where byte-for-byte duplicate detection is not enough.

## Purpose

Large image libraries often contain duplicates that are not exact file copies: re-exported photos, resized versions, renamed files, or the same image scattered across different folders. Mirror Hunt aims to detect those visual duplicates using perceptual image hashing and present them in reviewable groups before anything is deleted.

## Goals

- Scan one or more directories for image files.
- Filter images by explicit file extensions such as `jpg`, `png`, or `webp`.
- Compare images using perceptual hashing instead of raw file bytes.
- Group visually similar images with match scores and basic metadata.
- Let users review each duplicate group interactively before deleting anything.
- Handle large image collections efficiently with parallel processing.
- Support macOS and Linux.

## Planned CLI

The exact interface may change while the project is under development, but the intended usage is:

```sh
mirror_hunt --dirs ~/Photos ~/Downloads --ext jpg,png,webp --threshold 90
```

Example strict deduplication run:

```sh
mirror_hunt --dirs ~/Backups/photos --ext jpg --threshold 98
```

## How It Works

1. Walk the provided directories and collect files matching the selected extensions.
2. Decode supported images and compute perceptual hashes.
3. Compare hashes to find images above the configured similarity threshold.
4. Print duplicate groups with paths, metadata, and match scores.
5. Optionally step through groups interactively and confirm which files to delete.

By default, the newest file in a duplicate group is planned to be treated as the suggested keep candidate.

## MVP Scope

Mirror Hunt's initial scope includes:

- CLI flags for directories, file extensions, and similarity threshold.
- Parallel directory walking and image hashing.
- Perceptual hash-based similarity comparison.
- Text-based terminal output of duplicate groups.
- Interactive per-group deletion confirmation.
- Newest-file-as-default-keep heuristic.

## Out Of Scope For MVP

- Graphical user interface.
- Rich TUI with terminal image rendering.
- Automatic deletion without confirmation.
- Cloud storage or network path integrations.
- Video files or non-image formats.

## Limitations

Perceptual hashing is an approximation. A high similarity score does not guarantee that two images are identical to a human viewer, and a lower score may still represent images that are related. Users should review results before deleting files.

The MVP is planned as a text-only tool. Terminal image previews may be considered later.

## Dependencies

Planned core dependencies include:

- [`image_hasher`](https://github.com/qarmin/img_hash) for perceptual hashing.
- [`image`](https://github.com/image-rs/image) for image decoding.
- [`ratatui`](https://github.com/ratatui/ratatui) may be considered later for a future TUI layer.

## Status

Mirror Hunt is in early development.
