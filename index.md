---
title: Decklark Privacy Policy
---

# Decklark Privacy Policy

Updated December 19, 2026 · Windows edition · Published by Deepak Kumar

## Offline play and local files

Decklark stores your settings and saved game information on your Windows device. This can include your chosen display name, appearance and sound preferences, locally saved deal reviews, daily challenges, achievements, level, streaks and match history. Portraits and table images you choose are used on your device and are not sent to other players. Offline moves stay on your device. If you host an online table while playing offline, the waiting room stays connected until you leave it or close Decklark.

## Online tables

Online play is optional. No Decklark account is required. If you connect using an invitation or a lobby address, the selected host receives your display name, room membership, and game actions to operate the table. Other participants can see your display name and public game actions. If the room is listed, people browsing that lobby may see the participant names. You can use a nickname, choose an unlisted room when hosting, or stay offline.

### Quick play and private internet tables

In versions with internet matching, Quick play connects to a relay operated by the publisher using Cloudflare Workers. The relay matches you with an open table for your game or creates one hosted by your device. Private tables are excluded from public matching. Anyone with your room code or invitation may be able to join. Share these only with intended players.

Cloudflare processes connection information including your IP address and routes traffic between players and the player hosting the game. The service handles game identifiers, room codes, availability, connection identifiers and messages including names, moves, hands and seat recovery data. Each connection to the relay is encrypted in transit. The host runs the game and has access to its full state. Use a nickname and avoid sharing sensitive information.

The relay uses temporary connection state to match players and deliver messages. Its application code does not maintain a database of player profiles or game history. Cloudflare may process network and diagnostic logs under the [Cloudflare Privacy Policy](https://www.cloudflare.com/privacypolicy/). For questions about data handled by the publisher, use the support address below.

### Nearby and direct connections

Nearby sends a local network discovery message containing the game identifier and a random request identifier. Devices on that network can see this message and the sender’s local IP address. Hosts with a matching open listed table can respond. Private tables do not advertise through Nearby. Direct Wi-Fi play does not use the Cloudflare relay. Local connections using ws are unencrypted. Use a trusted network.

### IP addresses and network logs

When you connect to an online lobby, your network sends a source IP address to the lobby host or its network provider. They use connection information to route traffic and keep the session working. For a LAN table, this can be a local network IP address. For an internet table, it can be a public-facing IP address. A room invitation can contain the host's network address. Share it only with the people you want to invite.

The standard Decklark lobby keeps active room state in memory. A host can enable match archives, and the host or its network provider may retain connection logs, including IP addresses. To avoid gameplay network connections, leave any waiting room or online game and play offline. For questions about access, retention or deletion of records held by a lobby, contact its operator.

## Reconnecting and managing your data

If you turn on **Remember my seat on this device**, Decklark saves a reconnect credential on your device so you can return to the table. You can turn the option off in the online screen. You can also change your display name and stop sending game data to a lobby by leaving online play. To remove local settings and saved data, close Decklark and remove its local application data through Windows or from its application data folder. Removing it may erase your settings and game history.

## Microsoft Store, this website, and support

Microsoft handles Store accounts, downloads, and updates under the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement). This policy page is hosted by GitHub Pages, which may process standard connection information to serve it under the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

If you email support, the publisher uses the information you provide to respond and investigate the issue. You can use that address to ask about, correct, or request deletion of information you provided to the publisher. Avoid sending passwords, reconnect credentials, or unredacted game logs.

For privacy questions or support, contact [Decklark support](mailto:its.deepak.kumar@outlook.com). Updates to this policy will be posted on this page.

---

[Try the free Decklark card challenge](./challenge/) · [Decklark on Microsoft Store](https://apps.microsoft.com/detail/9P0HDDTV6QX8?cid=dlsite)
