# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Changed

- The Docker image is built on Alpine 3.25 and Bundler 4.1.0, up from Alpine
  3.24 and Bundler 4.0.25. Alpine 3.25's `nodejs` package moves the image to
  Node 26, and `.nvmrc` and the README now give Node 26 for local development
  and the Playwright tests.

## [2.3.6] - 2026-12-09

### Changed

- The Docker image is built on Ruby 3.4.13 and Bundler 4.0.25, up from Ruby
  3.4.12 and Bundler 4.0.11. Yarn is updated to 4.19.0.

### Security

- Updated Ruby gems to clear the open Dependabot alerts, keeping to minor and
  patch versions: Rails 8.1.4 to 8.1.4.1, `rack` 3.2.9, `addressable` 2.10.0,
  `loofah` 2.25.3, `nokogiri` 1.19.7, `rails-html-sanitizer` 1.7.2,
  `websocket-driver` 0.9.2 and `websocket-extensions` 0.3.0.
- Updated JavaScript dependencies used by the Playwright and ESLint tooling:
  `cross-spawn` 7.1.2, `node-gyp` 13.1.0 and `tar` 7.5.24.

## [2.3.5] - 2026-10-27

### Changed

- Restricted the E2E workflow to pre-production, updated GitHub Actions versions,
  added a warning against concurrent deploys, and consolidated the README environment, credentials and
  observability documentation
  [frontend-backlog#114](https://github.com/epimorphics/frontend-backlog/issues/114).
- The Docker image is built on Ruby 3.4.12 and Alpine 3.24, up from Ruby 3.4.9
  and Alpine 3.23. The Alpine version is now set only in the `Dockerfile`; the
  `Makefile` no longer overrides it.

### Security

- Updated Ruby gems to clear the open Dependabot alerts, keeping to minor and
  patch versions: Rails 8.1.3 to 8.1.4 (Active Storage), `concurrent-ruby`
  1.3.8, `crass` 1.0.8, `faraday` 2.15.1, `json` 2.21.2, `loofah` 2.25.2,
  `mail` 2.9.1, `rails-html-sanitizer` 1.7.1, `rubyzip` 3.7.0,
  `websocket-driver` 0.8.2 and `yard` 0.9.45.
- Updated JavaScript dependencies used by the Playwright and ESLint tooling:
  `undici` 6.29.1, `tar` 7.5.22 and `brace-expansion` 5.0.12.

## [2.3.4] - 2026-07-30

### Fixed

- Fixed invalid `aria-labelled-by` attributes on the report type selection page, corrected to `aria-labelledby` [#207](https://github.com/epimorphics/standard-reports-ui/issues/207).
- Added missing `<legend>` elements to fieldsets across the report design workflow for screen reader accessibility.
- Shortened overly long image alt text on the report type selection page.

## [2.3.3] - 2026-07-14

### Added

- Added log-lines to `ApiPrometheusSubscriber` on connection failure and service exception events [#208](https://github.com/epimorphics/standard-reports-ui/issues/208).
- Added an `ApiPrometheusSubscriberTest` [#208](https://github.com/epimorphics/standard-reports-ui/issues/208).

### Changed

- Updated `yarn` to `4.17.1`

## [2.3.2] - 2026-05

### Added

- Added Playwright E2E test suite for the report generator
  [#202](https://github.com/epimorphics/standard-reports-ui/issues/202)

### Changed

- Pinned gem versions and removed unused dependencies
  [#200](https://github.com/epimorphics/standard-reports-ui/issues/200)
- Aligned GitHub Actions and linting config with sibling apps
- Improved README with more detail on setup, tech stack, and updated release process
- Removed dead code and unused githooks

### Fixed

- Fixed linting errors including vendor file exclusion and version file lint issue
- Fixed E2E test reliability: wait for Leaflet features before interacting with map

## [2.3.1] - 2026-04

- Upgraded ruby to `3.4.9` [#191](https://github.com/epimorphics/standard-reports-ui/issues/191)
- Updated front page guidance notes [#192](https://github.com/epimorphics/standard-reports-ui/issues/192)

## [2.3.0] - 2026-01

### Added

- Introduced Capybara feature test support with scenario DSL.
  [#155](https://github.com/epimorphics/standard-reports-ui/issues/155)
- Enabled Sass source maps for front-end debugging in development
- Added Autoprefixer with source map generation for CSS debugging
- Added root CSS variables for consistent styling

### Changed

- Corrected county selection validation to handle mismatched values.
  [#155](https://github.com/epimorphics/standard-reports-ui/issues/155)
- Replaced `sass-rails` with `dartsass-sprockets` for Dart Sass compatibility
  [#182](https://github.com/epimorphics/standard-reports-ui/issues/182)
- Updated `lr_common_styles` gem (includes Bootstrap 5)
- Modernised stylesheets with Bootstrap conventions
- Improved form control layout and button styles
- Enhanced report styling with improved font sizes and spacing
- Updated report detail toggle text for clarity
- Simplified layout templates by removing unnecessary elements
- Improved Sentry initialisation with better environment control
- Streamlined Makefile for improved development workflow
- Configured Sass compression in production for smaller bundles
- Resolved open-ended gem versioning warnings by setting explicit minimum
  versions for Faraday and its middleware dependencies.

### Fixed

- Refactored test dependencies for improved maintainability.
  [#155](https://github.com/epimorphics/standard-reports-ui/issues/155)

### Removed

- Removed deprecated `sass-rails` gem and redundant dependencies

## [2.2.2] - 2025-11

### Changed

- Updated Ruby on Rails framework and related dependencies for improved security
  and performance
- Modernised dependency constraints with more flexible version ranges for
  improved resolution
- Updated HTTP libraries including Faraday to latest versions for better
  compatibility
- Upgraded private and organisation-specific dependencies to latest builds
- Test logging adjusted to respect log level and reduce logs displayed unless
  debugging

### Removed

- Removed deprecated `config.active_support.to_time_preserves_timezone`
  configuration for Rails 8.1+ compatibility

### Security

- Updated Rack and related dependencies to resolve security vulnerabilities
  [#176](https://github.com/epimorphics/standard-reports-ui/issues/176)
- Upgraded framework dependencies to address known security issues
  [#176](https://github.com/epimorphics/standard-reports-ui/issues/176)

## [2.2.1] - 2025-08

### Changed

- LR Common Styles gem updated to continue to address security issues
- Dependencies upgraded, including Rails, to address security issues
- Environment configs improved for logging and error tracking
- Tooling and lock files updated for smoother development
- Comments and messaging across scripts clarified and reorganised

### Added

- Documentation for automation and workflow setup

### Removed

- Non-essential automation steps for clarity

## [2.2.0] - 2025-07

### Changed

- Gem dependencies updated for compatibility and performance
- String handling refactored with a new helper method
- Consistent styling ensured for disabled buttons
- Methods updated for clearer naming and logic flow
- Bundler command execution and error logging improved

## [2.1.2] - 2025-07

### Changed

- Ruby updated to 3.4.4 and Alpine to 3.22 in Docker setup
- Environment helper introduced for enhanced UI context
- Asset management refined in build processes
- Styling components upgraded for consistency
- RuboCop rules selectively applied with annotations
- `lr_common_styles` gem version bumped for GA Tag updates

### Added

- dotenv and byebug for dev/test environments
- Support for custom docker `RUN_VAR`s

### Removed

- Deprecated uglifier dependency

## [2.1.1] - 2025-06

### Fixed

- Current data ensured to contain the expected geographic boundaries
- Hard coded lists replaced with external data files

### Changed

- Error handling added for JSON loading
- Naming conventions refined to adhere to coding standards

## [2.1.0] - 2025-05

### Added

- Structured logging implemented using JSON format, improving readability and
  integration with logging services
- Log level configuration added via environment variable
- Pre-commit and post-commit hooks added for code quality checks and testing
- Development environment configuration and Procfile introduced for easier local
  setup
- New gems added to improve application functionality

### Changed

- Sentry reconfigured for better error tracking in development and production
  environments
- Dependencies updated
- Rubocop updated and helpers and models adjusted via rubocop

## [2.0.2] - 2024-12

### Changed

- Variables ensured to either fail quietly via safe navigation or are set to a
  default value to prevent errors in the application
- Error template path updated to use `Rails.public_path` as well as contain the
  `html` extension to ensure the correct template is rendered
- Error metrics reporting improved to ensure that logging always happens with
  the appropriate severity depending on the exception status while reducing the
  types of errors that can trigger an error metric and therefore a notification
  in slack [GH-149](https://github.com/epimorphics/hmlr-linked-data/issues/149)

## [2.0.1] - 2024-12

### Fixed

- Bug fixed that was causing an internal application error in `ReportManagerApi`

## [2.0.0] - 2024-12

### Changed

- All gems updated by regenerating `Gemfile.lock`
  - Alpine upgraded to `3.20`
  - Rails upgraded to `7.2.2`
  - Ruby upgraded to `3.3.5`

---

## 1.6.0 - 2024-10

- (Dan) Updates ruby version to 2.7.8 and alpine version to 3.16
  [GH-143](https://github.com/epimorphics/standard-reports-ui/issues/143)

## 1.5.4 - 2024-10

- (Jon) Wrapped the Internal Error Instrumentation in an `unless` block to
  ensure the application does not report internal errors to the Prometheus
  metrics when the error is a 404 or 422 thereby reducing the noise in the Slack
  alerts channel
- (Jon) Updated the application exceptions controller to instrument the
  `ActiveSupport::Notifications` for internal errors
  [GH-139](https://github.com/epimorphics/standard-reports-ui/issues/139)
- (Jon) Updated `config/initializers/prometheus.rb` to include the `Middleware
  instrumentation` fix for the 0 memory bug by notifying Action Dispatch
  subscribers on Prometheus initialise
  [GH-139](https://github.com/epimorphics/standard-reports-ui/issues/139)
- (Jon) Updated `config/puma.rb` to include metrics plugin and port information
  for the metrics endpoint as environment variable, with default, to enable
  running multiple sibling HMLR apps locally if needed without port conflicts
  [GH-139](https://github.com/epimorphics/standard-reports-ui/issues/139)
- (Jon) Updated the `lr_common_styles` gem to the latest 1.9.9 patch release.
- (Jon) Moved all mirrored configuration settings from individual environments
  into the application configuration to reduce the need to manage multiple
  sources of truth
- (Jon) Implemented improved boilerplate metrics integration to offer analysis
  of current application usage stats
- (Jon) Added `process_threads` gauge to prometheus metrics alongside isolating
  thread counts to specific status' as per the Rails thread documentation
  [GH-148](https://github.com/epimorphics/hmlr-linked-data/issues/148)
- (Jon) Updated the approach to resolve
  [GH-142](https://github.com/epimorphics/hmlr-linked-data/issues/142)
- (Jon) Excluded prometheus metrics from the testing environment to reduce noise
  in the logs
- (Jon) Added `puma-metrics` gem to provide base metrics for the Puma web server
- (Jon) Added the `internal_error_event` metric to the improved error controls
- (Jon) Tweaked the application controller to improve error control and display
  provided message in themed pages to match the rest of the application
- (Jon) Added `puma.stats` to footer template in development environment only,
  again as per the approach in the [`LR_Common_Styles`
  gem](https://github.com/epimorphics/lr_common_styles/releases/tag/1.9.6)
- (Jon) Reorganised makefile targets alphabetically as well as mirrored other
  improvements from the other applications in the suite
- (Jon) Updated .rubocop.yml primarily reorganising the rules alphabetically as
  well as adding `CountAsOne` to both `Metrics/ClassLength` and
  `Metrics/MethodLength`; includes files with removed earlier disabling of said
  rules!
- (Jon) Updated `.gitignore` to include ignoring `byebug` history as well as
  sets the tmp directory ignore to be anywhere, not just at the project root
- (Dan) Fixes bug XXS vulnerability
  [133](https://github.com/epimorphics/standard-reports-ui/issues/133)
- (Dan) Update the error messages for the postcode selectors step 3/7 so each
  error message is unique to the postcode selector
  [120](https://github.com/epimorphics/standard-reports-ui/issues/120)
- (Dan) Updates alt text for screenshots of example reports
  [115](https://github.com/epimorphics/standard-reports-ui/issues/115)
- (Dan) Updates report page styles so links are underlined and gives download
  report page a seperate page title
- (Dan) Updates gemfile to use v1.9.5 lr_common_styles
- (Dan) Updates the page titles throughout the app
  [116](https://github.com/epimorphics/standard-reports-ui/issues/116)
- (Dan) Updates the button text on reports page to be dynamic and adds aria
  labels to help screen readers
  [119](https://github.com/epimorphics/standard-reports-ui/issues/119)
- (Dan) Update the error message for the postcode selectors step 3/7
  [120](https://github.com/epimorphics/standard-reports-ui/issues/120)
- (Dan) Update the error message for the postcode selectors step 3/7
  [120](https://github.com/epimorphics/standard-reports-ui/issues/120)
- (Dan) Updates step 3/7 to return user input rather than false when user inputs
  invalid value
  [118](https://github.com/epimorphics/standard-reports-ui/issues/118)
- (Dan) Adds underline text to laning page of standard reports and to help
  link[114](https://github.com/epimorphics/standard-reports-ui/issues/114)
- (Dan) Styled the help button to match PPD
  [117](https://github.com/epimorphics/standard-reports-ui/issues/117)
- (Dan) Adds more descriptive text to action buttons on the report page
  [115](https://github.com/epimorphics/standard-reports-ui/issues/115)

## 1.5.2 - 2023-11-27

- (Jon) Updated the `lr_common_styles` gem to the latest 1.9.3 patch release.

## 1.5.1 - 2023-11-23

- (Jon) Updated the `lr_common_styles` gem to the latest 1.9.2 patch release.
  - Also includes minor patch updates for gems, please see the `Gemfile.lock`
  for details.

## 1.5.0.1 - 2023-07-11

- (Jon) Updated the `app/controllers/application_controller.rb` to include the
  `before_action` for the `change_default_caching_policy` method to ensure the
  default `Cache-Control` header for all requests is set to 5 minutes (300
  seconds).

## 1.5.0 - 2023-07-05

- (Jon) This sets the cache control headers to be public and cacheable with a
  retry limit of 5 mins as per the other cache settings.
  [GH-114](https://github.com/epimorphics/hmlr-linked-data/issues/114)
- (Jon) Primarily to add the Request ID in the headers to pass to SR Manager but
  also including the addition of the `detailed_request_log` to match the other
  apps and additional debugging messages while in development
  [GH-124](https://github.com/epimorphics/hmlr-linked-data/issues/124)
- (Jon) Keeping with the logging improvements this change rewrites the messages
  passed to the logging gem to ensure the included details are simple and
  straight to the point. This should also improve the issues reported in
  [GH-117](https://github.com/epimorphics/hmlr-linked-data/issues/117) , at
  least from the front-end point of view!
- (Jon) Updated the [README](README.md) to include the `API_SERVICE_URL`
  variable to ensure the local `standard_reports_manager` instance is used in
  the test environment.
- (Jon) Ensures we're using the latest version of `json_rails_logger` as well as
  other minor and patch updated gems

## 1.4.4 - 2023-06-07

- (Jon) Updated the `json_rails_logger` gem to the latest 1.0.1 release.
  - Also includes minor patch updates for gems, please see the `Gemfile.lock`
  for details.

## 1.4.3 - 2023-06-03

- (Jon) Updated the `json_rails_logger` gem to the latest 1.0.0 release.

## 1.4.2 - 2023-03-10

- (Jon) Added a cli recommendation for running the `sr-manager` locally;
  resolved a markdown linting issue with using HTML in markdown; as well as
  fixed a simple typo in the `localhost:3001` port example
- (Jon) Refactors the elapsed time calculated for API requests to be resolved as
  microseconds rather than milliseconds. This is to improve the reporting of the
  elapsed time in the system tooling logs.
- (Jon) Minor text changes to the `Gemfile` to include instructions for running
  Epimorphics specific gems locally during the development of those gems.
- (Jon) Updated the production `json_rails_logger` gem version to be at least
  the current version `~>1.3.5` (this is to cover out of sync release versions)
- (Jon) Updated the production `lr_common_styles` gem version to be at least the
  current version `~>1.9.1` (this is to cover out of sync release versions)
- (Jon) Refactored better guards in `entrypoint.sh` to ensure the required env
  vars are set accordingly or deployment will fail noisily.
- (Jon) Refactored the version cadence creation to include a SUFFIX value if
  provided; otherwise no SUFFIX is included in the version number.

## 1.4.1 - 2022-07-11

- (Jon) Set the default root path environment variable to be
 `/app/standard-reports` in the production environment as well as updated
  variable requests to use `fetch` to future proof the codebase

## 1.4.0 - 2022-04-07

- (Ian) Adopt all of the current Epimorphics best-practice deployment patterns,
  including shared GitHub actions, updated Makefile and Dockerfile, Prometheus
  monitoring, and updated version of Sentry.
- (Ian) Updated the README as part of handover.

## 1.3.7

- (Jon) Add Folkestone and Hythe to district names.

## 1.3.6 - 2021-10-22

- (Joseph) Add North and West Northamptonshire to county names.
- (Joseph) Add Bournemouth, Christchurch and Poole to county names.
- (Joseph) Add Somerset West and Taunton to district names.
- (Joseph) Add East Suffolk to district names.
- (Joseph) Add West Suffolk to district names.

## 1.3.5

- (Mairead) Added deployment sub repo and assisting deployment files
- (Mairead) Added Object.assign polyfill

## 1.3.4 - 2021-06-25

- (Joseph) Small config change to allow linking to privacy notice.

## 1.3.3 - 2021-03-08

- Switch from Travis to Github actions for CI tests
- dependency updates

## 1.3.2

- added the accessibility statement

## 1.3.1 - 2020-09-22 (Ian)

- added skip-to-main-content link

## 1.3.0 - 2020-09-21 (Ian)

Updates to improve WCAG compliance, including:

- remove `.text-muted` on some elements to improve colour contrast
- ensure that hidden elements are not tabbable
- ensure that form elements have unique IDs
- add aria-label to ensure that action intents are clear and unique
- use standard button styles for the form actions

## 1.2.2 - 2020-07-06

- Updates to Gem dependencies following some CVE warnings

## 1.2.1 - 2020-03-19

- Updates to various gem dependencies following some CVE warnings, but keeping
  Rails at version 5 for now.

## 1.2.0 - 2019-12-17

- Changed minor version number as we've switched to using a separate Sentry
  project for this app.

## 1.1.3 - 2019-12-11

- Add validation to avoid SPARQL-injection attack via postal codes

## 1.1.2 - 2019-12-09

- Add `ActionController::BadRequest` to the list of exceptions that Sentry will
  ignore

## 1.1.1 - 2019-10-10

- General update of gem dependencies
- Address deprecation warnings in MiniTest expectations
- Added changelog
