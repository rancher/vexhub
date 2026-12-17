# SUSE Cloud Native VEX Hub repository

The SUSE Cloud Native VEX Hub repository contains a collection of [VEX]
(Vulnerability-Exploitability eXchange) related reports for Rancher Prime,
Rancher community, RKE2, K3s, Virtualization (Harvester), Storage (Longhorn),
Observability (StackState) and other container and cloud native products from
SUSE.

For more information about SUSE's VEX Hub initiative, please consult the
knowledge base article [KB 000021573 - How to use SUSE Rancher's VEX Reports].

# Scope

The VEX reports and the CVE statements contained here are **applicable only to
SUSE Rancher and other SUSE's container and cloud native products and should not
be used outside of this context**.

# Specification

The VEX report follows the [CSAF-VEX 2.0 specification][csaf-vex-spec]. The VEX
Hub repository follows Aqua Security's [VEX Repository specification].

# Reports

SUSE's Rancher Prime VEX reports are distributed in three formats:

- The VEX Hub repository format: [`index.json`][index.json]. All the individual
  reports used in the VEX Hub repository format follow the CSAF VEX
  specification.
- A gzipped standalone report file in [CSAF-VEX format][csaf-vex-spec]:
  [`rancher.vex.json.gz`].
- A gzipped standalone report file in [OpenVEX format][openvex-spec]:
  [`rancher.openvex.json.gz`]. Deprecated, switch to the CSAF-VEX report if you
  use the standalone version.

#### Note

The standalone OpenVEX report, while it is still updated together with the
CSAF-VEX version, is considered deprecated. This means that at some point in
time we will stop providing it, so consumers must switch to our CSAF-VEX version
as soon as possible. This change is being done for two reasons:

1. To align our VEX Hub reporting format with SUSE's reporting format for
[security vulnerabilities][suse-csaf-vex], that also uses CSAF-VEX.
2. The CSAF-VEX specification allows to provide more information about
vulnerabilities and VEX data, including the ability to re-score a vulnerability
in the context of the affected product.

# How to Use the Reports

The way to consume our VEX reports depends on which CVE scanner is being used.
The following instructions are specific to [Trivy].

#### Note

Trivy has some limitations when using CSAF-VEX reports that can make it miss
CVEs that are VEXed, thus showing them as still affected. At the present time
SUSE has contributed [5 improvements][trivy-prs] (pull requests) to upstream
Trivy to allow it to fully consume CSAF-VEX reports, including when using with
SBOM reports and to allow the re-score of vulnerabilities based on CSAF-VEX
reports (this is supported by the CSAF-VEX specification). We constantly monitor
the improvements while they are being reviewed by the Trivy maintainers.
Internally we use a locally patched version of Trivy, with those improvements,
when scanning our images and presenting the results in our public [CVE portal].

## Standalone Reports

The standalone report contains all the VEX statements. After downloading one of
the files, according to the format that you want to use, decompress the file
with `gzip -d` (or another similar tool), and pass it to Trivy with the `--vex`
parameter ( `--vex <decompressed VEX file> --show-suppressed`).

```
> trivy image --quiet --scanners vuln --severity CRITICAL --vex rancher.vex.json --show-suppressed registry.suse.com/rancher/rancher-server:v2.16.1

opt/drivers/management-state/bin/docker-machine-driver-harvester (gobinary)

Total: 0 (CRITICAL: 0)


Suppressed Vulnerabilities (Total: 1)

┌──────────────────────────────────────────┬────────────────┬──────────┬──────────────┬─────────────────────────────────────┬──────────────────┐
│                 Library                  │ Vulnerability  │ Severity │    Status    │              Statement              │      Source      │
├──────────────────────────────────────────┼────────────────┼──────────┼──────────────┼─────────────────────────────────────┼──────────────────┤
│ github.com/kube-logging/logging-operator │ CVE-2026-54680 │ CRITICAL │ not_affected │ vulnerable_code_not_in_execute_path │ rancher.vex.json │
└──────────────────────────────────────────┴────────────────┴──────────┴──────────────┴─────────────────────────────────────┴──────────────────┘
```

**Note:** it's important to manually check if there is a newer version available
of the standalone report, otherwise it will miss newly VEXed CVEs.

## VEX Hub Repository Format

Using the [VEX Hub repository format][index.json] might be an easier way to
consume the reports, as Trivy will take care of updating its local cache copy of
the reports with newer versions available from our VEX Hub.

To configure Trivy to use our VEX Hub, add the following lines to your Trivy's
main configuration file (usually located under the user's home directory in
`$HOME/.trivy/vex/repository.yaml`, please consult Trivy's documentation for
more information).

```
> cat ~/.trivy/vex/repository.yaml
repositories:
  - name: rancher-vexhub
    url: https://github.com/rancher/vexhub
    enabled: true
    username: ""
    password: ""
```

The `url` field must point to our VEX Hub repo at
`https://github.com/rancher/vexhub`.

Verify that Trivy's local VEX Hub database was properly downloaded.

```
> trivy vex repo download
2026-12-17T13:09:31Z	INFO	[vex] Updating repository...	repo="rancher-vexhub" url="https://github.com/rancher/vexhub"
```

Then pass the `--vex repo --show-suppressed` parameters to Trivy.

```
> trivy image --quiet --scanners vuln --severity CRITICAL --vex repo --show-suppressed registry.suse.com/rancher/rancher-server:v2.16.1

opt/drivers/management-state/bin/docker-machine-driver-harvester (gobinary)

Total: 0 (CRITICAL: 0)


Suppressed Vulnerabilities (Total: 1)

┌──────────────────────────────────────────┬────────────────┬──────────┬──────────────┬─────────────────────────────────────┬─────────────────────────────────────────────────────────────┐
│                 Library                  │ Vulnerability  │ Severity │    Status    │              Statement              │                           Source                            │
├──────────────────────────────────────────┼────────────────┼──────────┼──────────────┼─────────────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/kube-logging/logging-operator │ CVE-2026-54680 │ CRITICAL │ not_affected │ vulnerable_code_not_in_execute_path │ VEX Repository: default (https://github.com/rancher/vexhub) │
└──────────────────────────────────────────┴────────────────┴──────────┴──────────────┴─────────────────────────────────────┴─────────────────────────────────────────────────────────────┘
```

**Note:** when using Trivy's VEX Hub repository feature, your Trivy might
already be configured to use Trivy's default VEX Hub repository that will point
to `https://github.com/aquasecurity/vexhub` instead. The SUSE Cloud Native
Product Security team **strongly recommends** that when scanning SUSE's images
to only use the VEX reports provided here, because we cannot attest VEX reports
from third-parties.

## Use in Air-gap Environments

For instructions on how to use our VEX reports in air-gap environments, please
consult [KB 000021573 - How to use SUSE Rancher's VEX Reports].

# License

The SUSE Cloud Native VEX data is provided by SUSE under the Creative Commons
license with Attribution (CC-BY-4.0). See the [license] for more information.


<!-- Links -->
[VEX]: https://www.ntia.gov/files/ntia/publications/vex_one-page_summary.pdf
[KB 000021573 - How to use SUSE Rancher's VEX Reports]: https://www.suse.com/support/kb/doc/?id=000021573
[csaf-vex-spec]: https://docs.oasis-open.org/csaf/csaf/v2.0/os/csaf-v2.0-os.html
[VEX Repository specification]: https://github.com/aquasecurity/vex-repo-spec
[`rancher.vex.json.gz`]: ./reports/rancher.vex.json.gz
[openvex-spec]: https://github.com/openvex/spec
[suse-csaf-vex]: https://www.suse.com/support/security/csaf/
[`rancher.openvex.json.gz`]: ./reports/rancher.openvex.json.gz
[index.json]: ./index.json
[trivy-prs]: https://github.com/aquasecurity/trivy/pulls?q=is%3Apr+state%3Aopen+author%3Amacedogm
[Trivy]: https://github.com/aquasecurity/trivy
[CVE portal]: https://scans.rancher.com/
[license]: LICENSE
