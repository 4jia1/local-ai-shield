# Local AI Shield

**100% Offline AI Privacy Firewall for macOS · Provable 0 Bytes Sent**

Local AI Shield detects and pseudonymizes sensitive data (names, companies, emails, phone numbers, addresses, amounts, IDs, and API keys) locally on your Mac before you paste into ChatGPT, Claude, Gemini, or any cloud AI — then restores the real names back in one click.

- **Provably 100% Offline (`0 Bytes Sent`)**: Runs inside macOS App Sandbox with zero network entitlements (`com.apple.security.network.client` and `com.apple.security.network.server` are both absent).
- **Quick Sanitize (`⌥⌘S`) & Quick Restore (`⌥⌘R`)**: Floating clipboard firewall with zero Accessibility permissions required.
- **Multi-Session Workbench**: Review highlighted entities, merge/split variants, and switch between Verbatim and Canonical restoration.
- **Free & One-Time Pro**: Free includes up to 5,000 characters per scan with unlimited daily uses. Optional one-time Mac App Store Pro purchase unlocks unlimited length, full multi-page PDF/DOCX extraction, custom glossaries, AES-256-GCM persistent vault with Touch ID, and zero-plaintext compliance audit receipts.

---

## Privacy Policy / 隐私政策

Read the full bilingual Privacy Policy here: [PRIVACY.md](./PRIVACY.md)

You can independently verify zero network access in Terminal at any time:

```bash
codesign -d --entitlements :- "/Applications/Local AI Shield.app"
```

---

## Support / 技术支持

- **Bug Reports, Questions & Feature Requests**: Please open an issue in the **[Issues](../../issues)** tab of this repository.
- **Restore Pro Purchase**: If you reinstalled macOS or moved to a new Mac signed in with the same Apple Account, open **Local AI Shield → Settings (`⌘,`) → Restore Purchases** (or click **Restore Purchases** on the Pro upgrade sheet).
- **问题反馈与技术支持**：如有使用问题、功能建议或内购恢复疑问，请在仓库顶部的 **[Issues](../../issues)** 提交反馈，我们会尽快回复。
