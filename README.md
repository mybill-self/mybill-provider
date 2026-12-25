# Infrastructure Provider (OVHcloud, Hetzner, Contabo…) for MyBill

Infrastructure Provider (OVHcloud, Hetzner, Contabo…) server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages and report usage, automatically.

This is the official Infrastructure Provider (OVHcloud, Hetzner, Contabo…) server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Report disk and bandwidth usage

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Infrastructure Provider (OVHcloud, Hetzner, Contabo…)** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Infrastructure Provider (OVHcloud, Hetzner, Contabo…) credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| Provider | select | Yes |
| HostingOxygen: product ID | text | No |
| HostingOxygen: billing cycle | select | No |
| HostingOxygen: custom fields | text | No |
| HostingOxygen: configurable options | text | No |
| MetroVPS: package | text | No |
| MetroVPS: default operating system | text | No |

- **Provider** — When an order is paid, assign one of this provider's servers to the service on the service page. Nothing is bought at the provider automatically unless the launch settings below are filled in.
- **HostingOxygen: product ID** — HostingOxygen only. The reseller product ID to order. When set, Create orders a new service and Terminate cancels it. Leave empty to assign an existing server instead.
- **HostingOxygen: billing cycle** — Defaults to Monthly.
- **HostingOxygen: custom fields** — Name=Value pairs separated by semicolons, using the field names HostingOxygen shows. Their VPS plans need the OS, for example OS | Operating System=ubuntu-24.04-x86_64.
- **HostingOxygen: configurable options** — Optional, as Name=Value pairs separated by semicolons, for example cPanel Licenses=None.
- **MetroVPS: package** — MetroVPS only. The package bought for each new order from your prepaid balance.
- **MetroVPS: default operating system** — MetroVPS only. Clients choose the OS on the order form; this one is used when they did not.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-provider/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
