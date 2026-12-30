---
description: "Release notes of all 1Vision365 apps for Microsoft Dynamics 365 Business Central."
---

# Release notes

What is new in the 1Vision365 apps, newest release first. All apps share the release number. An app that is not mentioned under a release did not change.

For the full details per app, open the release notes of that app:
[IoT Link](apps/iot-link/release-notes.md) ·
[IoT-2-PrintVis Connector](apps/iot2printvis-connector/release-notes.md) ·
[Adapter - ifm moneo](apps/iot2printvis-adapter-ifm-moneo/release-notes.md) ·
[Adapter - Moxa](apps/iot2printvis-adapter-moxa/release-notes.md)

<!-- agent:begin release-overview -->

## 28.5.519 — 30 December 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): idle time registration and the automatic switch to production now use the status of the device's counter channel, so a stale status record on another channel no longer starts idle time that never closes; a device without a linked cost center no longer picks up the settings of another machine.

## 28.5.509 — 28 December 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): users with delete permission can now delete idle time registrations (including their comment text) after a confirmation, processed ones only in debug mode; **Extra Used Qty.** on a waste entry now follows the conversion factor.

## 28.5.501 — 14 December 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): new **No Idle Time** setting on the Shop Floor Metro/App X-Ref, so no idle time is registered while an operation with that unit of measure runs, for example Cleanline.

## 28.5.497 — 20 November 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): you can now set an **Idle Time Unit of Measure** on the cost center so idle time lines are posted under that unit instead of the unit of the operation.

## 28.5.492 — 18 November 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): when an idle time registration splits a production entry into several segments, each segment's machine counter range now reflects only its own share instead of repeating the full range or showing 0/0.

## 28.5.485 — 16 November 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): the current speed on the electronic job ticket is now averaged over a configurable window so it no longer jumps between readings; an out-of-order counter message no longer disturbs the speed or the stopped state.

## 28.5.475 — 12 November 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): idle time is no longer registered while a makeready operation is running on the cost center.

## 28.5.471 — 9 November 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): a very short production segment between two downtimes no longer loses its quantity.

## 28.5.380 — 5 November 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): the PrintVis Job Costing Worksheet now shows the reason code, section and idle type with their descriptions on each line before posting. Fixed an incorrect idle time split on the shop floor journal, the operator's clock time on the stopped setup entry after an automatic switch to production, and the green **active** bar not following the running unit after that switch.

## 28.5.302 — 30 October 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): idle segments posted to the shop floor journal no longer lose their idle type, reason code and section code, and the setup time active during an automatic switch to production is kept and correctly stopped instead of deleted.

## 28.5.299 — 28 October 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): the **Complete entries now** notification action now always opens the idle time registration(s) that caused it, and the automatic switch to production now really waits for the **Speed Duration Threshold (sec)**.

## 28.5.294 — 27 October 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): idle time segmentation now also applies to shop floor entries moved to the approval journal, a job-scoping fix for idle time reasons, **Production Started** no longer resets when a paused entry resumes, and corrected UTC start times on automatic-switch-to-production entries.

## 28.5.285 — 27 October 2026

IoT Link's improved Setup Wizard with dynamic routing, automatic CIM linking for the Moxa and ifm moneo adapters, and a directly editable idle time comment.

- **IoT Link** ([details](apps/iot-link/release-notes.md)): a new, improved **IoT Setup Wizard** with dynamic routing, support for multiple Business Central environments per customer, a provisioning log and resumable provisioning.
- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): new **Auto-Create CIM Controller/Device** setup switch and a manual **Create/Link CIM Controller & Device** action. The Idle Time Registration **Comment** field can now be typed directly.
- **Adapter - ifm moneo** ([details](apps/iot2printvis-adapter-ifm-moneo/release-notes.md)): a new **Moneo Match Field** setting and support for automatic CIM linking.
- **Adapter - Moxa** ([details](apps/iot2printvis-adapter-moxa/release-notes.md)): support for automatic CIM linking and its own adapter-supplied routing match field.

## 28.5.264 — 17 October 2026

Quantity registration per operation type, license counting per physical device and clearer captions and tooltips.

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): new **IoT Quantity Registration** with a mode per unit of measure, extra work code or work code button. The license is counted per physical IoT device. New action to copy the IoT Device Type and Controller Adapter setting to all selected devices. Clearer tooltips, a better notification for unaccounted idle time and fixes for idle time registration.
- **Adapter - ifm moneo** ([details](apps/iot2printvis-adapter-ifm-moneo/release-notes.md)): corrected title of the adapter setup page.
- **IoT Link** ([details](apps/iot-link/release-notes.md)): removed a leftover debug message during license validation.

## 28.3.240 — 26 August 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): new **Description** field on the IoT PV Controller. Workaround for automatic CIM approval that bypassed Shop Floor Posting.
- **IoT Link** ([details](apps/iot-link/release-notes.md)): fixed a runtime error in Assisted Setup with a long translated short title.

## 28.3.231 — 4 August 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): the upgrade sets Counter Channel 2, 3 and 4 to -1 on existing CIM devices.
- **IoT Link** ([details](apps/iot-link/release-notes.md)): heartbeat scheduling no longer breaks an app upgrade when scheduling tasks is not permitted.

## 28.3.200 — 23 June 2026

Double lane production: a CIM device can have multiple counter channels.

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)), **Adapter - ifm moneo** ([details](apps/iot2printvis-adapter-ifm-moneo/release-notes.md)) and **Adapter - Moxa** ([details](apps/iot2printvis-adapter-moxa/release-notes.md)) support the multiple counter channels.

## 28.3.188 — 14 June 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): filtered lookups for the idle time registration fields.

## 28.3.184 — 13 June 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): a guard for a plan unit that is not initialized.

## 28.3.181 — 5 June 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): reworked filters and field names of the idle time registration.

## 28.3.179 — 2 June 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): idle type reasons have a description field.

## 28.3.175 — 29 May 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): choose per counter whether it is used for production or consumption.

## 28.2.165 — 25 May 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): section code support for idle time management, an additional requirement for the automatic switch to production, and improved permission checks and unit conversion in the shop floor logic.

## 28.2.138 — 16 May 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): fixes for missing information on the idle time registration, the setup time that kept running after the automatic switch to production, and an archived job that could not be changed after entering comments.
- **IoT Link** ([details](apps/iot-link/release-notes.md)): fixed a problem when modifying records in debug mode.

## 28.1.0 — 29 April 2026

- **IoT-2-PrintVis Connector** ([details](apps/iot2printvis-connector/release-notes.md)): enhanced idle time registration with mandatory classification and reason codes, and an automatic switch to production based on the machine speed.

## 28.0.0 — 23 April 2026

All apps are updated for Business Central version 28.

- **IoT Link** ([details](apps/iot-link/release-notes.md)): also fixes an issue with the retention policy.

<!-- agent:end release-overview -->
