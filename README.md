# RBA Simulator for Splunk

**Download:** [rba_simulator_for_splunk-1.0.0.tgz](https://github.com/zmour/rba_simulator_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Try new risk scores and thresholds on your past risk events, before you change them in Splunk Enterprise Security.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Splunk Enterprise Security (index risk, data model Risk)

## Install

Install it on the search head that runs Enterprise Security. Nothing to set. The Simulator works at once. The Rules page shows after the daily reports: to get it at once, run "RB Collect - Decisions", then "RB Refresh - Rules".

If your risk threshold is not 100, change the macro `rb_threshold`.

## What it changes

Nothing in Enterprise Security. Scenarios go to the KV store of the app, and the form starts in Dry run.

## How it counts

For each object, the sum of the risk of the last 24 hours, hour by hour. One alert for an object and a day when this sum reaches the threshold.

## Limits

- The rule on ATT&CK tactics over 7 days is not simulated.
- Missed incidents need dispositions set by your analysts.

## Third-party content

three.js (MIT), see LICENSES/three.txt

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Rules](.github/screenshots/2_rules.png)

![Scenarios](.github/screenshots/3_scenarios.png)

![Guide](.github/screenshots/4_guide.png)
