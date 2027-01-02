---
date: 2026-12-31
layout: post
title: "From packages to servers: ovadm for OpenVox"
github_username: miharp
excerpt: "ovadm is an OpenBolt module that installs OpenVox servers from your workstation, then backs them up and upgrades them."
---

<link href="https://cdn.jsdelivr.net/npm/asciinema-player@3.17.0/dist/bundle/asciinema-player.css" rel="stylesheet" integrity="sha384-05cmIVRzN7mR7nmqajPpGPUPqJ5VyTAGHL1xJuiGWfhpWDp5hEfBk50kr21f3ILM" crossorigin="anonymous">
<style>.cast { margin: 1.25rem 0 1.75rem; max-width: 900px; }</style>

[OpenVox](https://openvoxproject.org/) is the community-maintained fork of Puppet. Puppet Enterprise has an installer, and [peadm](https://github.com/puppetlabs/puppetlabs-peadm) to build, upgrade and back up bigger setups. With OpenVox, installing the server, creating its certificate authority (CA), adding compilers (extra servers that share the work of building catalogs) and upgrading them all in the right order is left to you.

I built [ovadm](https://github.com/miharp/ovadm) for that job. It is a
module for [OpenBolt](https://github.com/OpenVoxProject/openbolt), which
runs commands on other machines over SSH, and it does for OpenVox what peadm
does for Puppet Enterprise. It is young, still in the 0.x series, and lives
under my name for now. I've always meant it to be a community project, and
I'd happily move it under Vox Pupuli or the OpenVox project if the community
wants it.

This post is the short tour.
[Scaling OpenVox](https://mikeharp.com/openvox-scaling-guide/), a hands-on
guide I wrote alongside the tools, does every step here on fresh machines,
with the control repository changes and a recording on each page. Each
section below links to its page.

## Install the servers

Everything runs from your workstation. It needs OpenBolt and a project: a
directory that holds the modules OpenBolt uses and an inventory, the list of
your machines. The guide's install page
[sets one up](https://mikeharp.com/openvox-scaling-guide/scaling/install.html#set-up-an-openbolt-project).
The machines need nothing installed, only SSH access: as root, or as a user
who can become root with sudo, which you set with `run-as: root` in the
inventory. Add ovadm to the project, and one plan (a script that OpenBolt
runs for you) installs the main server and a compiler:

```console
bolt module add miharp-ovadm
bolt plan run ovadm::install \
  server_host=puppet.example.com \
  compiler_hosts=compiler01.example.com
```

The plan first runs pre-flight checks on each machine, following the
recommendations in the
[official documentation](https://docs.openvoxproject.org/openvox-server/latest/install_pre.html).
Then it adds the OpenVox package repository, installs OpenVox Server,
creates the CA and starts the server. Each compiler gets its certificate and
its own catalog from the main server, and runs no CA of its own. In the
recording, that takes under five minutes for both servers.

The plan installs OpenVox 9, the current release. For OpenVox 8, add a
version, such as `ovox_server_version=8.19.0`.

ovadm does not install OpenVoxDB, the database that keeps each node's facts,
catalogs and reports. That is left to your Puppet code.

ovadm creates the CA the way the
[official documentation](https://docs.openvoxproject.org/openvox-server/latest/intermediate_ca.html)
recommends, with a root and an intermediate certificate that last 15 years.
Left to itself,
OpenVox Server creates a single CA certificate that expires after five
years, on the same day as your first agents' certificates. Nobody writes
that date down, and five years later every agent stops trusting the server
at the same moment. If that is the CA you have today,
[`ovadm::extend_ca`](https://github.com/miharp/ovadm/blob/main/documentation/extend_ca.md)
gives it a later date.

<div id="install" class="cast"><p><a href="{{ page.url | absolute_url }}#install">▶ Recording: ovadm installs the main server, its CA and a compiler (plays on voxpupuli.org)</a></p></div>

Two more plans grow the setup later. `ovadm::add_compiler` adds a compiler,
and `ovadm::add_agent` brings in the nodes you want to manage:

```console
bolt plan run ovadm::add_compiler \
  server_host=puppet.example.com \
  compiler_hosts=compiler02.example.com

bolt plan run ovadm::add_agent \
  server_host=puppet.example.com \
  agent_hosts=web01.example.com,web02.example.com
```

Each one installs the packages, enrolls the node (the CA signs a certificate
for it) and runs Puppet once, so the node has applied its first catalog when
the plan finishes.
Agents get their catalogs from the main server unless you name a compiler,
or a load balancer in front of several, with `agent_server`.

In the guide:
[Install the Servers](https://mikeharp.com/openvox-scaling-guide/scaling/install.html)
and [Add Agents](https://mikeharp.com/openvox-scaling-guide/scaling/agents.html).

## Hand them to Puppet

ovadm installs and then gets out of the way. Nothing it does runs on a
schedule, and it leaves each server as the packages define it. From there
the servers are nodes like any other, and Puppet can look after them: with
your own code, with
[theforeman-puppet](https://forge.puppet.com/modules/theforeman/puppet), or
with three modules written to pick up where ovadm stops.

- **[openvox_server](https://forge.puppet.com/modules/miharp/openvox_server)**
  manages the server: the package, the CA settings, compiler mode and the
  service. Tell it which servers are compilers, by switching `ca` off and
  naming a `ca_server`, and its first run agrees with everything ovadm set
  up and changes nothing.
- **[openvox_tune](https://forge.puppet.com/modules/miharp/openvox_tune)**
  sizes it. Out of the box, OpenVox Server gives itself a 2 GB Java heap and
  at most four workers, however big the machine is. A plan recommends values
  for yours: seven workers and a 4 GB heap for the guide's compiler, which
  has 8 CPUs and 16 GB of RAM.
- **[openvox_agent](https://forge.puppet.com/modules/miharp/openvox_agent)**
  manages the agent on every node: its version, its package repository and,
  if you turn it on, the service that runs Puppet on a schedule.

<div id="handover" class="cast"><p><a href="{{ page.url | absolute_url }}#handover">▶ Recording: Puppet takes over the servers ovadm installed (plays on voxpupuli.org)</a></p></div>

In the guide:
[Hand Them to Puppet](https://mikeharp.com/openvox-scaling-guide/scaling/configure.html)
and [Size Them](https://mikeharp.com/openvox-scaling-guide/scaling/size.html).

## Day two

The rest of ovadm's plans are for what comes after the install.
`ovadm::status` checks a running setup and reports on each server you name:

```console
$ bolt plan run ovadm::status server_host=puppet.example.com
ovadm 0.18.0
=== puppet.example.com ===
  ✓ os_family: RedHat
  ...
  ✓ service/puppetserver: running
  OpenVox Server: 9.3.0-1.el9
  Topology: server puppet.example.com (CA), 1 compiler: compiler01.example.com
  OpenVoxDB: the server sends nothing to OpenVoxDB (no puppetdb.conf)
  ✓ CA certificate CN=Puppet CA: puppet.example.com (intermediate): expires on 2041-12-27T12:57:33Z, in 5474 days
  ...
```

The lines left out are the rest of the install's checks, run again, and the
end dates of the root CA and the server's own certificate.

Backing up and upgrading are below. The other plans remove a node and extend
the CA, and are in ovadm's
[documentation](https://github.com/miharp/ovadm#documentation).

### Back up and restore

`ovadm::backup` is for the main server, which holds what you can't rebuild:
the CA, and often keys such as the one Hiera eyaml decrypts with. Lose the
CA, and every node has to be enrolled again under a new one.

```console
bolt plan run ovadm::backup \
  server_host=puppet.example.com
```

The plan puts the CA, the certificates, the configuration and a record of
the deployed code into one checked archive on the main server. Your code
itself stays out, since it can be deployed again from Git. The archive holds
the CA's private key, so copy it off the server straight away.
`ovadm::restore` puts an archive back: all of it, one part of it, or the
whole main server on a new machine with the same name.

ovadm's
[backup and restore page](https://github.com/miharp/ovadm/blob/main/documentation/backup_restore.md)
has the details. It also lists what a main server holds and how to back it
up by hand, whether or not you use ovadm.

### Upgrade

`ovadm::upgrade` takes a backup, then upgrades the main server, then the
compilers. The Puppet agent on those servers is disabled until the last one
is ready, so a scheduled run can't change a server halfway through:

```console
bolt plan run ovadm::upgrade \
  server_host=puppet.example.com \
  compiler_hosts=compiler01.example.com \
  ovox_server_version=9.3.0
```

The same command moves a setup from OpenVox 8 to 9, or from Puppet
Server 7 to OpenVox 8. It upgrades the servers only: the agents and
OpenVoxDB are yours to upgrade afterwards.

Before a move to OpenVox 9, run
[`ovadm::upgrade_check`](https://github.com/miharp/ovadm/blob/main/documentation/upgrade_check.md)
with the same hosts. It changes nothing, and reports what the upgrade will
need.

ovadm's
[upgrade page](https://github.com/miharp/ovadm/blob/main/documentation/upgrade.md)
covers the rest: upgrading the compilers one at a time, and what to do when
your Puppet code pins the server's version.

In the guide:
[Day Two](https://mikeharp.com/openvox-scaling-guide/scaling/day-two.html).

## Trying it

ovadm is tested in CI on Rocky Linux 9, Ubuntu 22.04 and 24.04 and Debian
12, and on Hetzner Cloud VMs running AlmaLinux 9 and 10.

If you give it a try, an issue telling me what worked and what didn't would
be very welcome:

- [ovadm](https://github.com/miharp/ovadm) and its
  [documentation](https://github.com/miharp/ovadm#documentation)
- [openvox_server](https://github.com/miharp/puppet-openvox_server),
  [openvox_tune](https://github.com/miharp/puppet-openvox_tune),
  [openvox_agent](https://github.com/miharp/puppet-openvox_agent)
- [Scaling OpenVox](https://mikeharp.com/openvox-scaling-guide/), the guide
- [openvox-demo-control](https://github.com/miharp/openvox-demo-control), the
  control repository from the recordings

Once there is more than one server, each of them needs the same version of
your Puppet code. That is the subject of a future post.

The recordings run at real speed, with waits over four seconds cut and
routine output left out.

ovadm, the guide and this post were written with help from Claude.

<script src="https://cdn.jsdelivr.net/npm/asciinema-player@3.17.0/dist/bundle/asciinema-player.min.js" integrity="sha384-s55nTYAdrPwGWmKKQ1lCnoB8H9LbqmsXsqqqPAHK2+T5h9IfI2dTXTDXJcZnySJD" crossorigin="anonymous"></script>
<script>
  // Each recording slot holds a link for feed readers and browsers without
  // JavaScript; the player replaces it once its script has loaded.
  if (window.AsciinemaPlayer) {
    ['install', 'handover'].forEach(function (name) {
      var el = document.getElementById(name);
      el.textContent = '';
      AsciinemaPlayer.create(
        '{{ "/static/asciinema/ovadm/" | relative_url }}' + name + '.cast',
        el,
        { idleTimeLimit: 4, fit: 'width', poster: 'npt:0:3.3', preload: true, controls: true }
      );
    });
  }
</script>
