# Privacy Policy for Focus Tracker

**Last updated: January 2025**

## Overview
Focus Tracker is a Chrome extension that measures your actual focus time using AI-powered face detection. We are committed to protecting your privacy.

## Data Collection
Focus Tracker collects the following data, which is stored **locally on your device only**:

### 1. Focus Time Data
- Time spent on each website domain
- Daily/weekly/monthly focus statistics
- Pomodoro session counts

### 2. Todo List Data
- Task names and categories
- Time spent per task
- Completion status

### 3. Camera Data
- **We do NOT record, save, or transmit any camera footage**
- Face detection runs entirely locally using TensorFlow.js
- Only "face detected" or "not detected" signals are used

## Data Storage
- All data is stored locally using Chrome's storage API and IndexedDB
- **No data is ever sent to external servers**
- **No data is shared with third parties**

## Permissions Used

| Permission | Purpose |
|------------|---------|
| `tabs` | Track which websites you spend time on |
| `activeTab` | Display website favicons |
| `storage` | Save your data locally |
| `alarms` | Pomodoro timer functionality |
| `notifications` | Alert when sessions complete |
| `offscreen` | Run face detection in background |

## Your Rights
- You can delete all your data at any time through the extension
- You can disable camera access in your browser settings
- You can uninstall the extension to remove all stored data

## Contact
For questions about this privacy policy, please create an issue on our GitHub repository.

## Changes
We may update this policy. Changes will be posted on this page.
