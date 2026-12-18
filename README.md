## Hi, I'm Larry 👋

I build practical tools for [Home Assistant](https://www.home-assistant.io/), infrastructure monitoring and system reliability. My house is the test lab, and I apply the same habits I learned in IT: test it, document it and plan for when it breaks.

### What you'll find here

- Home Assistant projects and automations
- Infrastructure monitoring, backup and recovery solutions
- Tested configurations you can reuse
- Technical documentation
- Lessons learned, including what didn't work

### Featured projects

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

#### [Centralized Floodlight Control](https://github.com/larry702/centralized_floodlight_control)

One Home Assistant controller for my toolshed floodlights, so automations don't fight each other or switch the lights off too early.

<img src="https://github.com/larry702/centralized_floodlight_control/blob/main/dashboard/toolshed_floodlight_section.png?raw=true" alt="Toolshed floodlight dashboard" width="400">

### Get in touch

Feedback, suggestions and contributions are welcome. Please open an issue on the relevant project.
