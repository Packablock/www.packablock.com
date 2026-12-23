---
layout: default
title: Keyturn Authenticator Privacy Policy
description: Privacy Policy for Keyturn Authenticator (com.packablock.keyturn) on Android and iOS.
permalink: /keyturn/privacy/
---

<article class="about-article article-layout">
  <header class="article-header">
    <h1 class="article-title">Keyturn Authenticator Privacy Policy</h1>
    <p class="article-subtitle">
      Effective Date: December 23, 2026 &middot; Application ID: <code>com.packablock.keyturn</code>
    </p>
  </header>

  <div class="article-content">
    <section class="article-section">
      <p class="lead-paragraph">
        <strong>Keyturn Authenticator</strong> is a local-first two-factor verification and approval app operated by Packablock. We do not sell your data, run advertising trackers, or store your verification secrets on Packablock servers.
      </p>
    </section>

    <section class="article-section">
      <h2>1. Data Stored Locally on Your Device</h2>
      <p>
        All verification code seeds, paired server configurations, device signing keys, and local verified audit log files (<code>chain.yaml</code>) are stored directly on your device. Device signing keys are protected by Android Keystore / StrongBox on Android and the Secure Enclave on iOS and cannot be exported.
      </p>
      <p>
        Keyturn Authenticator does not back up private signing keys or verification secrets to iCloud, Google Drive, or Packablock cloud storage.
      </p>
    </section>

    <section class="article-section">
      <h2>2. Camera Permission</h2>
      <p>
        Camera access is requested only when you choose to scan a QR code (such as an <code>otpauth://</code> verification code, a rotating switchboard code, or a server pairing code). QR decoding runs locally on your device. No photos or video frames are saved or uploaded.
      </p>
    </section>

    <section class="article-section">
      <h2>3. Biometrics (Face ID, Touch ID &amp; Android BiometricPrompt)</h2>
      <p>
        When you confirm an approval or container action, Keyturn asks the operating system to verify your identity via Face ID, Touch ID, fingerprint, or device passcode. Biometric verification is handled entirely by iOS or Android; Keyturn never reads, collects, or transmits biometric templates.
      </p>
    </section>

    <section class="article-section">
      <h2>4. Push Notifications (APNs &amp; FCM)</h2>
      <p>
        If you pair a server that sends approval alerts, push notifications via Apple Push Notification service (APNs) or Firebase Cloud Messaging (FCM) carry only an opaque request identifier and server label. Sensitive request details are fetched directly by the app from your paired server or relay.
      </p>
    </section>

    <section class="article-section">
      <h2>5. Network Connections</h2>
      <p>
        Keyturn connects only to the servers and relays you explicitly pair (for example, your self-hosted switchboard or automation nodes). We do not send analytics, crash telemetry, or usage logs to third-party ad networks.
      </p>
    </section>

    <section class="article-section">
      <h2>6. Data Deletion &amp; Contact</h2>
      <p>
        You can delete individual verification accounts at any time inside the app, export your local audit logs, or uninstall Keyturn Authenticator to immediately remove all locally stored keys, accounts, and logs.
      </p>
      <p>
        Questions about this policy can be sent to <a href="mailto:support@packablock.com">support@packablock.com</a>. See also our <a href="/keyturn/terms/">Terms of Use</a>.
      </p>
    </section>
  </div>
</article>
