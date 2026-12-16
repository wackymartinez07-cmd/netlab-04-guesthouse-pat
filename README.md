# Guesthouse: two visitors, one uplink

Both guest PCs need access to an external booking page through one outside IPv4 address. R1 translates guest TCP connections with interface overload and defaults to R2. R2 has no route back to the private LAN.

**Observed outcome.** Both guests retrieved `netlab-04-SRV1`. R1 translated 10.4.10.11 and 10.4.10.12 to 203.0.113.1 using TCP ports 1025 and 1024 respectively. Both entries coexisted; after reopening the clients created fresh translations.

[RFC 3022, section 2.2](https://www.rfc-editor.org/rfc/rfc3022.html#section-2.2) describes NAPT, which multiplexes transport sessions through one external address.

## Reading the topology

![On the left SW1 joins both guests to the inside interface of R1. Across the transit link R2 leads to the external service on SW2.](evidence/topology.png)

On the left SW1 joins both guests to the inside interface of R1. Across the transit link R2 leads to the external service on SW2.

G = GigabitEthernet; F = FastEthernet. Hosts use F0. The address table describes the checked-in intent.

| Device | IPv4 interfaces (CIDR) | Gateway |
|---|---|---|
| R1 | G0/0 203.0.113.1/30; G0/1 10.4.10.1/24 | — |
| R2 | G0/0 203.0.113.2/30; G0/1 198.51.100.1/24 | — |
| PC1 | F0 10.4.10.11/24 | 10.4.10.1 |
| PC2 | F0 10.4.10.12/24 | 10.4.10.1 |
| SRV1 | F0 198.51.100.10/24 | 198.51.100.1 |

| Endpoint | Peer | Cable |
|---|---|---|
| R1 G0/0 | R2 G0/0 | cross |
| R1 G0/1 | SW1 G0/1 | straight |
| R2 G0/1 | SW2 G0/1 | straight |
| SW1 F0/1 | PC1 F0 | straight |
| SW1 F0/2 | PC2 F0 | straight |
| SW2 F0/1 | SRV1 F0 | straight |

## Rebuild offline

Use Python 3.11+, Git and [uv](https://docs.astral.sh/uv/guides/tools/). Run from this repository. The first build downloads the isolated Python 3.13 / Ansible Core 2.19.5 tool environment if needed. Python derives the address plan with strict IPv4 network arithmetic. Ansible writes a native PTBuilder plan on localhost. It never connects to simulated devices.

```sh
set -e
python3 lab.py build
before=$(sha256sum build/plan.json)
python3 lab.py build  # localhost recap: changed=0
test "$before" = "$(sha256sum build/plan.json)"
python3 lab.py check build/plan.json
python3 -m unittest -q test_lab
sha256sum build/plan.json lab.pkt
```

Compare both hashes with [the captured results](evidence/results.json). A failed build is not deployable. Editing `intent.json` changes the rendered design, not the included Packet Tracer snapshot; regenerate addresses in the probes if you renumber it.

## Replay in Packet Tracer

Use Packet Tracer 9.0.1.0858 with the [PTBuilder MCP](https://github.com/mats2208/mcp-packet-tracer). The blocks below show tool names and JSON arguments, not shell commands. To inspect the saved network, open `lab.pkt` in a dedicated session, run `pt_fast_forward {}` in Realtime and skip directly to the baseline probes. Do **not** reconfigure the saved network first.

1. Before building from scratch, check `pt_bridge_status`, `pt_query_topology`, `pt_project_metadata`, `pt_canvas_info` and the visible canvas. Use a dedicated blank project; preserve it with `pt_save_project` in a new directory, overwrite disabled. Never replace someone else's work. Deploy one lab at a time.
2. Set `plan_json` to the complete UTF-8 **string** read from `build/plan.json`. Pass that same argument to `pt_validate_plan`, then `pt_generate_configs` and finally `pt_live_deploy`. Stop on errors, rejected commands or mismatched counts (7 devices, 6 links). Advance time with `pt_fast_forward {}`. On failure correct the input and rebuild from the clean baseline, not a partial deployment.
3. Set up the services below only after a new deployment.

```text
pt_server_http {"device":"SRV1","enable":true,"pages":{"index.html":"<html><body>netlab-04-SRV1</body></html>"}}
```

4. Compare `pt_export_topology {}` with the port table, `pt_diff` with that same `plan_json`, and `pt_health_check {}` with the recorded checks. Ignore only the implicit power object and unnumbered layer-2 ports. Expect no duplicate IPs or failed physical links.

### Baseline probes

```text
pt_read_acl {"device":"R1"}
pt_read_routes {"device":"R2"}
pt_read_routes {"device":"R1"}
pt_web_browser {"device":"PC1","url":"http://198.51.100.10"}
pt_read_nat {"device":"R1"}
pt_web_browser {"device":"PC2","url":"http://198.51.100.10"}
```

Read `pt_read_nat` immediately after **each** web request. Compare inside-local and inside-global endpoints in the second table, not just packet counters. Run `pt_read_routes` on R2 to exclude a bypass via a private or default route. Do not require particular translated ports on a new run.

### Rebuild the editable diagram

The saved project already includes the guesthouse story and the inside-to-outside translation diagram. On a **fresh deployment only**, load [presentation.json](presentation.json). Pass its `description` to `pt_project_metadata`, then pass each object in `notes` directly to `pt_add_note` in order. Keep the HTML intact. The port examples record one observation; they do not configure PAT. Edit the labels if you change the addressing.

Layout inspiration: [routing and address translation flow](https://github.com/dretcanu/enterprise-campus-network-design/blob/HEAD/diagrams/nat-routing-flow.png).

### Persistence and scope

After all normal checks pass, call `pt_cli` with `commands=["enable","write memory"]` on R1, R2, SW1, SW2. Require IOS confirmation. Save with `pt_save_project(filename="lab.pkt", directory=<new absolute directory>, overwrite=false)`, check its nonzero size, then `pt_open_project(path=<absolute saved file>)`. Advance time, repeat the inventory and normal probes without setup, and capture `pt_screenshot(filename="netlab-04-guesthouse-pat")`. Verify project identity before restoring the clean baseline.

[Evidence by phase](evidence/results.json) includes the observed HTTP bodies, control-plane readings and artifact hashes. A tool success flag alone is not an application test. PAT is not a firewall. The outside network uses documentation addresses; no Internet access or guest-to-guest isolation is implied.
