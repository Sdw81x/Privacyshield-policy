PrivacyShield Privacy Policy

Last updated: Dcember 18, 2026
Developer contact: SdwTokens81@gmail.com

PrivacyShield is a Chrome extension with experimental privacy controls: geolocation blocking, WebRTC IP-leak protection, and anti-tracking. This policy describes what the extension stores, what it accesses, and what leaves your browser. It applies to version 0.5.0.

1. Summary
PrivacyShield does not collect, transmit, sell, or share personal data.
The extension makes no network requests to any server operated by the developer or by third parties.
No analytics, advertising, or crash-reporting code is included.
The only data stored is your on/off preferences, kept in your browser's extension storage.
2. Data the extension stores

PrivacyShield stores the following in chrome.storage, which stays on your device:

Key	Storage area	Content	Purpose
enabled	local	true or false	General on/off switch
geo	local	true or false	Geolocation protection on/off
rtc	local	true or false	WebRTC protection on/off
tracking	local	true or false	Anti-tracking on/off
applyErrors	session	Short error messages from the last settings change	Shown in the popup if a protection could not be applied
Local storage persists until you change the settings, remove the extension, or clear extension data.
Session storage is cleared when the browser closes.
No browsing history, URLs, IP addresses, or identifiers are written to storage.
3. Data the extension reads at runtime

These values are used only while the popup is open or a setting is changed. They are not stored or transmitted.

Current tab URL. When you open the popup, the URL of the active tab is sent to the extension's background process to check whether the geolocation block applies to that page. The URL is not stored, logged, or sent anywhere. The check is skipped for private windows and for non-web pages (such as chrome:// pages).
Blocked-request count for the current tab. The popup asks Chrome how many requests from the built-in tracker list matched on the active tab. The result is a short-lived, approximate count shown in the popup. The extension does not record which requests were blocked or keep a history.
Current Chrome settings. The extension reads the location permission setting for the current page and the WebRTC IP-handling policy, to show whether each protection is active.
4. Permissions and why they are used
Permission	Use
storage	Saves your on/off preferences and the last settings error.
contentSettings	Sets the location permission to "block" for all sites when geolocation protection is on, and clears it when off.
privacy	Sets the WebRTC IP-handling policy to disable_non_proxied_udp when WebRTC protection is on, and clears it when off.
declarativeNetRequest	Enables the bundled list of 20 tracker-domain blocking rules when anti-tracking is on. The rules are stored in the extension package; no rule is downloaded.
activeTab	Gives the popup access to the URL of the tab you are viewing, to report the geolocation status for that page.
scripting	Used only to remove a script registered by an earlier version of the extension, which is no longer used.
Host permissions http://*/* and https://*/*	Needed so the geolocation status and the tracker rules can apply to web pages. The extension does not read or modify page content.

PrivacyShield does not request tabs, history, cookies, webRequest, identity, or any broader data permission.

5. Network requests
The extension does not send any data to a server.
The tracker rule list (rules.json) and the interface are read from the extension package on your device.
The extension does not load remote code, scripts, or configuration.
6. Data sharing and transfers
PrivacyShield does not transfer data to the developer, to third parties, or to any other recipient.
No data is sold, rented, or used for advertising, creditworthiness, or purposes unrelated to the extension's single function of privacy controls.
7. Effect on the protections themselves
Geolocation, WebRTC, and anti-tracking settings are applied by Chrome. Chrome stores them in your browser profile according to its own policies.
These protections are experimental. They can be partial, may not apply to every page, and may affect some websites and audio/video calls. PrivacyShield does not make you anonymous online.
8. Retention and deletion
To delete all extension data, remove the extension from Chrome. Chrome removes its local storage with it.
Changing a setting to off restores the corresponding Chrome setting to its default.
9. Children's privacy

PrivacyShield is not directed at children under 13 and does not knowingly collect personal information from anyone.

10. Changes to this policy

If the extension's data practices change, this policy will be updated and the "Last updated" date revised.

11. Contact

For questions about this policy, contact: SdwTokens81@gmail.com
