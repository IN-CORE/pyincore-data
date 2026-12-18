# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [1.1.0] - 2027-01-11

### Changed
- Minimum Python raised to 3.11 and NumPy upgraded to 2.4 [#139](https://github.com/IN-CORE/pyincore-data/issues/139)
- Minimum pyincore raised to 1.23.0, the first release that allows NumPy 2 [#139](https://github.com/IN-CORE/pyincore-data/issues/139)
- Conda and pip build pipelines updated for Python 3.11 [#142](https://github.com/IN-CORE/pyincore-data/issues/142)

### Fixed
- Census API requires an API key; read it from `CENSUS_API_KEY` or an `api_key=` argument and raise a clear error when it is missing or invalid [#138](https://github.com/IN-CORE/pyincore-data/issues/138)
- Require brotli-python 1.2.1 or newer in conda environments to fix CVE-2026-111497 (Broccoli2Shell) [#147](https://github.com/IN-CORE/pyincore-data/issues/147)

## [1.0.0] - 2025-07-21

### Added
- Conversion of NSI data to IN-CORE building inventory data for Earthquake and Tsunami [#96](https://github.com/IN-CORE/pyincore-data/issues/96)
- Midwest and Eastcoast building mapping for NSI building inventory process [#106](https://github.com/IN-CORE/pyincore-data/issues/106)
- Conversion statistics in NSI building inventory process [#107](https://github.com/IN-CORE/pyincore-data/issues/107)
- Automatic determination of the region by the fips code [#108](https://github.com/IN-CORE/pyincore-data/issues/108)
- Geopackage support for NSI building inventory conversion [#117](https://github.com/IN-CORE/pyincore-data/issues/117)
- GitHub action to check linting [#122](https://github.com/IN-CORE/pyincore-data/issues/122)
- NSI building inventory mapping for hurricane [#125](https://github.com/IN-CORE/pyincore-data/issues/125)
- New fields for hurricane mapping for wind and flood in NSI building inventory [#129](https://github.com/IN-CORE/pyincore-data/issues/129)
- Placeholders for future analysis with new fields in NSI building inventory [#130](https://github.com/IN-CORE/pyincore-data/issues/130)

### Fixed
- Certification error in github action's unit test [#119](https://github.com/IN-CORE/pyincore-data/issues/119)
- Documentation docker container generation error in github action [#120](https://github.com/IN-CORE/pyincore-data/issues/120)
- SSL certificate error in GitHub action [#128](https://github.com/IN-CORE/pyincore-data/issues/128)

## [0.8.0] - 2025-02-20

### Added
- Utils for NSI data manipulation [#49](https://github.com/IN-CORE/pyincore-data/issues/49)
- Methods for getting FIPS related information [#94](https://github.com/IN-CORE/pyincore-data/issues/94)

### Changed
- Conda build to include package format argument [#97](https://github.com/IN-CORE/pyincore-data/issues/97)
- Production URL update [#99](https://github.com/IN-CORE/pyincore-data/issues/99)

### Fixed
- Documentation container tagging error by github action [#90](https://github.com/IN-CORE/pyincore-data/issues/90)

## [0.7.0] - 2024-10-23

### Added
- Apply Black formatter [#83](https://github.com/IN-CORE/pyincore-data/issues/83)

### Fixed
- Fixed the pypi publish of the package [#87](https://github.com/IN-CORE/pyincore-data/issues/87)

## [0.6.3] - 2024-06-12

### Added
- Google Analytics to the documentation. [#78](https:///github.com/IN-CORE/pyincore-data/issues/78)

## [0.6.2] - 2024-02-07

### Fixed
- Sphinx documentation build error. [#72](https://github.com/IN-CORE/pyincore-data/issues/72)

## [0.6.1] - 2023-12-13

### Changed
- Clean dependencies [#65](https://github.com/IN-CORE/pyincore-data/issues/65)

## [0.6.0] - 2023-03-15

### Added
- Added CensusUtil functions to provide demographic data for county and nation from Housing Household Recovery 
  notebook. [#269](https://github.com/IN-CORE/pyincore/issues/269)

### Changed
- Made census util to provide dataset object. [#51](https://github.com/IN-CORE/pyincore-data/issues/51)

## [0.5.2] - 2022-09-14

### Added
- GitHub action for building and publish the package to conda and pypi. [#44](https://github.com/IN-CORE/pyincore-data/issues/44)

## Changed
- Updated ipyleaflet and refactored. [#42](https://github.com/IN-CORE/pyincore-data/issues/42)

## [0.5.1] - 2022-07-27

### Changed
- Updated conda library dependency. [#38](https://github.com/IN-CORE/pyincore-data/issues/38)

## [0.5.0] - 2022-06-29

### Changed
- Refactored Census Util with generalizing the methods. [#30](https://github.com/IN-CORE/pyincore-data/issues/30)
- Made pyincore build with legacy naming for pypi publish. [#31](https://github.com/IN-CORE/pyincore-data/issues/31)

## [0.4.1] - 2022-3-31

### Fixed
- Documentation doesn't show the content properly. [#21](https://github.com/IN-CORE/pyincore-data/issues/21)

## [0.4.0] - 2022-03-30 

### Added
- Parameters for regulating data to Census utility. [#21](https://github.com/IN-CORE/pyincore-data/issues/21)
- Create a general method for obtaining the census data. [#22](https://github.com/IN-CORE/pyincore-data/issues/22)

### Changed
- Renamed master branch to main. [#17](https://github.com/IN-CORE/pyincore-data/issues/17)

### Fixed
- Auto build of documentation container. [#19](https://github.com/IN-CORE/pyincore-data/issues/19)
- Pytest error in github action. [#20](https://github.com/IN-CORE/pyincore-data/issues/20)

## [0.3.0] - 2021-10-27

### Added
- release script for building documentation automatically. [#1](https://github.com/IN-CORE/pyincore-data/issues/1)
- Automatic documentation container build and publish. [#7](https://github.com/IN-CORE/pyincore-data/issues/7)
- Conda build recipe for publishing the pyincore-data to conda channel. [#5](https://github.com/IN-CORE/pyincore-data/issues/5)
- CensusUtil's output as geopackage data fromat. [#4](https://github.com/IN-CORE/pyincore-data/issues/4)
- Unit-test added to github action. [#11](https://github.com/IN-CORE/pyincore-data/issues/11)

## [0.2.0] - 2021-09-01

### Added
- Ipyleaflet mapping to census house dislocation data acquisition method. [INCORE1-1375](https://opensource.ncsa.illinois.edu/jira/browse/INCORE1-1375)

## [0.1.0] - 2021-07-28

### Added
- repository and necessary files [INCORE1-1279](https://opensource.ncsa.illinois.edu/jira/browse/INCORE1-1279)
- documentations for pyincore-data [INCORE1-1281](https://opensource.ncsa.illinois.edu/jira/browse/INCORE1-1281)
- census data acquisition for household dislocation [INCORE1-1273](https://opensource.ncsa.illinois.edu/jira/browse/INCORE1-1273)
