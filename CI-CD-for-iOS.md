# CI/CD for iOS

Continuous Integration and Continuous Delivery/Deployment (CI/CD) is the practice of automatically building, testing, analyzing, signing, and distributing an iOS application.

For iOS development, CI/CD is especially important because the build and release process involves:

- Xcode
- Swift / Objective-C
- Unit and UI tests
- Code signing
- Provisioning profiles
- Apple Developer Program
- App Store Connect
- TestFlight
- App Store distribution

A well-designed CI/CD pipeline reduces manual work, catches problems early, and makes releases repeatable.

---

# 1. CI vs CD

## Continuous Integration — CI

Continuous Integration means automatically validating every code change before it becomes part of the main codebase.

Typical CI steps:

```text
Developer
   ↓
Create Branch
   ↓
Commit
   ↓
Push
   ↓
Pull Request
   ↓
Build
   ↓
Unit Tests
   ↓
UI Tests
   ↓
Lint / Static Analysis
   ↓
Code Review
   ↓
Merge
```

### Main goal

Detect problems as early as possible.

Examples:

- Compilation errors
- Unit test failures
- UI test failures
- SwiftLint violations
- Dependency problems
- Incorrect project configuration
- Architecture violations
- Code quality issues

---

# 2. Continuous Delivery vs Continuous Deployment

## Continuous Delivery

Every successful change is prepared so it can be released.

For example:

```text
Code
 ↓
Build
 ↓
Test
 ↓
Archive
 ↓
Sign
 ↓
Upload to TestFlight
 ↓
Manual approval
 ↓
App Store Release
```

The release step requires manual approval.

---

## Continuous Deployment

The release is completely automated.

```text
Code
 ↓
Build
 ↓
Test
 ↓
Archive
 ↓
Sign
 ↓
TestFlight
 ↓
App Store
```

After the pipeline succeeds, the application can automatically be submitted/released according to the configured workflow.

### Important

Continuous Deployment does not necessarily mean that every commit should go directly to the App Store.

A common production setup is:

```text
Pull Request
    ↓
CI
    ↓
main
    ↓
Build + Test
    ↓
TestFlight
    ↓
QA / Product Approval
    ↓
Production Release
```

---

# 3. Why CI/CD Is Important for iOS

Without CI/CD, developers may manually perform:

1. Pull latest code
2. Open Xcode
3. Resolve dependencies
4. Select a scheme
5. Build
6. Run tests
7. Archive
8. Select signing certificate
9. Select provisioning profile
10. Export IPA
11. Upload to App Store Connect
12. Add testers
13. Submit for review

This creates several problems:

- Human error
- Different developer environments
- Forgotten tests
- Incorrect signing configuration
- Manual release mistakes
- Difficult rollback
- Slow release process
- Lack of release consistency

CI/CD automates these repetitive operations.

---

# 4. Typical iOS CI/CD Pipeline

A production iOS pipeline can look like this:

```text
                    ┌──────────────┐
                    │   Developer  │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ Git Branch   │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ Pull Request │
                    └──────┬───────┘
                           │
                           ▼
                 ┌─────────────────────┐
                 │        CI           │
                 │                     │
                 │ Checkout            │
                 │ Install Dependencies│
                 │ Build               │
                 │ Unit Tests          │
                 │ UI Tests            │
                 │ SwiftLint           │
                 │ Static Analysis     │
                 └──────────┬──────────┘
                            │
                       Success
                            │
                            ▼
                     ┌────────────┐
                     │   Merge    │
                     └─────┬──────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Build Release   │
                  │ Archive         │
                  │ Code Signing    │
                  └────────┬────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │  TestFlight  │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ QA / Product │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ App Store    │
                    └──────────────┘
```

---

# 5. Main iOS CI/CD Tools

There are several options for implementing CI/CD for an iOS project.

| Tool           |         CI |         CD |         macOS |       iOS Signing | TestFlight | App Store |
| -------------- | ---------: | ---------: | ------------: | ----------------: | ---------: | --------: |
| GitHub Actions |          ✅ |          ✅ |             ✅ | Manual / Fastlane |          ✅ |         ✅ |
| Xcode Cloud    |          ✅ |          ✅ | Apple managed |        Integrated |          ✅ |         ✅ |
| Bitrise        |          ✅ |          ✅ |             ✅ |        Integrated |          ✅ |         ✅ |
| Codemagic      |          ✅ |          ✅ |             ✅ |        Integrated |          ✅ |         ✅ |
| CircleCI       |          ✅ |          ✅ |         macOS | Manual / Fastlane |          ✅ |         ✅ |
| Jenkins        |          ✅ |          ✅ |  Self-managed |            Manual |          ✅ |         ✅ |
| Fastlane       | Automation | Automation |   Runs on Mac |               Yes |          ✅ |         ✅ |

