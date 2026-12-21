# Doumen Privacy Policy (iOS/iPadOS)

Last Updated: December 21, 2026
Operator: ZhangXu (Chinese name: 张旭; brand name: Xuyu Tech)
Contact: xuyutechnologies@outlook.com

Doumen is a local-first bead pattern maker and editor. This policy applies to Doumen for iOS/iPadOS and explains how Doumen handles your information and how you can manage it. For the Android version, see the [Android Privacy Policy](https://doumen.work/en/android/privacy/).

## 1. On-Device Processing

Doumen does not require registration or login for its core local features. You can use all core on-device tools—importing images, generating and recognizing patterns, editing grids, managing inventory and making progress, exporting files, local backups, and optional iCloud sync on iOS/iPadOS—without signing in. If you do not sign in, Doumen does not collect any of the optional Doumen Account information described below. Images you import, patterns you create, project names, edits, inventory and making progress, export settings, and language and appearance preferences are stored on your device by default.

Image cropping, color sampling, OCR-assisted import, and background cleanup are performed on your device. Diagnostic records remain local by default; you can choose to send diagnostics through Report a Problem in the app or separately email materials to support.

Exported PNG files may contain project data and the source image. If you share such a file, its embedded data is shared with it.

### User-Initiated Share Codes

When you choose to create a share code, the encoded data for the selected pattern, including its dimensions, palette, and grid contents, is uploaded to the Doumen sharing service to create the code and allow people with the code to retrieve the pattern. The sharing service receives the IP address of network requests. A randomly generated installation credential used to manage shares is stored on your device and provided in related requests.

### User-Initiated Diagnostic Feedback

Only when you tap Send in Doumen’s Report a Problem form does Doumen send the permitted diagnostic records and your optional problem description and contact email to the diagnostic service. Neither a description nor an email address is required. Diagnostics are not uploaded automatically or silently. Materials you separately email to support are used only to handle your request.

In iOS versions that support installation association, a report you choose to send may also contain a SHA-256 digest of this installation’s credential, used to associate reports from the same installation. Doumen reuses the existing local sharing credential; if it is missing when you first open feedback, the existing mechanism creates it locally, without creating a separate diagnostic identity or sending the credential itself. This field belongs to the report environment, not to the failure-event summaries described below. It is neither an account nor a permanent hardware identity, and reinstalling, clearing data, or device migration may affect association. The field can be omitted if the credential is unavailable or retrieval times out, without preventing feedback. The local credential follows its existing retention mechanism; the digest is uploaded only when you choose to send a report, retained with that report for the seven-day period below, and not used for advertising tracking.

Diagnostic records may include app and OS versions, device model, random run/page/action associations, fixed operation and error codes, counts and durations, resource summaries, source-image dimensions and byte counts, normalized crop bounds, complete import links from supported sources, manual review coordinates and color-confirmation or undo records, and backup identifiers and snapshot times used to connect troubleshooting evidence. Sync diagnostics may also include anonymous object and content associations within one session, file-role categories, validation rules, and lifecycle categories, format versions, and necessary counts for local, remote, and previous-sync states. Sync object and content associations in feedback change between sessions; original project or cloud-record identifiers, original content hashes, account identities, and sync credentials are not sent. Complete import links may contain access tokens; please do not publish a feedback report. Feedback does not upload source images or project files. The new system summaries do not include raw system logs, call stacks, or arbitrary exception text.

OS-provided crash, hang, and exit-category summaries may cover approximately the previous 24 hours or older delayed reports. Their coverage interval, receipt time, and source build are recorded separately. They do not establish that an event occurred during your current action or app run, and missing records do not establish that no problem occurred.

Ordinary on-device diagnostics use a rolling 30-minute window. System summaries are retained only if received within 30 minutes, although their original OS coverage period may be older. Sanitized summaries and limited direct evidence of allowlisted startup upgrade failures, local data mount failures, and data-version protection blocks that ultimately prevent access to the app, as well as sync failures, may be retained locally for up to seven days. This does not extend the full activity history. Startup blocks and sync failures are recorded separately; sync cancellation and ordinary account or inventory selection prompts do not qualify for seven-day retention on that basis. A summary expires seven days after that failure is first recorded; each item of direct evidence expires seven days after its original occurrence. Repeated failures do not renew these periods, and recovery does not reset them. A genuinely successful sync may record recovery; dismissing a prompt does not establish recovery.

Seven-day failure summaries may include fixed failure and error codes, necessary migration or sync state, source builds, random incident or session associations, first and last recorded times, repeat counts, and recovery results. Limited sync-failure evidence may also contain the anonymous object and content associations within one session described above. They do not include arbitrary exception text, raw call stacks, project names, file paths, accounts, persistent device or project identifiers, original cloud-record identifiers, original content hashes, sync credentials, complete import links, source images, or project files. The startup-block area and sync-failure area each hold at most 16 incidents, each with at most 16 direct evidence records, and each area is limited to 512 KiB. Startup-block incidents are also limited to 32 KiB each. Ordinary events, system summaries, both types of failure records, and pending snapshots share a maximum local allowance of 2 MiB; storage pressure may remove records earlier. When the app is not running, physical files cannot be cleaned up at their exact expiry time. Cleanup runs first on the next launch, and expired records are not sent again.

Reports still upload only when you tap Send and are used only for restricted internal troubleshooting. Server rules remain unchanged: reports are retained for seven days after server receipt, become unavailable to internal readers on expiry, and are removed by scheduled cleanup. The local and server retention periods start separately, so the server retention period may end nearly fourteen days after the original failure. Only a minimal used-report-code marker is kept long term to prevent an old code from referring to another report.

## 2. Optional Doumen Account and Logged-In Device Management

Doumen offers an optional account sign-in and automatic registration feature. Only when you actively open the sign-in flow, review and agree to the Terms of Service and this Privacy Policy, and sign in or register using an email verification code does Doumen transmit and process the following information through the Doumen account service:

### Account Identity, Profile, and Daily Check-In Information

- **Email address**: Used to send 6-digit one-time verification codes for sign-in, automatic registration, and account deletion confirmation, to authenticate your account, and to display your masked or read-only bound email in Account Management. Verification codes expire after 5 minutes and are used only for that verification.
- **Account identifiers**: A system-generated internal account ID and a cryptographically random, non-sequential public Account ID (`DM-XXXX-XXXX`, excluding ambiguous characters). Your public Account ID is shown read-only in Account Management with one-tap copy solely to help support troubleshoot issues with you; it cannot be used to look up other users publicly.
- **Nickname**: A randomly numbered default nickname generated upon registration in your app language (such as `Doumen-XXXXX`) and any nickname you edit and save (2–20 characters) for in-app profile display. The server performs basic safety and anti-impersonation validation on nicknames.
- **Built-in pixel avatar ID**: The identifier of the character avatar you select from Doumen's official built-in pixel avatar set. Doumen does not support uploading photos from your photo library as an avatar and does not request photo-library permission for avatars.
- **Commemorative badge status**: For eligible early accounts created during the inaugural window (the first 10,000 registered accounts), the server automatically records the unlocked status and grant timestamp of the "Founding Beader" commemorative badge for display on your account card and badge details sheet. The internal counter used to determine eligibility stays strictly server-side and is never returned or displayed publicly.
- **Daily check-in and Bead jar records**: When you actively tap Check In, the server records your check-in date (UTC+8), consecutive check-in streak, Bead count earned, and jar color-mix entries solely to display and sync your Bead balance, historical jars, and check-in history inside the app.
- **Necessary network information**: When your device requests a verification code, signs in, or manages your account, the account service receives the network request's IP address solely for transport, rate limiting, and anti-abuse protection.

This information is used solely for account authentication, profile and check-in display, support troubleshooting, and account security. Automatic pattern grid and color-code recognition runs locally on your device; online requests during automatic recognition transmit only account/quota reservation, completion, and refund metadata to Doumen servers to check daily usage eligibility, without uploading image content. Except when you actively enable Same-Account Cross-Device Cloud Sync described below (which syncs only pattern data, inventory data, and making progress, without uploading source images) or actively tap "Feedback inaccurate" to submit recognition feedback (which uploads minimal necessary images/crops and recognition diagnostic data), the optional account does **not** upload your local patterns, source images, making progress, or inventory to Doumen account servers.

### Logged-In Device Information and Concurrency Management

To secure your account and enforce the concurrent sign-in device limit (the number of devices that can be signed in concurrently depends on your membership tier and server configuration; by default, Free supports 1 device, Bean Pass supports 2 devices, and Annual Gold supports 3 devices, subject to the in-app display and live configuration), the account service records the following necessary information for each signed-in device:

- **Device model or name** (falling back to a generic platform name if the OS restricts custom device names);
- **Operating system platform and version** (iOS or Android and OS version);
- **Irreversible keyed hash of an anonymous per-install identifier**: Used solely to recognize repeat sign-ins on the same app installation and rotate sessions in place; Doumen does not collect IMEI, MAC addresses, or cross-app advertising identifiers for account login;
- **Hashed session token, session status, and last active timestamp**: The server stores only an irreversible cryptographic hash of your session token and never stores plaintext tokens. Your device stores its session token in system secure storage (iOS Data Protection Keychain) and keeps a local profile and Bead display cache so the app opens without blocking offline.

You can view your active devices and sign out other devices at any time under Account Management → Logged-In Devices. If you reach the device limit and confirm replacing an older device on a new device—or if a limit change reduces the limit—signed-out devices automatically revert to guest mode on their next online refresh without deleting any local patterns on those devices.

### Retention and In-App Self-Service Account Deletion

- **Active sessions and temporary security records**: Each device session has a 30-day rolling expiration (refreshed during active use). Signed-out, revoked, or expired device records are retained on the server for up to 30 days solely so a signed-out device can display a one-time notice on its next online refresh, after which scheduled cleanup removes them. One-time verification challenges and over-limit replacement tickets expire within minutes and are scrubbed and cleaned up automatically.
- **Self-service in-app deletion**: You can permanently delete your account at any time in the app via Me → Account Management → Delete Account by reviewing the deletion consequences, confirming awareness, and completing a second 6-digit email verification code check.
- **Immediate erasure and local data preservation**: Upon verified deletion, the Doumen account service **immediately and permanently deletes** your cloud account identity (email address and internal/public account IDs), nickname, built-in avatar selection, commemorative badge status, all daily check-in and Bead jar records, and all associated device session and pending verification records. Deleting your account does **not** delete, hide, or alter any patterns, making progress, folders, or inventory saved locally on your device; local data remains under your control.
- **Retired public Account ID tombstone**: To ensure a deleted account's public Account ID (`DM-XXXX-XXXX`) is never reissued to another user, the server retains only a minimal, irreversible cryptographic hash of the retired public Account ID and its retirement timestamp, without plaintext IDs, email addresses, or other personal profile data. Routine encrypted database backups expire on their standard rotation schedule and are not used to restore deleted accounts.

## 3. Optional Cross-Device Cloud Sync and iCloud Sync

### Same-Account Cross-Device Cloud Sync

For accounts with the corresponding membership or entitlement, when you sign in to a Doumen Account and actively enable Same-Account Cross-Device Cloud Sync in the app, Doumen Cloud Sync syncs the pattern data, inventory data, and making progress you choose to sync across signed-in devices on the same Doumen Account and transmits it over HTTPS to the Doumen cloud sync service for cross-device sync and restoration. Same-Account Cross-Device Cloud Sync does not upload your source images. Same-Account Cross-Device Cloud Sync and Apple iCloud-based sync are mutually exclusive, and you choose one method yourself: if you choose Same-Account Cross-Device Cloud Sync, projects are not simultaneously written to iCloud; if you choose iCloud sync, data is not uploaded to the Doumen cloud sync service. After you disable cloud sync, the current device stops uploading and pulling; you can manage content in the cloud sync service through the in-app sync management features as prompted.

### Optional iCloud Sync on iOS/iPadOS

If you enable iCloud sync on iOS/iPadOS, project files, source assets, and sync metadata are stored in your iCloud account through Apple services. This method does not go through the Doumen cloud sync service, and Doumen does not receive your iCloud project content through this feature.

After sync is disabled, the current device stops syncing. Data already stored in iCloud remains under your control through Doumen, device settings, or iCloud. Apple processes this data under its terms and privacy policy.

## 4. Membership Purchase History and Transaction Records (StoreKit 2)

When you purchase annual paid membership on iOS, restore purchases, check membership entitlement, or Apple sends a subscription status callback, Doumen collects and processes the transaction identifier (Transaction ID) and original transaction identifier, subscription status, and purchase history through Apple StoreKit 2 for App Functionality—specifically verifying annual membership entitlement, restoring purchases, syncing refund or revocation status, and anti-fraud. Doumen does not collect or store your full payment card details or Apple Account password.

To calculate fair-use membership quotas and perform anti-fraud and operational analytics, when you sign in and use membership or online recognition features, the server processes feature-usage markers that do not include images or project content (such as real import, generation, editing, and making-session-start events) and bucketed active duration to produce membership daily-usage summary records. To meet financial reconciliation obligations, preserve refund and dispute evidence, and prevent abusive refunds and misuse, Doumen retains order and payment transaction records, agreement/terms version acceptance records, membership daily-usage summary status, and after-sales/refund decision records for at least 3 years. After you delete your Doumen Account, we archive these records in de-identified form solely for financial reconciliation, dispute evidence, and anti-abuse, and no longer use them for routine business display.

Originals of verification materials submitted for minor-purchase review under the Doumen Membership Terms (iOS)—such as guardianship relationship proof and Apple purchase receipt screenshots—are excluded from the 3-year archive above, are used solely for that manual review, and are permanently deleted within 7 calendar days after the review concludes; we retain only the de-identified review conclusion and audit timestamps.

## 5. Online Automatic Pattern Recognition and Voluntary Recognition Feedback

Automatic pattern grid and color-code recognition (including V10 fully automatic recognition) runs locally on your device. If an automatic recognition requires network access, it transmits only metadata such as account/quota reservation, completion, and refund status over HTTPS to Doumen servers to check daily usage eligibility and daily quotas; these online requests do not upload your image content or recognition image data.

Only when you actively tap "Feedback inaccurate" does Doumen upload over HTTPS the minimal necessary image content/crops and recognition diagnostic data required for that feedback to Doumen servers, solely to investigate and improve recognition accuracy. Apart from such voluntary feedback, Doumen does not upload recognition images or diagnostic data; Doumen does not use it for advertising or cross-app tracking.

Online automatic recognition may be subject to reasonable personal-use daily quotas and rate limits (for example, a high allowance for paid members and an independent daily free allowance for Bean Pass users), as shown in the app and live configuration.

## 6. Analytics

Doumen enables Umeng (U-App) mobile analytics only after you agree. If you decline, Doumen exits and you can open it again to choose.

Umeng analytics is used to understand app launches, sessions, and feature usage so we can improve the product and perform basic anti-fraud checks. The information that may be processed includes:

- App information: app version, release channel, and SDK version;
- Usage information: launch time, session duration, and feature events that do not include images, patterns, or project content;
- Device and system information: device model, operating system version, language, time zone, disk, CPU, and battery information;
- Network information: IP address, network status, and network service provider;
- Device or installation identifiers: which may include OpenUDID, GUID, or the Umeng device identifier (excluding IDFA used for cross-app tracking).

Doumen does not upload your imported images, pattern content, project files, project names, or exported files through Umeng, and does not collect precise location or a list of installed apps through Umeng.

- Service name: Umeng Mobile Analytics SDK (U-App)
- Service provider: Umeng Tongxin (Beijing) Technology Co., Ltd. (友盟同欣（北京）科技有限公司)
- How it is used: after you agree, the SDK automatically collects the information above and transmits it to Umeng servers to generate analytics reports
- Storage location: under the Umeng privacy policy, the information is stored in China
- Retention: kept only for the shortest period needed to serve the analytics and anti-fraud purposes and to meet security and legal obligations, then deleted or anonymized
- [Umeng Privacy Policy](https://www.umeng.com/page/policy)
- [Umeng device opt-out page](https://outdip.umeng.com/opt_out.html)
- Umeng privacy contact: Umeng_Legal@service.umeng.com

We require third parties to protect your information in accordance with this policy and applicable law.

## 7. Advertising and Third-Party SDK (Pangle / GroMore)

Doumen integrates the Pangle / GroMore advertising SDK (Ads-CN/BUAdSDK, provider: Beijing Jiliang Engine Network Technology Co., Ltd. / 北京巨量引擎网络技术有限公司, Pangle CN; [Privacy Policy](https://www.csjplatform.com/terms/gromoresdk-privacy)) in the iOS app to display splash ads to non-paying members and measure ad delivery. Doumen initializes the advertising SDK and requests ads only after you agree to this policy. Personalized ad recommendations are enabled by default; you can turn off personalized ads at any time in the app's Settings, after which Doumen displays only non-personalized ads. Paid members are ad-free and do not see splash or other in-app advertising during the valid period.

**App Tracking Transparency (ATT) and IDFA**: Doumen integrates Apple's App Tracking Transparency (ATT) framework on iOS/iPadOS, and the app's privacy manifest sets `NSPrivacyTracking` to `true` (only Device ID / IDFA is used for third-party advertising tracking when authorized by you). Only when you are a non-paying user, have agreed to this policy, explicitly tap "Allow" in Apple's ATT prompt, and keep Personalized Ads enabled in the app's Settings will the Pangle / GroMore advertising SDK read IDFA for third-party ad delivery, personalized recommendations, and ad attribution. If you decline ATT, tracking is restricted by the OS, or you disable Personalized Ads in the app's Settings, Doumen blocks IDFA access for the advertising SDK and does not perform cross-app ad tracking. The advertising SDK may also process device and system information, network information (such as IP address and network status), ad request, impression, click, and measurement data, and anonymous installation identifiers used for frequency control and anti-fraud as advertising data. Doumen does not share your precise location, Wi-Fi BSSID, motion/shake sensor data, account profile, or local pattern content with the advertising SDK.

Non-paying members may see splash ads. You can manage personalized advertising preferences at any time in the app's Settings, or adjust or revoke tracking permission in iOS Settings → Privacy & Security → Tracking.

## 8. Extracting Images from Share Links

When you choose to extract images from a share link, Doumen requests the linked content and downloads images directly from the source platform and its image services. Those services receive the link information needed for the request (which may include a share token), your IP address, and network information such as request headers, and process it under their own rules. Doumen does not relay these requests through developer-operated servers; pattern recognition and editing remain on device. Saving images to Photos depends on your selection and system permission.

### Announcement Requests

Versions of Doumen that support announcements request them from the announcement service, for example when refreshing on the home screen or returning to the foreground. The request includes the app version, release channel, operating system version, and device model; the server also receives the IP address needed for the network request.

## 9. System Permissions

Doumen uses the following system features only when required for the related function:

- System photo or file picker: choose images to process;
- Photo-library add permission: save exported images to Photos;
- File and sharing features: import, save, or share files;
- Notification permission (APNs, optional): only when you enable service, import, or export notifications, Doumen requests system notification permission and collects the APNs device token solely to deliver the corresponding notifications; push tokens are not IDFA and are not used for advertising or cross-app tracking. You can disable notification permission at any time in system settings;
- App Tracking Transparency (ATT, optional): only after you agree to this policy, non-paying users may see Apple's system tracking prompt asking whether to allow reading the device advertising identifier (IDFA) for third-party ad recommendations and attribution while Personalized Ads is enabled; declining does not affect any app features, and you can adjust or revoke permission at any time in iOS Settings → Privacy & Security → Tracking or in the app's Settings → Personalized Ads; and
- iCloud (iOS/iPadOS only): sync projects after you enable sync.

## 10. Retention, Deletion, and Your Rights

You manage local projects on your device; diagnostic records and submitted reports follow the windows and retention periods above. Uninstalling Doumen usually removes data in the app sandbox. Content saved to Photos, Files, iCloud on iOS/iPadOS, or shared with others must be managed or deleted in those locations.

If you sign in to an optional Doumen Account, you can view or update your nickname and built-in avatar, manage logged-in devices, sign out, or permanently delete your account directly in Account Management. Retention periods and deletion effects for account data are described in Section 2 ("Optional Doumen Account and Logged-In Device Management") above.

Support email is retained only as needed to respond, maintain necessary records, or meet legal obligations.

You can access, export, correct, or delete local data through Doumen and system features. You may also contact us to request access, correction, deletion, or other applicable privacy rights.

This app's Apple privacy manifest (PrivacyInfo.xcprivacy) declares support for collecting Device ID (IDFA) for third-party advertising tracking only when explicitly authorized via Apple ATT with Personalized Ads enabled (NSPrivacyTracking = true; only Device ID involves tracking when authorized, and the other 10 data types are not used for cross-app tracking) and lists 11 possible collected data types: Device ID, Email Address, Customer Support, Other User Content, Browsing History, Product Interaction, Performance Data, Other Diagnostic Data, Purchase History, User ID, and Advertising Data. The specific purposes, contexts, and retention periods for each type are described in the corresponding sections of this policy.

### Children's Personal Information

If a user is under 14, their parent or other guardian should read this policy with them and decide whether to consent before their personal information is processed. The relevant sections of this policy describe the purposes, methods, types, third parties, and specified retention periods for information processing. A guardian may use the contact email below to request access, correction, deletion, withdrawal of consent, or to make a complaint.

Doumen does not request a date of birth or age and does not use age identification, age gates, or profiling of minors.

## 11. Policy Updates and Contact

If our information practices change materially, we will update this policy and seek consent again where required by law.

For questions, comments, or complaints, contact: xuyutechnologies@outlook.com
