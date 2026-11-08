# 🛡️ unifi-blocklist - Clean Browsing for Every Device

[![Download unifi-blocklist](https://img.shields.io/badge/Download-unifi--blocklist-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ammar9342/unifi-blocklist/releases)

[![Get the latest release](https://img.shields.io/badge/Get%20the%20latest-release-8957e5?style=for-the-badge&logo=ubiquiti&logoColor=white)](https://github.com/ammar9342/unifi-blocklist/releases)

unifi-blocklist is a free add-on for UniFi gateways such as the UCG, UDM and UDR. It brings well-known open-source blocklists — HaGeZi and others — straight into the content filter that already lives inside your UniFi device. In plain terms: it fills the CyberSecure Enhanced categories, replaces the built-in Ad Block list with something bigger and better maintained, and shows a friendly block page that tells you *why* a site was blocked instead of leaving you guessing.

No subscription. No separate DNS service. No account to create. You download it, you point your UniFi gateway at it, and your whole home network — phones, tablets, laptops, TVs, game consoles — starts filtering ads, trackers, malware hosts and adult content at the network level.

## 📥 Download and Setup

Everything starts on the releases page:

**Visit this link to download the application:** https://github.com/ammar9342/unifi-blocklist/releases

That page is the single, official place to get unifi-blocklist. Open it in your browser on your Windows PC, choose the newest release at the top of the list, and download the file offered there. Use the assets attached to the latest release rather than older ones, because list formats and category names are updated over time.

[![Download now](https://img.shields.io/badge/Download%20now-releases-1f6feb?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ammar9342/unifi-blocklist/releases)

Once you have the file on your machine, keep it somewhere easy to find — your Downloads folder is fine. You will use it together with the admin pages of your UniFi gateway, which you already open in a browser.

## ✨ What This Package Actually Does

- **Fills the CyberSecure Enhanced categories.** UniFi ships with a content-filtering engine, but several of its stronger categories sit empty or rely on lists you cannot see or adjust. This project populates them with public, community-maintained data.
- **Replaces the built-in Ad Block list.** The stock ad-blocking list inside UniFi is small and updated slowly. unifi-blocklist swaps it for HaGeZi's lists, which are among the most complete and actively maintained DNS blocklists available.
- **Adds a block page that explains itself.** When something is blocked, the page tells you which category triggered the block and which list it came from. No more "the internet is broken" phone calls from family members.
- **Works across the whole network.** Because filtering happens at the gateway, every device benefits automatically. Nothing needs to be installed on individual phones, tablets or smart TVs.
- **Stays free and open.** All underlying data comes from open-source blocklist projects. There is no paid tier, no telemetry and no vendor lock-in.

## 🎯 Who This Is For

You do not need to be a network engineer to use this. It is built for people who own a UniFi gateway at home or in a small office and want:

- Fewer ads and trackers on every device, including ones that cannot run an ad blocker.
- Basic malware and phishing host protection for family members who click links they shouldn't.
- Parental controls that actually cover modern sites, not just a short built-in list.
- A clear reason shown on screen when something is blocked, so nobody assumes the Wi-Fi is broken.

## 🧩 Categories You Get

The categories map onto UniFi's own content-filter groups, so the interface you already know stays the same — only the data behind it improves.

- **Ads and trackers** — banner ads, analytics endpoints, telemetry hosts.
- **Malware and phishing** — known bad domains, scam pages and credential-harvesting sites.
- **Adult content** — filtered through HaGeZi's family-oriented lists.
- **Gambling and dating** — optional categories that can be switched on per network.
- **Social media and distraction** — useful for scheduled "homework hours" on kids' devices.
- **Fake shops and scam stores** — newly registered domains that imitate real retailers.

Each category can be turned on or off from the UniFi controller, so you can be strict for the kids' VLAN and relaxed for your own devices.

## 🚀 Getting Started

1. **Open the releases page.** Visit https://github.com/ammar9342/unifi-blocklist/releases and download the newest release file to your Windows computer.
2. **Find the file.** Open File Explorer and go to your Downloads folder. If the file arrives compressed, right-click it and choose Extract All before continuing.
3. **Sign in to your gateway.** In your browser, open your UniFi controller — the same page you use to manage your network — and sign in with your admin account.
4. **Open the content filter settings.** Go to your gateway's settings, then the content filtering or CyberSecure section where categories and blocklists are listed.
5. **Apply the lists.** Follow the release notes included with your download to add the provided lists into the matching categories and replace the default Ad Block entry.
6. **Save and wait a moment.** Changes take effect quickly, but give devices a minute or two to refresh their DNS lookups.
7. **Test it.** Open a known ad-heavy page on any device. You should see the block page with a short explanation of the category that stopped it.

If a step does not match what you see on screen, check the release notes for your specific gateway model — UniFi occasionally renames menu items between firmware versions.

## 🛠️ How It Works, Without the Jargon

Every device on your network asks your gateway "where is this website?" before it loads anything. That question is a DNS lookup. unifi-blocklist supplies large, curated lists of domain names that should not be answered — ad servers, tracking endpoints, malware hosts, adult sites.

When a device asks for one of those names, your gateway declines and shows a block page instead. Nothing is installed on the device itself, there is no app to keep updated on each phone, and unencrypted traffic never leaves your home for a third-party filtering company.

## ❓ Common Questions

**Do I need a subscription?** No. Everything here is free and built on open-source lists.

**Will this slow down my internet?** No. DNS answers happen in milliseconds on hardware you already own.

**Can I undo it?** Yes. The lists live in the same content-filtering screen you used to add them, so removing them restores the previous behaviour.

**Does it work on every UniFi model?** It is designed for gateways that expose UniFi's content filter, including the UCG, UDM and UDR families. Check the release notes for model-specific details.

**Why was a legitimate site blocked?** Shared hosting and false positives happen in every blocklist. Add the domain to your allow list in the controller, and consider reporting it upstream so the list maintainers can fix it.

**How often are lists updated?** Every time the upstream projects publish changes, which is typically daily for the larger lists. Re-downloading the newest release picks up the latest data.

## ✅ What You Need

- A UniFi gateway with content filtering available in its settings.
- A Windows computer with a modern browser for downloading and managing files.
- Admin access to your UniFi controller.
- About fifteen minutes for the first setup.

## 🤝 Contributing and Feedback

Found a site that should not be blocked, or a category that needs a nudge? Open an issue on the repository with the domain name and the category involved. Suggestions for additional open-source lists that fit UniFi's format are welcome too.

## 📄 License and Credits

unifi-blocklist is distributed freely. Blocklist data is provided by HaGeZi and other open-source filtering projects, each under its own license. Credit belongs to those maintainers — this project simply packages their work into a format UniFi's own content filter can use.

Keywords: adblock, blocklist, content-filtering, coredns, cybersecure, dns, dns-blocklist, hagezi, homelab, malware-protection, parental-controls, privacy, ubiquiti, ucg-ultra, udm-pro, unifi, unifi-os