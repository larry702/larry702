## Hi, I'm Larry 👋

I build practical tools for [Home Assistant](https://www.home-assistant.io/), infrastructure monitoring and system reliability. My house is the test lab, and I apply the same habits I learned in IT: test it, document it and plan for when it breaks.

My focus is on building solutions that are maintainable, independently verifiable and recoverable when things go wrong. Where possible, I use existing hardware and freely available software.

<table>
  <tr>
    <td align="center" width="340"><b>AUX-2 Speaker Automation</b></td>
    <td align="center" width="340"><b>Pollen Watch</b></td>
    <td align="center" width="340"><b>Infrastructure Monitoring</b></td>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <a href="https://github.com/larry702/Home-Assistant-AUX2-Audio"><img src="https://github.com/larry702/Home-Assistant-AUX2-Audio/blob/main/images/office_speaker_dashboard.png?raw=true" alt="Home Assistant office speaker dashboard controls" width="160"></a>
    </td>
    <td align="center" valign="middle">
      <a href="https://github.com/larry702/Pollen-Watch"><img src="https://github.com/larry702/Pollen-Watch/blob/main/images/pollen_watch.png?raw=true" alt="Pollen Watch dashboard in Home Assistant" width="260"></a>
    </td>
    <td align="center" valign="middle">
      <a href="https://github.com/larry702/Uptime-Kuma-Infrastructure-Monitoring"><img src="https://github.com/larry702/Uptime-Kuma-Infrastructure-Monitoring/blob/main/images/status_page_operational.png?raw=true" alt="Uptime Kuma status page showing all systems operational" width="260"></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="340"><b>Battery Shopping List</b></td>
    <td align="center" width="340"><b>Floodlight Control</b></td>
    <td align="center" width="340"><b>GitHub Backup</b></td>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <a href="https://github.com/larry702/ha-battery-shopping-list"><img src="https://github.com/larry702/ha-battery-shopping-list/blob/main/images/battery_shopping_list.png?raw=true" alt="Battery shopping list showing what to buy now and soon" width="220"></a>
    </td>
    <td align="center" valign="middle">
      <a href="https://github.com/larry702/centralized_floodlight_control"><img src="https://github.com/larry702/centralized_floodlight_control/blob/main/dashboard/toolshed_floodlight_section.png?raw=true" alt="Tool shed floodlight controls in Home Assistant" width="220"></a>
    </td>
    <td align="center" valign="middle">
      <a href="https://github.com/larry702/GitHub-Backup-with-Gickup"><img src="https://github.com/larry702/GitHub-Backup-with-Gickup/blob/main/images/github_backup_flow.png?raw=true" alt="GitHub repositories backed up daily by Gickup to a Synology NAS" width="220"></a>
    </td>
  </tr>
  <tr>
    <td align="center" width="340"><b>Z-Wave JS UI on Synology</b></td>
    <td align="center" colspan="2"><b>Hub 5 Black Box</b></td>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <a href="https://github.com/larry702/Z-Wave-JS-UI-on-Synology"><img src="https://github.com/larry702/Z-Wave-JS-UI-on-Synology/blob/main/images/zwave_js_ui_synology_architecture.png?raw=true" alt="Z-Wave radio on an AUX-2, served by Z-Wave JS UI in Docker on a Synology NAS" width="220"></a>
    </td>
    <td align="center" valign="middle" colspan="2">
      <a href="https://github.com/larry702/hub5-black-box"><img src="https://github.com/larry702/hub5-black-box/blob/main/images/history-bad-day.png?raw=true" alt="Hub 5 Black Box grid of 14 days of broadband events, with one bad day in red" width="480"></a>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3"><b>Automation Activity Monitor</b></td>
  </tr>
  <tr>
    <td align="center" valign="middle" colspan="3">
      <a href="https://github.com/larry702/ha-automation-activity-monitor"><img src="https://github.com/larry702/ha-automation-activity-monitor/blob/main/docs/images/what-changed.png?raw=true" alt="Automation Activity Monitor showing which automations changed, with the evidence for each" width="480"></a>
    </td>
  </tr>
</table>

### 🏠 Home Assistant

| Project | What it does | Documentation |
|---|---|---|
| **[AUX-2 Speaker Automation](https://github.com/larry702/Home-Assistant-AUX2-Audio)** | Plays clock chimes and doorbell sounds through ordinary powered desktop speakers, controlled from one dashboard. | [User guide (PDF)](https://github.com/larry702/Home-Assistant-AUX2-Audio/blob/main/documentation/Home_Assistant_AUX2_User_Manual_P04.pdf) |
| **[Pollen Watch](https://github.com/larry702/Pollen-Watch)** | Turns raw pollen data into a colour-coded dashboard, with separate thresholds for tree, grass and weed pollen. | [Project README](https://github.com/larry702/Pollen-Watch#readme) |
| **[Battery Shopping List](https://github.com/larry702/ha-battery-shopping-list)** | Shows which batteries to buy, and how many, when levels fall below a threshold I choose. | [Project README](https://github.com/larry702/ha-battery-shopping-list#readme) |
| **[Centralized Floodlight Control](https://github.com/larry702/centralized_floodlight_control)** | Runs my toolshed floodlights from one controller, so automations don't fight each other or switch the lights off too early. | [Project README](https://github.com/larry702/centralized_floodlight_control#readme) |
| **[Automation Activity Monitor](https://github.com/larry702/ha-automation-activity-monitor)** | Shows which automations have changed how often they run, with the evidence behind each change, so I know which ones to look into. | [Project README](https://github.com/larry702/ha-automation-activity-monitor#readme) |
| **[Z-Wave JS UI on Synology](https://github.com/larry702/Z-Wave-JS-UI-on-Synology)** | Runs an extra Z-Wave network for Home Assistant from a Synology NAS, to reach sensors the house walls block, with nightly verified backups and a restore I have tested. | [README](https://github.com/larry702/Z-Wave-JS-UI-on-Synology#readme) and [user guide](https://github.com/larry702/Z-Wave-JS-UI-on-Synology/blob/main/documentation/Z-Wave_JS_UI_Backup_User_Guide.md) |

### 🛡️ Monitoring, backup and privacy

| Project | What it does | Documentation |
|---|---|---|
| **[Uptime Kuma Infrastructure Monitoring](https://github.com/larry702/Uptime-Kuma-Infrastructure-Monitoring)** | Watches Home Assistant and other services independently, with automatic failure and recovery notifications. | [README and technical manual](https://github.com/larry702/Uptime-Kuma-Infrastructure-Monitoring#readme) |
| **[Hub 5 Black Box](https://github.com/larry702/hub5-black-box)** | Keeps a permanent copy of the Virgin Media Hub 5's event log in Home Assistant, with a 14-day grid that shows the good and bad days. Unofficial hobby project. | [Project README](https://github.com/larry702/hub5-black-box#readme) |
| **[GitHub Backup with Gickup](https://github.com/larry702/GitHub-Backup-with-Gickup)** | Backs up GitHub repositories every day to a Synology NAS using Docker, with tested recovery. | [Installation guide (PDF)](https://github.com/larry702/GitHub-Backup-with-Gickup/blob/main/documentation/Gickup_Installation_User_Guide_P01.pdf) |
| **[Pre-Publication Privacy Audit](https://github.com/larry702/GitHub-Pre-Publication-Privacy-Audit-Procedure)** | Checks a repository and its commit history for private information before it goes public. | [Audit procedure](https://github.com/larry702/GitHub-Pre-Publication-Privacy-Audit-Procedure/blob/main/documentation/GitHub_Pre_Publication_Privacy_Audit_Procedure.md) |

### 📚 Homelab Notes

Short write-ups about problems I've investigated on my home network, including the tests, the fixes and the wrong turns.

| Date | Latest write-ups | What happened |
|---|---|---|
| 2026-12-23 | [Automating Z-Wave controller backups without relying on the internal scheduler](https://github.com/larry702/homelab-notes/blob/main/lessons-learned/zwave-js-ui-automated-nvm-backup.md) | A missing scheduled NVM backup led to a centrally managed and independently verified backup process. |
| 2026-12-22 | [The hourly CPU bursts on my Omada switches weren't hourly](https://github.com/larry702/homelab-notes/blob/main/lessons-learned/omada-snmp-cpu-spikes.md) | SNMP polling spiked the CPU every minute, and the graph made it look like once an hour. |

[See all write-ups](https://github.com/larry702/homelab-notes#readme)

### Get in touch

Feedback, suggestions and contributions are welcome. Please open an issue on the relevant project.
