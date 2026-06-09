---
description: The single admin command, and the permission nodes that gate each job.
---

# Commands & permissions

Work Orders is built to run **without commands** — players assign jobs by crafting and handing over Work Order items. The one command is for admins.

## Command

| Command                | Aliases | Description                                          |
| ---------------------- | ------- | ---------------------------------------------------- |
| `/workorders <reload \| status \| spike>` | `/wo` | Reload the config, show plugin status, or probe native AI goals. |

* `reload` — reload `config.yml` without a restart.
* `status` — show managed-golem counts and plugin health.
* `spike` — diagnostic probe of the native copper-golem AI goals.

## Permissions

| Node                        | Default | Grants                                          |
| --------------------------- | ------- | ----------------------------------------------- |
| `workorders.admin`          | op      | Manage Work Orders; bypass ownership and job gating. |
| `workorders.job.courier`    | true    | Assign the Courier job.                          |
| `workorders.job.stoker`     | true    | Assign the Stoker job.                           |
| `workorders.job.restocker`  | true    | Assign the Restocker job.                        |
| `workorders.job.janitor`    | true    | Assign the Janitor job.                          |
| `workorders.job.sorter`     | true    | Assign the Sorter job.                           |
| `workorders.job.farmhand`   | true    | Assign the Farmhand job.                         |

{% hint style="info" %}
Per-job permissions let you gate specific jobs behind a rank or region. Job gating is enforced only when `gating.require-permission` is on — see [Configuration](configuration.md).
{% endhint %}

---

_Work Orders is built by [**Machina**](https://wearemachina.com) — custom Minecraft plugins and more at [wearemachina.com](https://wearemachina.com)._