The best choice depends on:

- Team size
- Existing infrastructure
- Budget
- Security requirements
- Number of applications
- Complexity of release process
- Apple signing requirements
- Existing Git provider

---

# 6. GitHub Actions

GitHub Actions is one of the most popular options when the source code is already hosted on GitHub.

GitHub provides hosted macOS runners that can be used to build and test Swift projects.

Official documentation:

[https://docs.github.com/en/actions/tutorials/build-and-test-code/swift](https://docs.github.com/en/actions/tutorials/build-and-test-code/swift)

## Advantages

- Integrated with GitHub
- Pull Request integration
- Branch protection integration
- Large marketplace
- YAML-based configuration
- Supports macOS runners
- Supports Fastlane
- Supports SwiftLint
- Supports TestFlight deployment
- Easy to trigger workflows from Git events

## Disadvantages

- iOS signing can require additional configuration
- macOS runners can be more expensive than Linux runners
- Release pipelines can become complex
- You are responsible for managing many secrets

---

# 7. Basic GitHub Actions CI

Create:

```text
.github/
└── workflows/
    └── ios.yml
```

Example:

```yaml
name: iOS CI

on:
  pull_request:
  push:
    branches:
      - main

jobs:
  build-and-test:

    runs-on: macos-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Select Xcode
        run: sudo xcode-select -s /Applications/Xcode.app

      - name: Build
        run: |
          xcodebuild \
            -scheme MyApp \
            -sdk iphonesimulator \
            -destination 'platform=iOS Simulator,name=iPhone 16' \
            build

      - name: Test
        run: |
          xcodebuild \
            -scheme MyApp \
            -sdk iphonesimulator \
            -destination 'platform=iOS Simulator,name=iPhone 16' \
            test
```

The exact Xcode and simulator versions should match the project's requirements.

---

# 8. GitHub Actions Workflow Structure

A workflow normally contains:

```yaml
name:
on:
jobs:
  job:
    runs-on:
    steps:
```

Example:

```yaml
name: iOS CI

on:
  pull_request:
    branches:
      - main

jobs:
  test:
    runs-on: macos-latest

    steps:
      - uses: actions/checkout@v6

      - name: Build
        run: ...

      - name: Test
        run: ...
```

---

# 9. GitHub Actions Triggers

A workflow can run on different Git events.

## Push

```yaml
on:
  push:
    branches:
      - main
```

Runs whenever code is pushed to `main`.

---

## Pull Request

```yaml
on:
  pull_request:
    branches:
      - main
```

Useful for CI.

```text
Pull Request
     ↓
Build
     ↓
Tests
     ↓
Lint
     ↓
Status Check
     ↓
Merge
```

---

## Tag

```yaml
on:
  push:
    tags:
      - 'v*'
```

Useful for release pipelines.

Example:

```bash
git tag v1.0.0
git push origin v1.0.0
```

This can trigger:

```text
Tag
 ↓
Build
 ↓
Archive
 ↓
Sign
 ↓
TestFlight
```

---

## Manual

```yaml
on:
  workflow_dispatch:
```

Useful for production releases.

For example:

```text
GitHub
  ↓
Actions
  ↓
Release workflow
  ↓
Run workflow
```

---

# 10. Fastlane

Fastlane is an automation tool for mobile development.

Instead of putting every build/release command directly into the CI provider, we can keep iOS automation in Fastlane.

Official documentation:

[https://docs.fastlane.tools/](https://docs.fastlane.tools/)

Typical responsibilities:

- Build
- Archive
- Signing
- Increment build number
- Upload to TestFlight
- Upload to App Store
- Manage screenshots
- Manage metadata
- Code signing automation

---

# 11. Installing Fastlane

Using Homebrew:

```bash
brew install fastlane
```

Or RubyGems:

```bash
sudo gem install fastlane
```

Initialize:

```bash
fastlane init
```

Fastlane creates:

```text
fastlane/
├── Appfile
└── Fastfile
```

---

# 12. Fastlane Fastfile

Example:

```ruby
default_platform(:ios)

platform :ios do

  lane :test do
    run_tests(
      scheme: "MyApp"
    )
  end

  lane :beta do
    increment_build_number
    build_app(
      scheme: "MyApp"
    )
    upload_to_testflight
  end

  lane :release do
    increment_build_number
    build_app(
      scheme: "MyApp"
    )
    upload_to_app_store
  end

end
```

Now we can run:

```bash
fastlane test
```

or:

```bash
fastlane beta
```

or:

```bash
fastlane release
```

Fastlane documents `build_app`, TestFlight uploads, and App Store submission as standard iOS automation workflows.

---

# 13. Fastlane + GitHub Actions

A common architecture is:

```text
GitHub Actions
       │
       ▼
    Fastlane
       │
       ├── Build
       ├── Test
       ├── Sign
       ├── Archive
       └── Upload
```

Example GitHub Actions workflow:

```yaml
name: iOS Beta

on:
  workflow_dispatch:

jobs:
  beta:
    runs-on: macos-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Install Fastlane
        run: brew install fastlane

      - name: Run Fastlane
        run: fastlane beta
```

This keeps CI orchestration in GitHub Actions while keeping iOS-specific automation in Fastlane.

---

# 14. Xcode Cloud

Xcode Cloud is Apple's CI/CD solution and is deeply integrated with:

- Xcode
- Apple Developer
- App Store Connect
- TestFlight

Apple describes Xcode Cloud as a CI/CD system that can automatically build, test, and distribute Apple-platform applications.

Official documentation:

[https://developer.apple.com/xcode-cloud/](https://developer.apple.com/xcode-cloud/)

## Advantages

- Apple-managed infrastructure
- Excellent Xcode integration
- Native App Store Connect integration
- TestFlight integration
- Automatic signing support
- Minimal external tooling
- Easy for Apple-platform teams

## Disadvantages

- Apple ecosystem only
- Requires Apple Developer Program membership
- Less flexible than a custom Jenkins/GitHub Actions setup
- Usage is based on compute hours

---

# 15. Xcode Cloud Setup

Prerequisites include:

- Apple Developer Program membership
- Xcode 15 or later
- App Store Connect access
- Git repository
- Correct Bundle Identifier

Apple's current setup flow is:

```text
Xcode
 ↓
Product
 ↓
Xcode Cloud
 ↓
Create Workflow
 ↓
Connect Git Repository
 ↓
Select App
 ↓
Configure Workflow
 ↓
Build
```

Apple's documentation describes connecting the Git repository, selecting the app/framework, configuring a workflow, and starting the first build.

---

# 16. Xcode Cloud Workflow

A typical workflow can be:

```text
Trigger
   ↓
Checkout Source
   ↓
Resolve Dependencies
   ↓
Build
   ↓
Unit Tests
   ↓
UI Tests
   ↓
Archive
   ↓
Distribute
```

Workflows can be configured with:

- Start conditions
- Build actions
- Test actions
- Analyze actions
- Archive actions
- Post-actions

---

# 17. Bitrise

Bitrise is a CI/CD platform designed heavily around mobile development.

Official documentation:

[https://devcenter.bitrise.io/](https://devcenter.bitrise.io/)

It provides:

- iOS build
- Testing
- Code signing
- TestFlight deployment
- App Store deployment
- Workflow management
- Secrets management
- Build artifacts

## Typical Bitrise workflow

```text
Git Clone
   ↓
Install Dependencies
   ↓
Certificate & Profile
   ↓
Build
   ↓
Test
   ↓
Archive
   ↓
Deploy
```

Bitrise provides dedicated steps for iOS code signing and Xcode archive/export.

---

# 18. Bitrise Code Signing

iOS signing generally requires:

```text
Certificate
     +
Provisioning Profile
     ↓
Signed Application
```

For manual signing, Bitrise supports uploading:

```text
.p12
.mobileprovision
```

The signing assets are then installed before the archive/export steps.

Bitrise also supports connecting to Apple services using an App Store Connect API key.

---

# 19. Codemagic

Codemagic is another cloud CI/CD platform that supports native iOS projects.

Official documentation:

[https://docs.codemagic.io/](https://docs.codemagic.io/)

A Codemagic configuration can be stored in:

```text
codemagic.yaml
```

at the root of the repository.

Example:

```yaml
workflows:
  ios-workflow:
    name: iOS Workflow

    environment:
      ios_signing:
        distribution_type: app_store
        bundle_identifier: com.example.myapp

    scripts:
      - name: Build
        script: |
          xcode-project build-ipa \
            --workspace MyApp.xcworkspace \
            --scheme MyApp

    artifacts:
      - build/ios/ipa/*.ipa
```

Codemagic supports workflows for:

```text
Build
 ↓
Sign
 ↓
Create IPA
 ↓
TestFlight
 ↓
App Store
```

Codemagic currently recommends using an App Store Connect API key for Apple integration and supports automatic or managed signing workflows.

---

# 20. CircleCI

CircleCI also supports macOS environments for iOS development.

Official documentation:

[https://circleci.com/docs/](https://circleci.com/docs/)

A CircleCI job can specify a macOS environment and Xcode version.

Example:

```yaml
version: 2.1

jobs:
  build:
    macos:
      xcode: 26.4.0

    steps:
      - checkout

      - run:
          name: Build
          command: |
            xcodebuild \
              -scheme MyApp \
              -sdk iphonesimulator \
              build

      - run:
          name: Test
          command: |
            xcodebuild \
              -scheme MyApp \
              -sdk iphonesimulator \
              test
```

CircleCI can be combined with Fastlane for signing and deployment.

---

# 21. Jenkins

Jenkins is a general-purpose automation server.

For iOS, Jenkins usually runs on a Mac because Xcode requires macOS.

Architecture:

```text
GitHub
   ↓
Jenkins
   ↓
Mac Build Agent
   ↓
Xcode
   ↓
Fastlane
   ↓
TestFlight
```

## Advantages

- Highly customizable
- Large plugin ecosystem
- Self-hosted
- Full infrastructure control

## Disadvantages

- Infrastructure maintenance
- Mac hardware required
- Security management
- Certificate management
- More DevOps work

Jenkins is generally more suitable for organizations that already have Jenkins infrastructure.

---

# 22. Code Signing

Code signing is one of the most important parts of iOS CI/CD.

An iOS application needs to be signed before it can be installed on real devices or distributed publicly.

The main components are:

```text
Apple Developer Account
        │
        ├── Certificate
        │
        ├── App ID
        │
        └── Provisioning Profile
```

---

# 23. Certificate

A certificate identifies the developer/team that signed the application.

Common types include:

### Development Certificate

Used for development and testing.

### Distribution Certificate

Used for distributing the application.

---

# 24. Provisioning Profile

A provisioning profile connects several things:

```text
App ID
+
Team
+
Certificate
+
Capabilities
+
Distribution method
```

Common provisioning profile types:

| Type        | Purpose                     |
| ----------- | --------------------------- |
| Development | Local/device development    |
| Ad Hoc      | Limited device distribution |
| App Store   | App Store/TestFlight        |
| Enterprise  | Enterprise distribution     |

---

# 25. Automatic vs Manual Signing

## Automatic Signing

Xcode manages signing assets.

```text
Xcode
 ↓
Apple Developer Portal
 ↓
Certificate
 ↓
Provisioning Profile
```

Advantages:

- Easier setup
- Less manual maintenance
- Good for small teams

Disadvantages:

- Less control
- Can be difficult in complex multi-target projects

---

## Manual Signing

The team explicitly manages:

```text
Certificate
Provisioning Profile
Team ID
Bundle ID
```

Advantages:

- More control
- Predictable CI
- Useful for multiple environments

Disadvantages:

- More maintenance
- Certificates can expire
- Profiles can become invalid

---

# 26. App Store Connect API Key

For CI/CD, API key authentication is generally preferable to storing an Apple ID password.

The API key consists of:

```text
Key ID
Issuer ID
Private Key (.p8)
```

Example:

```text
KEY_ID
ISSUER_ID
AuthKey_XXXXXXXXXX.p8
```

The private key must never be committed to Git.

Fastlane recommends App Store Connect API key authentication where supported because it avoids interactive 2FA and uses Apple's documented API.

---

# 27. Secrets Management

Never commit secrets such as:

```text
.p12
.mobileprovision
.p8
Apple passwords
API tokens
Certificates
```

Instead use CI/CD secret storage.

Examples:

```text
GitHub Secrets
Bitrise Secrets
Codemagic Environment Variables
CircleCI Contexts
Jenkins Credentials
```

Example GitHub secret names:

```text
APP_STORE_CONNECT_KEY_ID
APP_STORE_CONNECT_ISSUER_ID
APP_STORE_CONNECT_PRIVATE_KEY
```

---

# 28. Recommended GitHub Repository Structure

A project using GitHub Actions + Fastlane could look like:

```text
MyApp/
│
├── MyApp/
├── MyAppTests/
├── MyAppUITests/
│
├── fastlane/
│   ├── Appfile
│   └── Fastfile
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── beta.yml
│       └── release.yml
│
├── Gemfile
├── Gemfile.lock
├── Package.swift
└── README.md
```

---

# 29. Recommended CI Workflow

The CI workflow should run on every Pull Request.

```text
Pull Request
     ↓
Checkout
     ↓
Install Dependencies
     ↓
Build
     ↓
Unit Tests
     ↓
UI Tests
     ↓
SwiftLint
     ↓
Static Analysis
     ↓
Success / Failure
```

Example:

```yaml
name: iOS CI

on:
  pull_request:
    branches:
      - main

jobs:

  test:
    runs-on: macos-latest

    steps:

      - name: Checkout
        uses: actions/checkout@v6

      - name: Build
        run: |
          xcodebuild \
            -scheme MyApp \
            -sdk iphonesimulator \
            -destination 'platform=iOS Simulator,name=iPhone 16' \
            build

      - name: Unit Tests
        run: |
          xcodebuild \
            -scheme MyApp \
            -sdk iphonesimulator \
            -destination 'platform=iOS Simulator,name=iPhone 16' \
            test
```

---

# 30. Recommended Beta Workflow

The Beta workflow should build and distribute the application to TestFlight.

```text
main
 ↓
Build
 ↓
Tests
 ↓
Archive
 ↓
Code Signing
 ↓
IPA
 ↓
App Store Connect
 ↓
TestFlight
```

Possible trigger:

```yaml
on:
  push:
    tags:
      - 'beta-*'
```

Example:

```bash
git tag beta-1.0.0
git push origin beta-1.0.0
```

---

# 31. Recommended Production Workflow

Production releases should normally have more protection.

```text
Release Branch / Tag
        ↓
CI
        ↓
Build
        ↓
Tests
        ↓
Archive
        ↓
Code Signing
        ↓
TestFlight
        ↓
QA Approval
        ↓
Production Approval
        ↓
App Store
```

A manual approval step can be implemented using protected environments.

---

# 32. Build Configurations

Most applications have at least:

```text
Debug
Release
```

Larger applications may use:

```text
Debug
QA
Staging
Release
```

Example:

```text
Debug
 ↓
Local development

QA
 ↓
QA environment

Staging
 ↓
Production-like testing

Release
 ↓
App Store
```

---

# 33. Schemes

A scheme determines what Xcode builds and how it builds it.

Example:

```text
MyApp
MyApp-QA
MyApp-Staging
MyApp-Release
```

A CI system can explicitly select:

```bash
xcodebuild \
  -scheme MyApp \
  -configuration Release
```

The scheme should be shared if CI needs to use it.

Check:

```text
Xcode
 → Product
 → Scheme
 → Manage Schemes
 → Shared
```

---

# 34. Dependency Management

CI must install the same dependencies used locally.

Common options:

### Swift Package Manager

```bash
xcodebuild -resolvePackageDependencies
```

### CocoaPods

```bash
pod install
```

Then build:

```bash
xcodebuild \
  -workspace MyApp.xcworkspace \
  -scheme MyApp
```

### Bundler

For Ruby-based tools such as Fastlane:

```bash
bundle install
bundle exec fastlane beta
```

Using a `Gemfile` is recommended to keep tool versions consistent.

---

# 35. Testing Strategy

A good CI pipeline should test multiple levels.

## Unit Tests

Fast and frequent.

```text
ViewModel
Repository
UseCase
Networking
Utilities
```

Run on every Pull Request.

---

## UI Tests

Slower than unit tests.

Useful for:

```text
Login
Registration
Checkout
Critical navigation
Important user flows
```

Can run on every PR or on selected branches depending on execution time.

---

## Static Analysis

Examples:

```text
SwiftLint
SonarQube / SonarCloud
CodeQL
```

---

# 36. SwiftLint in CI

Example:

```bash
swiftlint lint --strict
```

The pipeline can fail when lint violations are found.

```text
Code
 ↓
SwiftLint
 ↓
Violations?
 ├── Yes → ❌ Fail
 └── No  → Continue
```

---

# 37. Quality Gates

A production CI pipeline should define quality gates.

Example:

```text
Build
  ↓
Must Pass
  ↓
Unit Tests
  ↓
Must Pass
  ↓
Lint
  ↓
Must Pass
  ↓
Code Review
  ↓
Merge
```

A Pull Request should not be merged if required CI checks fail.

---

# 38. Branch Strategy

A common strategy:

```text
main
 │
 ├── feature/login
 ├── feature/profile
 ├── bugfix/payment
 └── hotfix/crash
```

Example:

```text
feature branch
      ↓
Pull Request
      ↓
CI
      ↓
Code Review
      ↓
main
```

Production releases can use:

```text
main
 ↓
tag v1.4.0
 ↓
release pipeline
```

---

# 39. Versioning

iOS has two important version values.

## Marketing Version

Example:

```text
1.4.0
```

Represents the application release.

## Build Number

Example:

```text
105
```

Every uploaded build must have an appropriate unique build number for the version.

Example:

```text
Version: 1.4.0
Build: 105
```

Next upload:

```text
Version: 1.4.0
Build: 106
```

---

# 40. Automated Versioning

Fastlane can automate build numbers.

Example:

```ruby
increment_build_number(
  build_number: app_store_build_number + 1
)
```

Another approach is to use the CI run number:

```text
GitHub Run Number
        ↓
Build Number
```

This makes every CI build uniquely identifiable.

---

# 41. Artifacts

CI should preserve important build outputs.

Examples:

```text
.xcresult
.ipa
.app
.dSYM
Test reports
Coverage reports
Logs
```

Artifacts are useful for debugging failed builds.

Example:

```text
CI Build
   ↓
IPA
   ↓
Artifact
   ↓
Download
```

---

# 42. TestFlight

TestFlight is Apple's beta distribution platform.

Typical flow:

```text
Developer
 ↓
CI/CD
 ↓
Archive
 ↓
IPA
 ↓
App Store Connect
 ↓
TestFlight
 ↓
Internal Testers
```

Fastlane can upload builds using:

```ruby
upload_to_testflight
```

---

# 43. App Store Release

A production release can be automated using:

```text
Fastlane
Xcode Cloud
Bitrise
Codemagic
GitHub Actions
CircleCI
Jenkins
```

Typical flow:

```text
Release Tag
 ↓
Build
 ↓
Test
 ↓
Archive
 ↓
Sign
 ↓
Upload
 ↓
App Store Connect
 ↓
Submit for Review
```

The final App Store publication can remain a manual approval step.

---

# 44. CI/CD Environment Separation

Production credentials should not be used for every workflow.

Example:

```text
Development
   ↓
Development credentials

QA
   ↓
QA credentials

Staging
   ↓
Staging credentials

Production
   ↓
Production credentials
```

Use separate CI environments/secrets where possible.

---

# 45. Pull Request CI vs Release CI

Do not necessarily use the same pipeline for every event.

### PR Pipeline

Fast:

```text
Build
Tests
Lint
Analysis
```

### Beta Pipeline

More expensive:

```text
Build
Tests
Archive
Sign
Upload TestFlight
```

### Production Pipeline

Most protected:

```text
Build
Tests
Archive
Sign
Upload
Approval
Release
```

---

# 46. Example Complete Architecture

A mature iOS project could use:

```text
                    GitHub
                       │
          ┌────────────┴────────────┐
          │                         │
     Pull Request                 main
          │                         │
          ▼                         ▼
    GitHub Actions            GitHub Actions
          │                         │
          ├── Build                 ├── Build
          ├── Unit Tests            ├── Unit Tests
          ├── UI Tests              ├── UI Tests
          ├── SwiftLint             ├── SwiftLint
          └── Analysis              └── Archive
                                      │
                                      ▼
                                  Fastlane
                                      │
                                      ▼
                               Code Signing
                                      │
                                      ▼
                                TestFlight
                                      │
                                      ▼
                                 QA Testing
                                      │
                                      ▼
                              Manual Approval
                                      │
                                      ▼
                                App Store
```

---

# 47. Which Tool Should I Choose?

## GitHub Actions

Choose it when:

- Code is already on GitHub
- You want maximum flexibility
- You are comfortable with YAML
- You want PR integration
- You want to combine multiple tools

Recommended combination:

```text
GitHub Actions + Fastlane
```

---

## Xcode Cloud

Choose it when:

- You are primarily an Apple-platform team
- You want minimal infrastructure
- You want native App Store Connect integration
- You prefer Xcode-managed workflows

Recommended for:

```text
Small → Medium iOS teams
```

---

## Bitrise

Choose it when:

- Mobile CI/CD is the primary requirement
- You want a visual workflow system
- You want managed signing
- You need mobile-specific integrations

---

## Codemagic

Choose it when:

- You want YAML-based mobile CI/CD
- You work with iOS and possibly Android
- You want managed signing
- You want cloud-based build infrastructure

---

## CircleCI

Choose it when:

- Your organization already uses CircleCI
- You need customizable CI pipelines
- You want macOS build environments
- You are comfortable managing signing separately

---

## Jenkins

Choose it when:

- Your company already has Jenkins
- You need self-hosted infrastructure
- You require maximum customization
- You have dedicated DevOps infrastructure

---

# 48. Recommended Setup for Most iOS Teams

A practical modern setup is:

```text
GitHub
  +
GitHub Actions
  +
Fastlane
  +
App Store Connect API
```

Responsibilities:

### GitHub

```text
Source Control
Pull Requests
Code Review
Branch Protection
```

### GitHub Actions

```text
CI
Workflow orchestration
Secrets
Build runners
Deployment triggers
```

### Fastlane

```text
Build
Archive
Versioning
TestFlight
App Store
Release automation
```

### App Store Connect API

```text
Authentication
TestFlight
App Store distribution
Metadata
```

---

# 49. CI/CD Best Practices

## 1. Fail Fast

Run cheap checks before expensive operations.

```text
Lint
 ↓
Build
 ↓
Unit Tests
 ↓
UI Tests
 ↓
Archive
```

---

## 2. Keep CI Reproducible

Pin important versions:

```text
Xcode
Swift
Ruby
Fastlane
Dependencies
```

---

## 3. Never Store Secrets in Git

Never commit:

```text
.p8
.p12
.mobileprovision
passwords
tokens
```

---

## 4. Use App Store Connect API Keys

Prefer API key authentication for automation where supported.

---

## 5. Keep Release Pipelines Protected

Production deployment should require additional protection.

Example:

```text
main
 ↓
Release
 ↓
Approval
 ↓
Production
```

---

## 6. Keep PR Pipelines Fast

Do not make every Pull Request upload to TestFlight.

PR CI should normally focus on validation.

---

## 7. Cache Dependencies

Caching can reduce CI execution time.

Examples:

```text
SPM
CocoaPods
Ruby gems
DerivedData
```

Use caching carefully because stale caches can also cause unexpected failures.

---

## 8. Store Build Artifacts

Keep:

```text
xcresult
IPA
dSYM
logs
coverage
```

for debugging and release auditing.

---

# 50. Common CI/CD Problems

## "Code signing failed"

Possible causes:

- Expired certificate
- Expired provisioning profile
- Wrong Bundle ID
- Wrong Team ID
- Missing capability
- Incorrect signing certificate
- Incorrect provisioning profile

---

## "No matching provisioning profile"

Check:

```text
Bundle ID
Team ID
Certificate
Profile
Capabilities
Distribution type
```

---

## "Archive failed"

Check:

```text
Scheme
Configuration
Signing
Dependencies
Xcode version
Build settings
```

---

## "TestFlight upload failed"

Check:

```text
App Store Connect credentials
API key
Bundle ID
Version
Build number
Signing
```

---

## "Build works locally but fails in CI"

This is extremely common.

Possible causes:

```text
Different Xcode version
Different Swift version
Missing environment variable
Missing secret
Dependency cache
Local signing configuration
Uncommitted project settings
Different simulator
Different build configuration
```

The goal of CI is to expose these environment differences early.

---

# 51. Debugging Strategy

When a CI build fails:

```text
1. Read the first meaningful error
        ↓
2. Check Xcode version
        ↓
3. Check Swift version
        ↓
4. Check dependencies
        ↓
5. Check environment variables
        ↓
6. Check signing
        ↓
7. Reproduce locally
        ↓
8. Compare local vs CI environment
```

Do not focus only on the last error in a large CI log.

---

# 52. CI/CD Interview Questions

### What is CI?

Continuous Integration automatically validates code changes through build, test, and quality checks.

### What is CD?

Continuous Delivery/Deployment automates preparing and/or releasing validated software.

### What is the difference between Continuous Delivery and Continuous Deployment?

Continuous Delivery usually requires an approval before production deployment.

Continuous Deployment automatically deploys after successful validation.

### Why does iOS CI require macOS?

Because Apple's Xcode toolchain for building native iOS applications runs on macOS.

### What is code signing?

The process of digitally signing an application so Apple can verify its identity and integrity.

### What is a provisioning profile?

A profile connects an App ID, signing identity, team, capabilities, and distribution/development context.

### What is Fastlane?

A tool for automating iOS and Android development and release tasks.

### What is Xcode Cloud?

Apple's integrated cloud CI/CD service for building, testing, and distributing Apple-platform applications.

### Why use App Store Connect API keys?

They provide non-interactive authentication suitable for automation and avoid storing an Apple ID password in CI.

### What is an IPA?

An `.ipa` is an iOS application package used for distribution.

### What is an xcarchive?

An Xcode archive containing the built application and associated information used for distribution/debugging.

### What is TestFlight?

Apple's platform for distributing beta versions of apps to testers.

---

# 53. CI/CD Checklist

## Source Control

- [ ] Git repository configured
- [ ] Main branch protected
- [ ] Pull Requests required
- [ ] CI required before merge

## Build

- [ ] Xcode version defined
- [ ] Scheme shared
- [ ] Build configuration defined
- [ ] Dependencies resolved

## Testing

- [ ] Unit tests
- [ ] UI tests
- [ ] Code coverage
- [ ] SwiftLint
- [ ] Static analysis

## Signing

- [ ] Bundle ID
- [ ] Team ID
- [ ] Development certificate
- [ ] Distribution certificate
- [ ] Provisioning profiles
- [ ] App Store Connect API key

## Deployment

- [ ] TestFlight workflow
- [ ] Production workflow
- [ ] Versioning strategy
- [ ] Build number strategy
- [ ] Release approval

## Security

- [ ] Secrets stored in CI
- [ ] No certificates committed
- [ ] No private keys committed
- [ ] No passwords committed
- [ ] Production credentials protected

## Monitoring

- [ ] Build notifications
- [ ] Failed workflow alerts
- [ ] Artifact retention
- [ ] Release history

---

# 54. Final Recommended Pipeline

For a professional iOS application:

```text
                     GitHub
                        │
                        ▼
                 Pull Request
                        │
                        ▼
                ┌───────────────┐
                │ GitHub Actions│
                └───────┬───────┘
                        │
             ┌──────────┼──────────┐
             ▼          ▼          ▼
           Build      Tests     SwiftLint
             │          │          │
             └──────────┼──────────┘
                        ▼
                    Code Review
                        │
                        ▼
                       main
                        │
                        ▼
                  Release Tag
                        │
                        ▼
                    Fastlane
                        │
             ┌──────────┴──────────┐
             ▼                     ▼
          Archive               Signing
             │                     │
             └──────────┬──────────┘
                        ▼
                   TestFlight
                        │
                        ▼
                   QA Testing
                        │
                        ▼
                Production Approval
                        │
                        ▼
                    App Store
```

This approach provides a clear separation between **source control, CI validation, build automation, signing, beta distribution, and production release**.

---

# 55. Quick Comparison

| Requirement        | GitHub Actions | Xcode Cloud | Bitrise | Codemagic | CircleCI | Jenkins |
| ------------------ | -------------- | ----------- | ------- | --------- | -------- | ------- |
| GitHub Integration | ⭐⭐⭐⭐⭐          | ⭐⭐⭐⭐        | ⭐⭐⭐⭐    | ⭐⭐⭐⭐      | ⭐⭐⭐⭐     | ⭐⭐⭐     |
| iOS Support        | ⭐⭐⭐⭐⭐          | ⭐⭐⭐⭐⭐       | ⭐⭐⭐⭐⭐   | ⭐⭐⭐⭐⭐     | ⭐⭐⭐⭐⭐    | ⭐⭐⭐⭐⭐   |
| Apple Integration  | ⭐⭐⭐            | ⭐⭐⭐⭐⭐       | ⭐⭐⭐⭐    | ⭐⭐⭐⭐      | ⭐⭐⭐      | ⭐⭐⭐     |
| Flexibility        | ⭐⭐⭐⭐⭐          | ⭐⭐⭐         | ⭐⭐⭐⭐    | ⭐⭐⭐⭐      | ⭐⭐⭐⭐⭐    | ⭐⭐⭐⭐⭐   |
| Setup              | Medium         | Easy        | Easy    | Easy      | Medium   | Hard    |
| Self Hosted        | ❌              | ❌           | Limited | ❌         | Limited  | ✅       |
| Fastlane Support   | ✅              | ✅           | ✅       | ✅         | ✅        | ✅       |
| TestFlight         | ✅              | ✅           | ✅       | ✅         | ✅        | ✅       |
| App Store          | ✅              | ✅           | ✅       | ✅         | ✅        | ✅       |

---

# 56. Key Takeaways

```text
CI
=
Build + Test + Quality Checks

CD
=
Build + Sign + Distribute

iOS CI/CD
=
Git
+
Xcode
+
macOS
+
Testing
+
Code Signing
+
App Store Connect
```

For most modern iOS teams:

```text
GitHub
    +
GitHub Actions
    +
Fastlane
    +
App Store Connect API
```

is a flexible and powerful solution.

For teams wanting a more Apple-native solution:

```text
Xcode
    +
Xcode Cloud
    +
TestFlight
    +
App Store Connect
```

is an excellent alternative.
