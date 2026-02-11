# Changelog

All notable changes to Text to Colorgrid.

## [1.2.0] - 2025-02-10

### Added
- CHANGELOG.md to track project changes
- Fixed tab switching functionality
- Improved decode panel functionality
- Better stats display after encoding/decoding

### Fixed
- Tab switching now works correctly (was broken)
- Decode panel properly shows decoded results
- Character counter displays correctly

### Technical
- High-density encoding: 3 bytes per pixel using full RGB
- Can store ~50KB of text in a 300x300 image
- Supports text, links, and MIDI file encoding

## [1.1.0] - 2025-02-04

### Added
- Multiple encoding modes: Text, Link, MIDI
- Drag and drop file support
- Copy to clipboard functionality
- Download as PNG

## [1.0.0] - 2025-02-03

### Initial Release
- Basic text to colorgrid encoding
- 8-color palette (3 bits per color)
- Encode and decode functionality
