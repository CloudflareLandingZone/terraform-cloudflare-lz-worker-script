# terraform-cloudflare-lz-worker-script

One Worker, its routes, custom domains and cron triggers.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `workers` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "worker_script" {
  source  = "CloudflareLandingZone/lz-worker-script/cloudflare"
  version = "~> 1.0"

  account_id  = "0123456789abcdef0123456789abcdef"
  script_name = "example-worker-dev"

  # A file rather than inline source, so the content_file/content_sha256 pairing
  # the module insists on is exercised.
  content_file   = "${path.module}/worker.js"
  content_sha256 = filesha256("${path.module}/worker.js")

  compatibility_date = "2025-09-01"

  bindings = [
    {
      name         = "REDIRECTS"
      type         = "kv_namespace"
      namespace_id = "0123456789abcdef0123456789abcde1"
    },
    {
      name = "ENVIRONMENT"
      type = "plain_text"
      text = "dev"
    },
  ]

  # One of each trigger type, so the route, custom domain and cron resources are
  # all planned. Distinct hosts, as the module rejects a route and a custom domain
  # claiming the same one.
  routes = [
    {
      pattern = "www.example.com/*"
      zone_id = "0123456789abcdef0123456789abcde2"
    },
  ]

  custom_domains = [
    {
      hostname = "api.example.com"
      zone_id  = "0123456789abcdef0123456789abcde2"
    },
  ]

  cron_schedules = ["*/30 * * * *"]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
