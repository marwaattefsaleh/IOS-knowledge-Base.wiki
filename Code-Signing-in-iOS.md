
## 1. What is Code Signing?

**Code Signing** is Apple's security mechanism for verifying:

- Who created/signed the application.
- Whether the application has been modified after signing.
- Whether the application is authorized to run or be distributed in a specific way.

In simple terms:

```text
Code Signing
     ↓
Identity + Integrity + Authorization
```

Before iOS allows an application to run or install, it verifies that the application has been properly signed and that its signing configuration allows the intended use.

---

# 2. Why is Code Signing Needed?

Code signing helps ensure that:

- The app comes from a trusted developer/team.
- The app hasn't been modified after signing.
- The app is authorized to use specific capabilities.
- The app is distributed through an allowed channel.

Examples of capabilities include:

```text
Push Notifications
Keychain Sharing
App Groups
Associated Domains
Apple Pay
iCloud
Sign in with Apple
```

---

# 3. Main Components

The main components involved in iOS code signing are:

```text
Apple Developer Account
        ↓
Certificate
        ↓
App ID / Bundle ID
        ↓
Entitlements
        ↓
Provisioning Profile
        ↓
Code Signing
        ↓
Signed .app / .ipa
```

---

# 4. Signing Certificate

A **signing certificate** identifies the developer or development team that signed the application.

Common certificates include:

- **Apple Development** — development and testing.
- **Apple Distribution** — distribution.

The certificate is associated with a **private key**, which is stored in the developer's Keychain.

Conceptually:

```text
Certificate
      +
Private Key
      ↓
Signing Identity
      ↓
Used to sign the application
```

### Important

The **private key must be kept secure**.

It should never be committed to Git or exposed publicly.

---

# 5. App ID / Bundle ID

The **App ID** identifies an application within Apple's Developer ecosystem.

For example:

```text
Team ID:
ABC123XYZ

Bundle ID:
com.company.myapp
```

The Bundle ID uniquely identifies the application.

Example:

```text
com.company.myapp
com.company.myapp.dev
com.company.myapp.staging
```

---

# 6. Entitlements

**Entitlements** define capabilities or permissions that the application is allowed to use.

Example:

```xml
<key>aps-environment</key>
<string>production</string>
```

This indicates that the application is configured to use Push Notifications.

Other examples include:

```text
App Groups
Keychain Sharing
Associated Domains
Apple Pay
iCloud
Push Notifications
Sign in with Apple
```

Entitlements must match the capabilities configured for the application in Apple's Developer environment.

---

# 7. Provisioning Profile

A **Provisioning Profile** connects the application's identity, developer/team, signing certificate, entitlements, and intended use.

Conceptually:

```text
Provisioning Profile
        │
        ├── App ID / Bundle ID
        ├── Team / Developer identity
        ├── Entitlements
        ├── Signing information
        └── Distribution/development purpose
```

It tells the system that the application is authorized to run or be distributed under a particular configuration.

---

# 8. Types of Provisioning Profiles

### Development

Used during development and testing.

```text
Developer
    ↓
Build
    ↓
Install / Run on development devices
```

### Ad Hoc

Used to distribute an application outside the App Store to registered devices.

```text
Build
   ↓
IPA
   ↓
Registered Devices
```

### App Store

Used to distribute an application through the App Store.

```text
Build
   ↓
Archive
   ↓
App Store Connect
   ↓
App Store
```

### Enterprise

Used by eligible organizations for internal application distribution under Apple's Enterprise Program.

---

# 9. How Code Signing Works

A simplified iOS build flow:

```text
Source Code
     ↓
Compile
     ↓
Build .app
     ↓
Code Sign
     ↓
Embed Provisioning Profile
     ↓
Archive
     ↓
Export / Upload
     ↓
Distribution
```

During code signing, Xcode signs the application using the configured signing identity.

iOS can then verify:

```text
Who signed the application?
        +
Was the application modified?
        +
Is the application authorized?
```

---

# 10. Automatic Signing

With **Automatic Signing**, Xcode manages much of the signing configuration.

```text
Xcode
  ↓
Apple Developer Account
  ↓
Certificates / Profiles
  ↓
Signing Configuration
  ↓
Build
```

You usually configure:

- Team
- Bundle Identifier
- Capabilities

and Xcode manages the required signing assets.

Automatic signing is convenient for many development projects.

---

# 11. Manual Signing

With **Manual Signing**, you explicitly control:

- Signing certificate
- Provisioning profile
- Team
- Bundle ID
- Entitlements

This can be useful for:

