# Test Metadata Repository: Incomplete Structure

This repository has global configuration but is missing the `teams/` and `types/` directories.
Used for testing structure validation in RepoRoller integration tests.

## Structure

- `global/defaults.toml` - Valid global configuration
- `teams/` - **MISSING**
- `types/` - **MISSING**

## Purpose

Tests that RepoRoller gracefully handles incomplete metadata repository structure
and documents whether it tolerates missing directories or reports an error.
