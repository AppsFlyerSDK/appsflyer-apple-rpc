# AppsFlyerRPC Release Workflows

This guide explains the automated release process for AppsFlyerRPC using GitHub Actions.

## 📋 Table of Contents

- [Overview](#overview)
- [Workflows](#workflows)
- [Release Process](#release-process)
- [Step-by-Step Guide](#step-by-step-guide)
- [Use Cases](#use-cases)
- [Troubleshooting](#troubleshooting)

---

## Overview

AppsFlyerRPC uses **two automated workflows** to streamline the release process:

1. **`prepare-release.yml`** - Automates version updates and creates a release PR
2. **`publish-release.yml`** - Publishes the release to GitHub and notifies Slack (#mobile_releases)

```
┌─────────────────────────────────────────────────────────────┐
│  Developer                                                   │
│  ↓ Creates & pushes releases/* branch                       │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  Workflow 1: prepare-release.yml                            │
│  • Updates version files (Carthage, Podspec, SPM, README)   │
│  • Creates git tag                                           │
│  • Commits changes                                           │
│  • Opens PR to main                                          │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  Developer Reviews & Merges PR                              │
└─────────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  Workflow 2: publish-release.yml                            │
│  • Creates ZIP artifacts                                     │
│  • Creates GitHub Release                                    │
│  • Uploads XCFrameworks                                      │
│  • Notifies Slack #mobile_releases                           │
└─────────────────────────────────────────────────────────────┘
```

---

## Workflows

### 1. Prepare Release (`prepare-release.yml`)

**Trigger**: Push to any `releases/**` branch

**What it does**:
- ✅ Extracts version number from branch name
- ✅ Validates XCFrameworks are present
- ✅ Updates all version files:
  - `Carthage/AppsFlyerRPC-static.json`
  - `Carthage/AppsFlyerRPC-dynamic.json`
  - `Carthage/AppsFlyerRPC-strict.json`
  - `AppsFlyerRPC.podspec`
  - `Package.swift` (with new checksums for both the `AppsFlyerRPC` and `AppsFlyerRPCStrict` binary targets)
  - `README.md`
- ✅ Creates git tag
- ✅ Commits changes
- ✅ Opens PR to `main`

**Branch Naming Convention**:
```
releases/[major].x.x/[major].[minor].x/[major].[minor].[patch][_suffix]
```

**Examples**:
- `releases/1.x.x/1.0.x/1.0.0` → Version: **1.0.0**
- `releases/1.x.x/1.0.x/1.0.0_rc1` → Version: **1.0.0**
- `releases/1.x.x/1.1.x/1.1.5` → Version: **1.1.5**

### 2. Publish Release (`publish-release.yml`)

**Trigger**: PR from `releases/**` merged to `main`

**What it does**:
- ✅ Verifies tag exists
- ✅ Creates ZIP artifacts:
  - `AppsFlyerRPC-static.xcframework.zip`
  - `AppsFlyerRPC-dynamic.xcframework.zip`
  - `AppsFlyerRPC-strict.xcframework.zip`
- ✅ Creates GitHub Release with installation instructions
- ✅ Uploads all three XCFramework ZIPs
- ✅ Posts the release to Slack `#mobile_releases` (requires the `SLACK_WEBHOOK_URL` secret; the workflow fails if it's missing or Slack rejects the request)

---

## Release Process

### Prerequisites

Before starting a release, ensure:

1. **XCFrameworks are built** (see the appsflyer.sdk.ios repo for build instructions)

2. **XCFrameworks are copied** to the repository:
   ```bash
   # Static (root)
   cp -R /path/to/built/Static/AppsFlyerRPC.xcframework ./
   
   # Dynamic (Dynamic folder)
   cp -R /path/to/built/Dynamic/AppsFlyerRPC.xcframework ./Dynamic/
   
   # Strict, no IDFA/AdSupport (Strict folder)
   cp -R /path/to/built/Strict/AppsFlyerRPC.xcframework ./Strict/
   ```

3. **Both branches exist**: `main` and `development`

---

## Step-by-Step Guide

### Example: Releasing Version 1.0.0

#### Step 1: Create Release Branch

```bash
cd /Users/Amit.Levy/XCodeProjects/appsflyer-apple-rpc

# Checkout from main
git checkout main
git pull origin main

# Create release branch following the naming convention
git checkout -b releases/1.x.x/1.0.x/1.0.0
```

#### Step 2: Ensure XCFrameworks are Present

```bash
# Verify all three XCFrameworks exist
ls -la AppsFlyerRPC.xcframework/
ls -la Dynamic/AppsFlyerRPC.xcframework/
ls -la Strict/AppsFlyerRPC.xcframework/
```

All three should show complete framework structures with:
- `Info.plist`
- `ios-arm64/` (device)
- `ios-arm64_x86_64-simulator/` (simulator)

#### Step 3: Push Release Branch

```bash
git push origin releases/1.x.x/1.0.x/1.0.0
```

**🤖 Automated Step**: `prepare-release.yml` workflow starts automatically

The workflow will:
1. Extract version `1.0.0` from branch name
2. Update all version files
3. Create tag `1.0.0`
4. Commit changes
5. Open PR to `main`

**Check workflow progress**:
- Go to: https://github.com/AppsFlyerSDK/appsflyer-apple-rpc/actions
- Look for "Prepare Release" workflow

#### Step 4: Review & Merge PR

1. Review the PR created by the workflow
2. Check that version numbers are correct in:
   - `Carthage/AppsFlyerRPC-static.json`
   - `Carthage/AppsFlyerRPC-dynamic.json`
   - `AppsFlyerRPC.podspec`
   - `Package.swift`
   - `README.md`
3. Merge the PR to `main`

**🤖 Automated Step**: `publish-release.yml` workflow starts automatically

The workflow will:
1. Create ZIP files for both XCFrameworks
2. Create GitHub Release `1.0.0`
3. Upload both ZIP files
4. Notify Slack `#mobile_releases`

#### Step 5: Verify Release

Check that the release is live:
- **GitHub**: https://github.com/AppsFlyerSDK/appsflyer-apple-rpc/releases/tag/1.0.0
- **Slack**: release message in `#mobile_releases`

---

## Use Cases

### Use Case 1: Regular Release (1.0.0)

**Scenario**: Release version 1.0.0 to production

```bash
# 1. Create branch
git checkout -b releases/1.x.x/1.0.x/1.0.0

# 2. Ensure XCFrameworks are present
ls AppsFlyerRPC.xcframework/ Dynamic/AppsFlyerRPC.xcframework/

# 3. Push
git push origin releases/1.x.x/1.0.x/1.0.0

# 4. Wait for workflow, review PR, merge
# 5. Release is published automatically!
```

### Use Case 2: Release Candidate (1.1.0_rc1)

**Scenario**: Release a release candidate for testing

```bash
# 1. Create branch with _rc1 suffix
git checkout -b releases/1.x.x/1.1.x/1.1.0_rc1

# 2. Push
git push origin releases/1.x.x/1.1.x/1.1.0_rc1

# Workflow extracts version 1.1.0 (ignores _rc1)
# Tag will be 1.1.0
```

### Use Case 3: Patch Release (1.0.1)

**Scenario**: Quick patch release

```bash
# 1. Create patch branch
git checkout -b releases/1.x.x/1.0.x/1.0.1

# 2. Ensure updated XCFrameworks are present
# 3. Push
git push origin releases/1.x.x/1.0.x/1.0.1

# 4. Merge PR when ready
```

### Use Case 4: Update XCFramework After Branch Creation

**Scenario**: You pushed the branch but need to update the XCFramework

```bash
# 1. Update XCFrameworks locally
cp -R /new/path/AppsFlyerRPC.xcframework ./
cp -R /new/path/Dynamic/AppsFlyerRPC.xcframework ./Dynamic/

# 2. Commit and push to the same branch
git add AppsFlyerRPC.xcframework Dynamic/AppsFlyerRPC.xcframework
git commit -m "Update XCFrameworks"
git push origin releases/1.x.x/1.0.x/1.0.0

# Workflow will run again with updated frameworks
```

---

## Troubleshooting

### Issue: Workflow doesn't start

**Symptoms**: Pushed release branch but workflow didn't trigger

**Solutions**:
1. Check branch name matches pattern `releases/**`
   ```bash
   git branch --show-current
   # Should output: releases/1.x.x/1.0.x/1.0.0
   ```

2. Check Actions are enabled:
   - Go to: Settings > Actions > General
   - Ensure "Allow all actions" is selected

### Issue: XCFramework validation fails

**Symptoms**: Workflow fails with "Missing XCFrameworks"

**Solution**:
```bash
# Verify both XCFrameworks exist
ls -la AppsFlyerRPC.xcframework/
ls -la Dynamic/AppsFlyerRPC.xcframework/

# If missing, copy them and push again
cp -R /path/to/Static/AppsFlyerRPC.xcframework ./
cp -R /path/to/Dynamic/AppsFlyerRPC.xcframework ./Dynamic/
git add .
git commit -m "Add XCFrameworks"
git push
```

### Issue: Invalid version format

**Symptoms**: Workflow fails with "Invalid version format"

**Error**:
```
ERROR: Invalid version format: 1.0
Expected format: X.Y.Z (e.g., 1.0.0)
```

**Solution**:
Branch name must result in `X.Y.Z` format (three numbers).

❌ Bad:
- `releases/1.0` (missing patch version)
- `releases/v1.0.0` (has 'v' prefix)

✅ Good:
- `releases/1.x.x/1.0.x/1.0.0`
- `releases/1.x.x/1.0.x/1.0.0_rc1`

### Issue: Tag already exists

**Symptoms**: Workflow fails with "tag already exists"

**Solution**:
```bash
# Delete the tag locally and remotely
git tag -d 1.0.0
git push origin :refs/tags/1.0.0

# Re-run the workflow
# Or manually trigger from Actions tab
```

### Issue: Slack notification fails

**Symptoms**: GitHub release is created but the "Notify Slack" step fails

**Solutions**:

1. **Missing webhook**: Set the `SLACK_WEBHOOK_URL` secret
   - Go to: Settings > Secrets and variables > Actions
   - Add secret: `SLACK_WEBHOOK_URL` (incoming webhook for `#mobile_releases`)

2. **HTTP error from Slack**: Check the step log for the status code and response body. Re-run the failed job once the webhook is fixed.

### Issue: Checksum mismatch in Package.swift

**Symptoms**: SPM users report checksum errors

**Solution**:
The workflow automatically calculates the checksum. If there's an issue:

```bash
# Manually update checksum
cd /path/to/repo
./scripts/update_spm.sh 1.0.0
git add Package.swift
git commit -m "Update SPM checksum"
git push
```

### Issue: PR not created

**Symptoms**: Workflow succeeds but no PR appears

**Solutions**:

1. Check if PR already exists:
   - Go to: Pull Requests tab
   - Look for open PR from your release branch

2. Check GitHub CLI authentication:
   - Ensure `GITHUB_TOKEN` has correct permissions
   - Required: `contents: write`, `pull-requests: write`

3. Manually create PR:
   ```bash
   gh pr create --base main \
     --head releases/1.x.x/1.0.x/1.0.0 \
     --title "chore: release 1.0.0" \
     --body "Release version 1.0.0"
   ```

---

## Simple Explanation: How It Works

### 🎯 The Big Picture

Think of the release process as a **two-step automation**:

```
Step 1: PREPARE     →     Step 2: PUBLISH
(You create branch)   →   (You merge PR)
   ↓                        ↓
Automation does:         Automation does:
• Update versions        • Create release
• Create tag             • Upload files
• Open PR                • Notify Slack
```

### 🔄 Real-World Example

**Scenario**: You want to release version `1.0.0`

#### What You Do (2 actions):

```bash
# 1️⃣ Create & push branch
git checkout -b releases/1.x.x/1.0.x/1.0.0
git push origin releases/1.x.x/1.0.x/1.0.0

# 2️⃣ Review & merge PR (after automation creates it)
# Done! ✅
```

#### What Automation Does (Everything else):

**After Step 1** (push branch):
- ✅ Reads "1.0.0" from branch name
- ✅ Updates Carthage files
- ✅ Updates Podspec
- ✅ Updates Package.swift
- ✅ Updates README
- ✅ Creates git tag `1.0.0`
- ✅ Opens PR to main

**After Step 2** (merge PR):
- ✅ Creates ZIP files
- ✅ Creates GitHub release
- ✅ Uploads static & dynamic XCFrameworks
- ✅ Notifies Slack #mobile_releases

### 🎬 Visual Timeline

```
Time    You                    Automation
────────────────────────────────────────────────────────────
09:00   Create branch          
        releases/1.x.x/
        1.0.x/1.0.0
                               
09:01   Push to GitHub         🤖 Workflow starts...
                               
09:03                          ✅ Versions updated
                               ✅ Tag created
                               ✅ PR opened
                               
09:10   Review PR
        (check versions)
        
09:15   Merge PR               🤖 Workflow starts...
                               
09:17                          ✅ ZIPs created
                               ✅ Release published
                               ✅ Slack notified    
                               
09:20                          🎉 RELEASE LIVE!
```

### 💡 Key Concepts

#### Branch Name = Version Number

The workflow extracts the version from your branch name:

| Branch Name | Version Extracted | Valid? |
|-------------|-------------------|--------|
| `releases/1.x.x/1.0.x/1.0.0` | `1.0.0` | ✅ |
| `releases/1.x.x/1.0.x/1.0.0_rc1` | `1.0.0` | ✅ (ignores _rc1) |
| `releases/2.x.x/2.1.x/2.1.5` | `2.1.5` | ✅ |
| `releases/1.0.0` | ❌ Invalid | Use full path |
| `releases/v1.0.0` | ❌ Invalid | No 'v' prefix |

#### Two XCFrameworks Required

Before pushing your release branch, ensure both exist:

```bash
# Static (in root)
AppsFlyerRPC.xcframework/
  ├── ios-arm64/
  └── ios-arm64_x86_64-simulator/

# Dynamic (in Dynamic folder)
Dynamic/AppsFlyerRPC.xcframework/
  ├── ios-arm64/
  └── ios-arm64_x86_64-simulator/
```

#### What Gets Updated Automatically

| File | What Changes | Example |
|------|--------------|---------|
| `Carthage/AppsFlyerRPC-static.json` | New version entry | `"1.0.0": "https://..."` |
| `Carthage/AppsFlyerRPC-dynamic.json` | New version entry | `"1.0.0": "https://..."` |
| `AppsFlyerRPC.podspec` | Version number | `s.version = "1.0.0"` |
| `Package.swift` | URL + checksum | New download link & hash |
| `README.md` | Version examples | Updated installation code |

---

## Quick Reference

### ✅ Checklist Before Release

```bash
# 1. XCFrameworks exist?
ls AppsFlyerRPC.xcframework/
ls Dynamic/AppsFlyerRPC.xcframework/

# 2. On correct branch?
git checkout main
git pull

# 3. Ready to release? Create branch!
git checkout -b releases/1.x.x/1.0.x/1.0.0
git push origin releases/1.x.x/1.0.x/1.0.0
```

### 🔍 Where to Check Progress

| What | Where to Look |
|------|---------------|
| Workflow running? | https://github.com/AppsFlyerSDK/appsflyer-apple-rpc/actions |
| PR created? | https://github.com/AppsFlyerSDK/appsflyer-apple-rpc/pulls |
| Release published? | https://github.com/AppsFlyerSDK/appsflyer-apple-rpc/releases |
| Slack notified? | `#mobile_releases` |

### 🆘 Something Wrong?

| Problem | Quick Fix |
|---------|-----------|
| Workflow didn't start | Check branch name matches `releases/**` |
| Missing XCFrameworks | Copy them and push again |
| Wrong version in PR | Close PR, delete branch, recreate with correct name |
| Tag already exists | Delete tag: `git push origin :refs/tags/1.0.0` |

---

## Manual Release (Emergency Fallback)

If automation completely fails, run these 5 commands:

```bash
# 1. Update versions
./scripts/update_carthage.sh 1.0.0
./scripts/update_podspec.sh 1.0.0
./scripts/update_spm.sh 1.0.0
./scripts/update_readme.sh 1.0.0

# 2. Tag & push
git tag 1.0.0 -m "Release 1.0.0"
git push origin 1.0.0

# 3. Create ZIPs
./scripts/zip_artifacts.sh

# 4. GitHub release
gh release create 1.0.0 \
  --title "1.0.0" \
  --notes "Release 1.0.0" \
  AppsFlyerRPC-static.xcframework.zip \
  AppsFlyerRPC-dynamic.xcframework.zip
```

---

## Questions?

- **Internal**: Mobile SDK team
- **External**: support@appsflyer.com
- **Issues**: https://github.com/AppsFlyerSDK/appsflyer-apple-rpc/issues

---

*Last Updated: December 2025*
