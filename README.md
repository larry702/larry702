## Hi, I'm Larry 👋

I build practical tools for [Home Assistant](https://www.home-assistant.io/), infrastructure monitoring and system reliability. My house is the test lab, and I apply the same habits I learned in IT: test it, document it and plan for when it breaks.

### What you'll find here

- Home Assistant projects and automations
- Smart home hardware integration and audio automation
- Infrastructure monitoring, backup and recovery solutions
- Tested configurations you can reuse
- Technical documentation
- Practical engineering procedures
- Lessons learned, including what didn't work

### Featured projects

#### [Home Assistant Connect AUX-2 — Speaker Integration and Audio Automation](https://github.com/larry702/Home-Assistant-AUX2-Audio)

How can you connect ordinary powered desktop speakers to Home Assistant and use them to play sounds automatically throughout your home?

This project demonstrates how to connect Creative Pebble V3 speakers to a Home Assistant Connect AUX-2 using a standard 3.5 mm stereo audio cable, with Music Assistant providing audio playback.

The AUX-2 receives network connectivity and power through a Power over Ethernet (PoE) switch, while the speakers use a separate USB power supply.

<img src="https://github.com/larry702/Home-Assistant-AUX2-Audio/blob/main/images/aux2_hardware_connections.png?raw=true" alt="Home Assistant Connect AUX-2 speaker connections" width="500">

The project demonstrates two practical applications: traditional hourly and half-hourly clock chimes and audible doorbell notifications.

A dedicated Home Assistant dashboard provides independent controls for each application, shared operating hours, adjustable volume, manual audio testing and a master switch for immediate silence.

<img src="https://github.com/larry702/Home-Assistant-AUX2-Audio/blob/main/images/office_speaker_dashboard.png?raw=true" alt="Home Assistant office speaker dashboard controls" width="350">

The repository includes:

- Hardware connection and system architecture diagrams
- Home Assistant Connect AUX-2 and Music Assistant configuration guidance
- Local audio file organisation and playback examples
- Reusable Home Assistant YAML configurations
- Independent clock and doorbell controls
- Doorbell playback priority over clock chimes
- A reusable speaker dashboard
- An 18-page illustrated Installation and User Guide

The design provides a foundation for future applications, including spoken announcements, household reminders and additional speakers in other rooms.

[Read the illustrated Installation and User Guide (PDF)](https://github.com/larry702/Home-Assistant-AUX2-Audio/blob/main/documentation/Home_Assistant_AUX2_User_Manual_P04.pdf)

---

#### [Pollen Watch — Environmental Pollen and Allergy Monitoring](https://github.com/larry702/Pollen-Watch)

How can Home Assistant turn raw pollen data into meaningful information that helps household members plan their outdoor activities?

Pollen Watch combines pollen data from Kleenex Pollen Radar with local temperature readings to provide a dynamic, colour-coded Home Assistant dashboard.

A significant part of the development involved researching National Allergy Bureau (NAB) pollen classification thresholds. Rather than applying a single numerical scale, the project uses category-specific thresholds for tree, grass and weed pollen.

<img src="https://github.com/larry702/Pollen-Watch/blob/main/images/pollen_watch.png?raw=true" alt="Pollen Watch — Home Assistant pollen monitoring dashboard" width="400">

The dashboard dynamically displays the dominant pollen category and distinguishes between low pollen levels, no detected pollen and potential winter dormancy.

The repository includes:

- Research-based NAB-style pollen classification thresholds
- A reusable Home Assistant YAML package
- A dynamic Lovelace dashboard card
- Temperature-based winter dormancy logic
- Individual pollen sensor availability checking
- Historical CSV data logging
- Documented engineering decisions and development history

The project demonstrates how environmental data can be transformed into practical household information through research, data interpretation and thoughtful dashboard design.

[Explore Pollen Watch — Project Documentation](https://github.com/larry702/Pollen-Watch#readme)

---

#### [Uptime Kuma — Independent Infrastructure Monitoring](https://github.com/larry702/Uptime-Kuma-Infrastructure-Monitoring)

Home Assistant monitors my smart home. But what monitors Home Assistant when Home Assistant itself stops working?

This project provides independent infrastructure monitoring, including service availability checks, database monitoring, scheduled heartbeat verification and automatic failure and recovery notifications.

<table>
  <tr>
    <td align="center"><b>All Systems Operational</b></td>
    <td align="center"><b>Partial Degradation</b></td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/larry702/Uptime-Kuma-Infrastructure-Monitoring/blob/main/images/status_page_operational.png?raw=true" alt="Uptime Kuma operational status" width="400">
    </td>
    <td>
      <img src="https://github.com/larry702/Uptime-Kuma-Infrastructure-Monitoring/blob/main/images/status_page_degraded.png?raw=true" alt="Uptime Kuma degraded status" width="400">
    </td>
  </tr>
</table>

The repository includes:

- Independent infrastructure monitoring architecture
- Reusable Home Assistant YAML configurations
- Custom colour-coded status page CSS
- A 31-page illustrated technical manual
- A detailed engineering record, including testing and lessons learned

---

#### [Homelab Notes — Lessons Learned](https://github.com/larry702/homelab-notes)

What do you do when your monitoring shows a problem that isn't quite real?

This is a growing collection of short write-ups about problems I've investigated on my home network, including the wrong turns.

The first one began with Grafana showing my network switches hitting nearly 90% CPU about once an hour. The cause turned out to be the monitoring itself: SNMP polling was spiking the CPU every minute, and the graph made it look hourly. Slowing the polling down cut the average CPU on the switch I measured from about 17% to 9%.

<img src="https://github.com/larry702/homelab-notes/blob/main/lessons-learned/snmp-on-off-on.png?raw=true" alt="Switch CPU usage with SNMP polling on, off and on again" width="600">

The write-up includes:

- The tests that identified the cause, with measured results
- Why the graph showed a pattern that wasn't there
- The fix, and what else had to change because of it
- Ideas that turned out to be wrong
- Lessons for anyone using Prometheus, SNMP and Grafana

[Read the write-up](https://github.com/larry702/homelab-notes/blob/main/lessons-learned/omada-snmp-cpu-spikes.md)

---

#### [GitHub Backup with Gickup — Repository Backup and Recovery](https://github.com/larry702/GitHub-Backup-with-Gickup)

What happens to your GitHub projects if you lose access to your account or accidentally delete a repository?

This project demonstrates how to maintain local backups of GitHub repositories using Gickup, Docker and a Synology NAS, without requiring an additional paid backup service.

Automated daily backups, controlled retention, non-destructive recovery and Uptime Kuma monitoring provide a practical approach to protecting your work.

<img src="https://github.com/larry702/GitHub-Backup-with-Gickup/blob/main/images/uptime_kuma_status_page.png?raw=true" alt="Uptime Kuma status page including GitHub repository backup monitoring" width="600">

The repository includes:

- Automated GitHub repository backups
- Docker Compose and Gickup configurations
- Reusable backup and recovery scripts
- Uptime Kuma heartbeat monitoring
- A 24-page illustrated Installation and User Guide
- A detailed engineering record, including commissioning tests, design decisions and known limitations

[Read the illustrated Installation and User Guide (PDF)](https://github.com/larry702/GitHub-Backup-with-Gickup/blob/main/documentation/Gickup_Installation_User_Guide_P01.pdf)

---

#### [GitHub Pre-Publication Privacy Audit Procedure](https://github.com/larry702/GitHub-Pre-Publication-Privacy-Audit-Procedure)

Before making a GitHub repository public, how can you establish reasonable confidence that it does not contain information you intended to keep private?

This project documents a real engineering investigation, including an unsuccessful initial approach, successful reuse of existing software, practical privacy checks and the investigation of unexpected results.

Rather than introducing additional software or paid services, the investigation reused the existing Gickup backup infrastructure to examine repository integrity, commit history and potential privacy concerns.

The repository includes:

- A reusable pre-publication privacy audit procedure
- Repository integrity and historical privacy checks
- Original commands and recorded results
- Publication acceptance criteria and known limitations
- Practical engineering decisions and lessons learned

The project emphasises practical experience, resourcefulness, persistence and experimentation. Technical knowledge provides a foundation, but it is through applying that knowledge, investigating failures and testing assumptions that engineering experience develops.

[Read the privacy audit procedure](https://github.com/larry702/GitHub-Pre-Publication-Privacy-Audit-Procedure/blob/main/documentation/GitHub_Pre_Publication_Privacy_Audit_Procedure.md)

---

#### [Centralized Floodlight Control](https://github.com/larry702/centralized_floodlight_control)

One Home Assistant controller for my toolshed floodlights, so automations don't fight each other or switch the lights off too early.

<img src="https://github.com/larry702/centralized_floodlight_control/blob/main/dashboard/toolshed_floodlight_section.png?raw=true" alt="Toolshed floodlight dashboard" width="400">

### Get in touch

Feedback, suggestions and contributions are welcome. Please open an issue on the relevant project.