- Complex projects
- Multiple environments
- CI/CD pipelines
- Enterprise distribution
- Organizations requiring strict control over signing assets

Example:

```text
Target
  ↓
Signing & Capabilities
  ↓
Manual Signing
  ↓
Certificate
  +
Provisioning Profile
```

---

# 12. Code Signing in CI/CD

Code signing is an important part of iOS CI/CD.

A typical pipeline looks like:

```text
Git Push
    ↓
CI Runner
    ↓
Build
    ↓
Import Certificate + Private Key
    ↓
Install Provisioning Profile
    ↓
Code Sign
    ↓
Archive
    ↓
Export IPA
    ↓
TestFlight / App Store
```

Tools that can help automate iOS signing include:

- Xcode Cloud
- Fastlane
- Fastlane Match
- Bitbucket Pipelines
- GitHub Actions
- Bitrise

---

# 13. Security in CI/CD

Signing credentials are sensitive.

Never commit:

```text
Private Keys
Certificates with sensitive credentials
Provisioning Profiles containing sensitive information
Passwords
API Keys
```

directly into Git.

Instead, use:

```text
CI/CD Secrets
      ↓
Secure Credential Storage
      ↓
CI Runner
      ↓
Temporary Keychain
      ↓
Build & Sign
```

Solutions such as **Fastlane Match** can also help teams manage signing assets centrally.

---

# 14. Common Code Signing Errors

## No Signing Certificate Found

The required certificate or private key is unavailable.

Possible causes:

- Certificate is missing.
- Private key is missing.
- Certificate has expired.
- CI runner doesn't have access to the signing identity.

---

## Provisioning Profile Doesn't Match

The provisioning profile doesn't match the application's configuration.

Possible causes:

```text
Wrong Bundle ID
Wrong Certificate
Wrong Team
Wrong Entitlements
Wrong Distribution Type
```

---

## Invalid Entitlements

The application's entitlements don't match the capabilities configured for the App ID/profile.

Example:

```text
App requests:
Push Notifications

Profile allows:
No Push Notifications
```

The signing process can fail.

---

## Certificate Expired

The signing certificate has expired and needs to be renewed/replaced.

---

## Provisioning Profile Expired

The provisioning profile is no longer valid and needs to be regenerated.

---

# 15. Code Signing vs Provisioning Profile

| Code Signing | Provisioning Profile |
|---|---|
| Cryptographically signs the app | Defines authorization/configuration |
| Uses signing certificate/private key | Contains app/team/signing/entitlement information |
| Provides identity and integrity | Determines where/how the app can be used |
| Happens during the signing/build process | Used to validate the signed application |
| Answers "Who signed it?" | Helps answer "Is this app authorized?" |

They work together but are **not the same thing**.

---

# 16. Complete Concept

The relationship can be remembered as:

```text
Certificate
    ↓
WHO signed it?

Provisioning Profile
    ↓
WHERE / HOW can it be used?

Entitlements
    ↓
WHAT capabilities can it use?

Code Signing
    ↓
Is the application authentic and unchanged?
```

---

# 17. Interview Answer

> **"Code signing in iOS is Apple's security mechanism for verifying the identity of the developer who signed an application and ensuring that the application hasn't been modified. It involves a signing certificate and private key, the App ID or Bundle ID, entitlements, and a provisioning profile.**
>
> **The provisioning profile connects the app's Bundle ID, team identity, signing information, entitlements, and intended distribution method. During the build process, Xcode signs the application using the signing identity, and iOS verifies the signature and provisioning information before allowing the application to run or be distributed.**
>
> **For CI/CD, I also need to securely manage certificates, private keys, and provisioning profiles using secure CI/CD secrets or a signing management solution, and I would never commit private signing credentials to the repository."**

---

# Quick Summary

```text
┌──────────────────────────────┐
│      Apple Developer         │
│          Account             │
└──────────────┬───────────────┘
               ↓
       ┌───────────────┐
       │   App ID /    │
       │  Bundle ID    │
       └───────┬───────┘
               ↓
       ┌───────────────┐
       │  Entitlements │
       └───────┬───────┘
               ↓
       ┌───────────────┐
       │  Certificate  │
       │ + Private Key │
       └───────┬───────┘
               ↓
       ┌───────────────┐
       │ Provisioning  │
       │    Profile    │
       └───────┬───────┘
               ↓
       ┌───────────────┐
       │ Code Signing  │
       └───────┬───────┘
               ↓
          Signed App
               ↓
     ┌─────────┴─────────┐
     ↓                   ↓
 Development         Distribution
     ↓                   ↓
 Device              TestFlight /
                     App Store
```