# PLY-151: Fix pCloud API Abuse in HeuristicDiscovery

**Status**: URGENT - Critical Performance Issue
**Priority**: Critical
**Type**: backend

## Problem Description

**Root Cause Identified**: `HeuristicDiscovery.kt:24` calls `listAllFilesRecursively("/")` which recursively scans the user's ENTIRE pCloud storage, causing hundreds of unnecessary API calls on every app startup.

### Real-Time Evidence Captured
```
makeAuthenticatedRequest called with endpoint: /listfolder?path=/pCloud Backup/orac/Documents (1)/BBCBOOKS/BOOKS/MASTERINGASSEMBLYCODE/IMPRESSION/!FONTS/ROCKWELL/LIGHT
```

### Impact
- App scanning user's book collections, fonts, documents, assembly code directories
- Hundreds of API calls for non-music content
- Severe user experience degradation on app startup
- Inefficient use of pCloud API quota

## Objective

Replace the inefficient recursive root scanning with targeted music folder discovery to drastically reduce API calls and improve user experience.

## Technical Requirements

### 1. Replace Root Scanning Logic
- **Current**: `listAllFilesRecursively("/")` starts from pCloud root
- **Target**: Focus on specific music directories only

### 2. Implement Targeted Music Discovery
- Target common music folder paths:
  - `/Music`
  - `/pCloud Backup/Music`
  - `/Downloads/Music`
  - Other common music directory names

### 3. Content-Type Filtering
- Use pCloud API's content-type filtering capabilities
- Filter for `audio/mpeg`, `audio/mp3`, `audio/flac`, etc.
- Skip directories that don't contain audio files

### 4. Smart Directory Detection
- Implement heuristic directory name matching for music folders
- Skip obvious non-music directories (Documents, Fonts, Books, etc.)

## Implementation Strategy

1. **Phase 1**: Analyze current `HeuristicDiscovery.kt` implementation
2. **Phase 2**: Implement targeted music folder discovery
3. **Phase 3**: Add content-type filtering
4. **Phase 4**: Test with TDD approach to ensure no regression

## Success Criteria

- ✅ Eliminate recursive root directory scanning
- ✅ Reduce API calls by 90%+ (from hundreds to <10 for typical music collections)
- ✅ Maintain same music discovery capability 
- ✅ No functional regression in music file detection
- ✅ Significantly improved app startup performance

## Files to Modify

- `app/src/main/java/com/foxy/player/music/HeuristicDiscovery.kt` - Primary fix location
- Related pCloud API integration files as needed

## Related Issues

- Builds on PLY-125 Enhanced Album Discovery Service foundation
- Will enhance PLY-150 Background Music Discovery Service efficiency
- Critical for user experience improvement

---

**Created**: Based on critical issue discovery during PLY-150 implementation
**Reporter**: Captain Scarlet
**Assignee**: Captain Scarlet