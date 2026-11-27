# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 27 November 2026
### Added
- Swedish address fields in the checkout: Street Name, Housenumber, Addition, County labels, and a postcode placeholder and input mask (`123 45`)
- A Sweden-specific checkout grid layout where the country field spans the full width

### Fixed
- Swedish settings are applied only when Sweden (SE) is selected as country
- Separate layout handles for the billing and shipping address, so both addresses get the Swedish settings

