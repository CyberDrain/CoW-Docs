# FAQ

## What PSA platforms are supported?

COW currently supports the following platforms for device synchronization:

* **HaloPSA**
* **ConnectWise Manage**
* **Autotask**

You can also import devices via **CSV upload** if your PSA is not supported.

## How is access controlled?

* Access is scoped by **email domain**.
* The **first person** from a domain to sign up becomes the **org owner**.
* Additional users can be added automatically (via domain match) or manually invited.
* Only approved users can access organisation data.

## What device data is synced?

COW pulls device information from your PSA or CSV source.\
The level of detail varies by manufacturer, but typically includes:

* Serial number
* Purchase or manufacture date
* Model information
* Warranty status
* Service entitlements (if available)

If manufacturer data is incomplete, the device is still tracked but marked with limited metadata.

## Can I import devices in bulk?

Yes. Both PSA-connected and CSV-loaded environments support:

* Bulk imports
* Duplicate detection and de-duplication
* Device removal (if needed)

Note: Devices already synced will not be re-imported unless modified.

## What happens during syncing?

* Only **one sync** runs at a time.
* If a new sync is triggered while one is already running, it will be **queued** and executed afterward.
* This avoids unnecessary load and helps preserve data integrity.

## Does COW sync automatically?

Yes. COW syncs every enabled integration on its own, about once every 24 hours. An automatic sync runs the same steps as **Sync Devices**: it reads your devices from the integration, looks up their warranties, and writes the results back to your PSA when write-back is on.

* A newly saved integration starts its first sync within a few minutes.
* The 24 hours count from when the last sync finished, not when it started. If your first sync finished today, the next one starts about 24 hours after it finished.
* The schedule is the same on every tier and cannot be changed. To sync sooner, click **Sync Devices** on the [devices](../using-cow/navigation/devices/ "mention") page, or **Sync** on the [sync.md](../using-cow/navigation/integrations/sync.md "mention") page.
* An integration with **Enable Integration** off is not synced automatically.

### When a sync fails

COW tries again 2 hours after the first failure, then 4 hours after the second. After three failed syncs in a row, the integration shows **Disabled** on the [sync.md](../using-cow/navigation/integrations/sync.md "mention") page and stops syncing automatically. Fix the cause shown in the **Sync Logs** table, then start a sync yourself. Automatic syncs resume once a sync completes.

A sync that stays on one stage for more than an hour is stopped and counts as a failure, with a status such as `Failed - Timed out at Warranty Lookup`. This can happen on the first sync of a large number of devices.

## How often are warranties checked again?

A sync looks up warranties for new devices and devices that have never had a lookup, and for devices whose record in COW has not changed for 30 days. A device that already has warranty data is checked again about once a month, not on every sync.

To check a single device straight away, select **Get Warranty** on its row in the **Devices** table.

## Are lookups rate-limited?

Yes. Lookups are subject to throttling to prevent overuse of vendor APIs and ensure reliable responses.\
This helps ensure fairness and availability across all users.

## What manufacturers are supported?

Warranty data is currently available for:

* **Dell**
* **HP**
* **Lenovo**
* **Microsoft Surface**
* **Toshiba**
* **Apple** (devices manufactured before 2022)

Additional manufacturers may be added over time.

## What can I do with the synced data?

Inside the app, you can:

* View all devices and their warranty status
* Export device data (CSV)
* Filter by key attributes (manufacturer, expiry, client, etc.)
* View sync status cards showing:
  * Total devices found
  * Devices pending sync
  * Sync failures or incomplete records
  * Devices with updated warranty data

## Is there a device limit?

Yes.

* **Free Tier**: up to **250 concurrently tracked devices**
* **Pro Tier**: up to **50,000 devices** for **$69/month**
* A **lifetime grace buffer** of up to 400 devices is available for short-term overages.
* If you require more than 50,000 devices, **enterprise options are available**.

## What’s included in the pricing?

* **Free**: 0–250 tracked devices
* **Pro**: $69/month for up to 50,000 tracked devices
* **Enterprise / White-label / Vendor**: Contact us for custom pricing

All subscriptions are **month-to-month**, and you may cancel at any time.
