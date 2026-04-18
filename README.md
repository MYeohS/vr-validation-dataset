# VR Validation Dataset

This directory contains processed and anonymized data for two tasks in a VR validation study:

- `Decision-making`
- `Movement`

The data in this folder is prepared for public release.

## Directory Structure

- `Decision-making/`
  - `Data/Experiment-1` to `Data/Experiment-8`
  - `Constru-decision making.json`
- `Movement/`
  - `Data/C-050-180-180` to `Data/C-180-180-180`
  - `Construct/Constru-*.json`

## Data Summary

- `Decision-making/Data` contains `256` JSON files.
- `Movement/Data` contains `845` JSON files.
- `Decision-making` participant IDs range from `001` to `032`.
- `Movement` participant IDs range from `001` to `047`.
- Shared participants use the same numeric ID across both tasks.

## Anonymization

- Participant names have been replaced with numeric IDs.
- File names and the `playerName` field use the same anonymized ID.
- No Chinese participant names are retained in the released `Decision-making` and `Movement` data.
- External cover image URLs have been removed from the public-facing decision-making configuration file.

## Experimental Notes

- The partition (septum) length used in the experiment was `1.2 m`.
- Movement condition labels such as `C-050-180-180` are preserved as experimental condition codes.
- The decision-making task folders are labeled as `Experiment-1` to `Experiment-8`.

## JSON Format

Each trajectory JSON file contains fields such as:

- `platformName`
- `constructionName`
- `gameName`
- `gameFolderName`
- `playerName`
- `characterType`
- `born`
- `paths`
- `pathLength`
- `gameTime`
- `isFinish`
- `collisions`

The `paths` field stores timestamped position, rotation, and animation records for one participant in one task condition.

## Configuration Files

- `Decision-making/Constru-decision making.json` stores the scene configuration for the decision-making task.
- `Movement/Construct/Constru-*.json` stores the scene configuration for each movement condition.

## Notes for Reuse

- Numeric participant IDs are anonymized identifiers only.
- The IDs do not encode participant order, demographics, or group membership.
- If you use these data in analysis, keep the original condition codes and task folders unchanged.
