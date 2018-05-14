This is the section for DeadCraft Utilities. It will have all of the current updates listed as they are completed.

Note: The configuration file for the plugin contains unused values (ban messages). This will be fixed in a later update.

Current Progress:
- [x] Basic Punishments
- [x] Links
- [ ] Permissions
- [ ] Bungee Staffchat
- [ ] **Completion**

| Command | Usage | Permission |
| ------- | ----- | ---------- |
| ban | `/ban <player>` | `dcsu.punish.ban` |
| chatcolor | `/chatcolor` | `dcsu.chatcolor.gui & dcsu.chatcolor.<color>` |
| clearchat | `/clearchat` | `dcsu.clearchat.use` |
| discord | `/discord` | `dcsu.links.discord` |
| findreport | `/findreport <report id>` | `dcsu.findreport` |
| freezeall | `/freezeall` | `dcsu.freezeall` |
| freeze | `/freeze <player> <reason>` | `dcsu.freeze` |
| mute | `/mute <player>` | `dcsu.punish.mute`|
| mutechat | `/mutechat` | `dcsu.mutechat.use` | 
| report | `/report <player> <reason>` | `dcsu.report & dcsu.report.notify` |
| staffchat | `/staffchat <message>` | `dcsu.staffchat.use & dcsu.staffchat.receive`|
| unban | `/unban <player>` | `dcsu.punish.unban` |
| unfreezeall | `/unfreezeall` | `dcsu.unfreezeall` |
| unfreeze | `/unfreeze <player>` | `dcsu.unfreeze` |
| unmute | `/unmute <player>` | `dcsu.punish.unmute` |
| unmutechat | `/unmutechat` | `dcsu.unmutechat` |

**Bolded** = Unfinished, _Italics_ = Current Priority

Reports:
- Reports are tracked based on IDs (ex. The very first report would be ID 1 and the 50th report would be ID 50 and so on)
Staff are alerted when a player is reported with the reporter, the player being reported, the reason, and the ID
- Reports are run on a timer (Not configurable as of yet) that lasts 1 minute. This means players can make 1 report per minute
- Reports are time stamped so staff know when the report was made
- Players are not notified when they are reported
- FINDREPORT: Reports can be found using /findreport <id>

ClearChat:
- Bypass Permission: dcsu.clearchat.ignore
- Chat is cleared for all non-staff (not configurable)

Freeze:
- Players are allowed to jump while frozen (Will be fixed in the future)
- Players are alerted that they are frozen and by whom
- FREEZEALL: The entire server is frozen. 
- UNFREEZEALL: The entire server is unfrozen
- **Bypass Permission: dcsu.freeze.ignore**

Bans:
- Bans can be temporary or perm 
- Bans are executed using a GUI
- **Bypass Permission: dcsu.ban.ignore**

Mute/Unmute Chat:
- Bypass Permission: dcsu.mutechat.ignore
- All players are muted (not configurable)
- Both mute/unmute show a message to let players know that chat has been muted or unmuted

ChatColor:
- Permission based colors
- Red, Orange, Yellow, Green, Blue, Purple, Darkred, Pink, Lime, Darkblue, Cyan, Aqua, Lightgray, White, Rainbow
