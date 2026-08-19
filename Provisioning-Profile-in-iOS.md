
## 1. What is a Provisioning Profile?

A **Provisioning Profile** is a file provided by Apple that tells iOS **which app is allowed to run, who is allowed to sign it, which capabilities it can use, and in which environment it can be used**.

In simple terms:

> **Provisioning Profile = Authorization that connects the App ID, signing identity, entitlements, and distribution method.**

It is used together with **Code Signing**.

```text
Certificate + Private Key
          +
Provisioning Profile
          ↓
      Signed App
          ↓
iOS verifies the app
```

---

# 2. Why Do We Need a Provisioning Profile?

iOS needs to verify that an application is authorized to run or be distributed.

The provisioning profile helps answer questions such as:

- Which application is this?
- Which Apple Developer Team is authorized?
- Which signing identities can sign it?
- Which capabilities are allowed?
- Is this for development or distribution?
- Which devices can run it, when device registration applies?

---

# 3. What Does a Provisioning Profile Contain?

Conceptually, a provisioning profile contains information such as:

```text
Provisioning Profile
│
├── App ID / Bundle ID
├── Team ID
├── Developer / Certificate information
├── Entitlements
├── Provisioning type
├── Expiration date
└── Device UDIDs (for applicable development/ad hoc profiles)
```

For example:

```text
Bundle ID:
com.company.myapp

Team ID:
ABC123XYZ

Entitlements:
- Push Notifications
- Keychain Sharing

Profile Type:
Development

Expiration:
Future date
```

---

# 4. Relationship With App ID

The provisioning profile must correspond to the application's **Bundle ID / App ID**.

For example:

```text
App:
com.company.myapp

Provisioning Profile:
com.company.myapp
```

If the application uses:

```text
com.company.myapp
```

but the profile is configured for:

```text
com.company.otherapp
```

the signing process will fail.

---

# 5. Relationship With Certificate

The provisioning profile works together with the signing certificate.

Simplified:

```text
Certificate
     +
Private Key
     ↓
Identifies WHO signed the app

Provisioning Profile
     ↓
Defines whether that signing identity
is authorized for this application
```

Therefore, having a certificate alone isn't enough.

You also need the appropriate provisioning configuration.

---

# 6. Relationship With Entitlements

The provisioning profile also defines which capabilities the application is authorized to use.

For example, if your app uses Push Notifications:

```text
App
 ↓
aps-environment entitlement
 ↓
Provisioning Profile
 ↓
Push Notifications enabled
```

If the app requests an entitlement that isn't allowed by the provisioning configuration, code signing can fail.

---

# 7. Types of Provisioning Profiles

## Development

Used for development and testing.

```text
Developer
    ↓
Build App
    ↓
Development Provisioning Profile
    ↓
Registered Development Device
```

Examples:

- Running from Xcode
- Debug builds
- Testing during development

---

## Ad Hoc

Used to distribute an app outside the App Store to registered devices.

```text
Build
  ↓
Ad Hoc Profile
  ↓
IPA
  ↓
Registered Devices
```

Useful for:

- Internal testing
- QA testing
- Beta distribution outside TestFlight

---

## App Store

Used when distributing an application through the App Store.

```text
Build
  ↓
App Store Distribution
  ↓
Archive
  ↓
App Store Connect
  ↓
App Store
```

The App Store handles the final distribution process.

---

## Enterprise

Used by eligible organizations for internal distribution through Apple's Enterprise Program.

It is intended for internal business applications rather than public App Store distribution.

---

# 8. Development vs Distribution

| Development | Distribution |
|---|---|
| Used during development | Used for releasing/distributing |
| Typically associated with development signing | Uses distribution signing |
| Device registration can apply | Depends on distribution method |
| Used with Xcode/debug builds | Used for App Store, Ad Hoc, etc. |

---

# 9. Where Is the Provisioning Profile Used?

During the build process:

```text
Source Code
     ↓
Compile
     ↓
.app
     ↓
Code Signing
     ↓
Provisioning Profile
     ↓
Signed .app
     ↓
Archive
     ↓
IPA
```

The provisioning profile is included/embedded with the application where applicable, allowing the operating system and distribution infrastructure to validate the app's authorization.

---

# 10. Automatic Signing

With **Automatically Manage Signing**, Xcode manages provisioning profiles for you.

You typically configure:

```text
Signing & Capabilities
        ↓
Team
        ↓
Bundle Identifier
        ↓
Capabilities
```

Xcode communicates with Apple's developer services and manages the appropriate signing assets.

This is convenient for most development workflows.

---

# 11. Manual Signing

With manual signing, you explicitly select:

```text
Team
Certificate
Provisioning Profile
```

Example:

```text
Signing Style:
Manual

Team:
My Company

Signing Certificate:
Apple Distribution

Provisioning Profile:
MyApp App Store Profile
```

Manual signing is useful when you need more control, especially in complex CI/CD