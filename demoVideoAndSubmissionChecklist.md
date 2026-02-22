# Demo Video and Submission Checklist for Google Play

## IMPORTANT

Mid scenes must clearly show the foreground service notification. The previous rejection was because the reviewer could not see the connection between FOREGROUND_SERVICE and the user-facing feature.

---

## Demo Video Script (90-120 seconds)

### Scene 1: App Idle State (0:00-0:10)
- **Show:** App open on main screen. Pull down notification shade - no foreground service running.
- **Text on screen:** "No foreground service running when idle"
- **Narration:** "ReachMe has zero foreground services running when no alert is active."

### Scene 2: Alert Configuration (0:10-0:25)
- **Show:** Navigate to Settings > Sound configuration. Show beep selection, alarm sound, timing options.
- **Text:** "User configures alert sounds"
- **Narration:** "Users configure how they want to be alerted - beep tone selection, alarm sound, and timing preferences."

### Scene 3: Alert Arrives - THE KEY SCENE (0:25-0:55)
- **Show:**
  1. Lock the phone or put it in DND mode
  2. Have someone trigger a ReachMe alert (from web dashboard or another device)
  3. WakeUpActivity appears with the alert
  4. Pull down notification shade - show the "ReachMe Alert" foreground service notification clearly
  5. Alarm sound plays audibly (show volume indicator)
- **Text:** "FOREGROUND_SERVICE_MEDIA_PLAYBACK in action - visible notification + audible alarm"
- **Narration:** "When an alert arrives, a foreground service starts to play alarm sounds. The 'ReachMe Alert' notification appears immediately. This is the ONLY time a foreground service runs - specifically to play these alert sounds through Do Not Disturb."

### Scene 4: User Stops the Alert (0:55-1:10)
- **Show:**
  1. Tap notification to open Controls screen
  2. Tap "Silence All Sounds" button
  3. Notification disappears, alarm stops
  4. Pull down notification shade - no foreground service
- **Text:** "User has full control - service stops immediately"
- **Narration:** "The user can stop the alert instantly. The foreground service ends, the notification disappears, and no service remains running."

### Scene 5: Background Polling - No Foreground Service (1:10-1:25)
- **Show:**
  1. App in background (recent apps or home screen)
  2. Wait a few seconds - a brief "Checking inbox" notification appears and disappears (regular notification, NOT a foreground service)
  3. Pull down notification shade - confirm no persistent service running
- **Text:** "Background polling uses Exact Alarms + WorkManager - NO foreground service"
- **Narration:** "Background message checking uses standard Android scheduling APIs. A brief notification appears during checks but no foreground service is involved."

### Scene 6: Summary (1:25-1:35)
- **Show:** Checklist on screen:
  - Foreground service ONLY for alert sound playback
  - Visible notification always shown during playback
  - User can stop immediately
  - Auto-stops after 2 minutes max
  - No background data sync service
- **Narration:** "ReachMe uses foreground services responsibly - only for audible alerts, always with user visibility and control."

---

## Video Technical Requirements

- **Duration:** 90-120 seconds
- **Resolution:** 1080p minimum (1920x1080)
- **Format:** MP4 (H.264 codec)
- **Audio:** Clear narration with device sound effects
- **Frame rate:** 30fps minimum
- Enable "Show taps" in Developer Options
- Use clean test device with no personal data
- Dismiss all unrelated notifications before recording

---

## Submission Checklist

### Play Console Form
- [ ] Select FOREGROUND_SERVICE_MEDIA_PLAYBACK (NOT Data Sync)
- [ ] Remove any old Data Sync declaration
- [ ] Paste declaration text from ForegroundServiceDecleration.md

### Video
- [ ] Record new video following the script above
- [ ] Ensure notification shade is shown in every scene
- [ ] Upload to Play Console under App content > Foreground Service

### Screenshots to Attach
- [ ] Foreground service notification in notification shade during alert
- [ ] WakeUpActivity showing alert message
- [ ] Controls screen with "Silence All Sounds" button
- [ ] App idle with no foreground service notification

### Store Description
- [ ] Update Play Store listing with text from storeListingGooglePlay.txt

### Build Verification
- [ ] Run AAB through bundletool and confirm manifest contains only FOREGROUND_SERVICE + FOREGROUND_SERVICE_MEDIA_PLAYBACK
- [ ] Verify no DATA_SYNC permission in the bundle
