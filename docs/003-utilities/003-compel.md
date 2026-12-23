---
sidebar_position: 3
id: compel
title: COMPEL
description: Utilities COMPEL
slug: ./compel
---

# COMPEL

COMPEL is the Heroes Of Newerth match server launcher for Project KONGOR. It runs on the host machine, keeps the match server distribution up to date, and starts and supervises the match servers. It runs on Windows and Linux, and it ships as a single self-contained executable plus a `COMPEL.json` configuration file.

## What It Does

- keeps the match server distribution up to date from the CDN, synchronising only what has changed, and gives its programs the execute permission on Linux
- checks that the system has everything the match servers need, before it starts the match server manager for the first time
- starts the match server manager, which runs the match servers, and starts it again if it crashes, without ending the matches in progress
- keeps itself running with the Uptime Sentry Service, which starts it again if it crashes
- runs a UDP proxy in front of the match servers, which forwards the public game and voice ports to the match servers, and checks every client with the challenge protocol which the game expects on those ports
- answers the server list pings, so that players can see the match servers and their latency in game
- exposes an HTTP management interface, for health checks and remote management
- checks for new releases, and updates itself

## Installing

Get the latest release for your platform from [GitHub](https://github.com/Project-KONGOR-Open-Source/COMPEL/releases), and extract it into its own directory. Each release comes with a default `COMPEL.json` already in place. Fill in at least the user name and password of the host account, then run COMPEL. On the first run, it sets up the match server distribution in the same directory.

COMPEL does not need elevated privileges, but it does need write access to its own directory. The match server manager and the match servers write their logs and replays to a user directory, `HON` on Windows and `.HON` on Linux, in the user's profile or home directory, or in the directory which `RuntimeArtefactsPath` names. COMPEL creates it if it does not exist, and passes it to the match server manager, which passes it on to the match servers.

Before it starts the match server manager, COMPEL runs the distribution's prerequisites check, `hon_check`, once. When anything the match servers need from the operating system is missing, it logs what is missing and how to install it, and does not start the match server manager; it also does not start the match server manager when the check itself cannot run, and logs why. After installing what was missing, restart COMPEL.

## Configuration

All of the configuration lives in `COMPEL.json`, next to the executable. Every setting comes with its own description in the file, and COMPEL checks all of them on start-up and reports any problems together. The server name and the password may hold any character, and the user name may hold the characters which NEXUS allows in account names. The most important settings are the following:

<div align="center">
    | Setting                                  | Purpose                                                                   |
    |:----------------------------------------:|:-------------------------------------------------------------------------:|
    | `UserName` / `Password`                  | credentials of the Project KONGOR account which hosts the match servers   |
    | `Instances`                              | how many match servers to run                                             |
    | `WarmInstancesTarget`                    | how many match servers to keep ready, while the rest sleep until needed   |
    | `Gateway`                                | the address players reach the match servers at, such as `kongor.net`      |
    | `MasterServer`                           | where to find NEXUS's master server, `https://api.kongor.net` by default  |
    | `Location`                               | the matchmaking region, such as `EU`, or `NEWERTH` for every region       |
    | `ServerNamePrefix`                       | the match server name, with the instance number added to the end          |
    | `UseProxy`                               | whether to run the UDP proxy, which is on by default                      |
    | `CDN`                                    | the CDN to synchronise from, `cdn.kongor.net` by default                  |
    | `ManagementInterfaceAuthenticationToken` | the token for the management endpoints, which are disabled if left unset  |
</div>

### Master Server Address

`MasterServer` is a host name or an IP address, with an optional port, and without a path or a slash at its end. With `https://` in front of it, COMPEL, the match server manager, and the match servers reach the master server over HTTPS, and with `http://` or nothing in front of it, over plain HTTP.

To host match servers for the official service, the setting must be `https://api.kongor.net`, as it is in the `COMPEL.json` which COMPEL ships with, because the official service does not answer match servers over plain HTTP. For a self-hosted service, whoever runs it chooses between the two, as described in the [HTTPS For The Master Server](/docs/infrastructure/self-hosting-behind-vps/steps-and-configuration#https-for-the-master-server) section.

HTTPS needs a valid certificate from a public authority, which names the address in `MasterServer`. When COMPEL cannot make a secure connection, it logs a line which begins with "No Secure Connection To The Master Server Could Be Made" and ends with the reason, and it keeps waiting. It never falls back to plain HTTP.

## Ports

With the proxy on, players connect to public ports which sit 10000 above the ports the match servers actually use, and the proxy forwards the traffic down to them. The ports go up by one for each match server:

<div align="center">
    | Purpose     | Public Port (Proxy On) | Match Server Port | Protocol |
    |:-----------:|:----------------------:|:-----------------:|:--------:|
    | ping        | `21234`                | none              | UDP      |
    | game        | `21235+`               | `11235+`          | UDP      |
    | voice       | `21435+`               | `11435+`          | UDP      |
</div>

With the proxy off, the match server ports are the public ports, and the ping port is `11234`. Either way, the public ports are the ones which need to be reachable from the internet, for example through Pangolin, as described in the [Steps And Configuration](/docs/infrastructure/self-hosting-behind-vps/steps-and-configuration#raw-tcp-and-udp-ports) section.

The match server manager also listens on a TCP port of its own, `1135`. Each match server connects to it from the same machine, to register and report its state, and the match server manager sends it commands over that connection. Nothing outside the machine connects to it, so it needs no forwarding.

The ports above are the defaults. To run a second COMPEL installation on the same machine, set `PortRangeOffset` in its `COMPEL.json`: the offset is added to every port in this section, the match server manager's included. Use an offset larger than the first installation's `Instances`, so that the second installation's ping port, which comes first, stays clear of the first installation's match server ports. The second installation also needs its own host account, because NEXUS tells match server managers and match servers apart by their host account, so two installations which share one replace each other's sessions; its own `ManagementInterfacePort`, the management interface's port described below, which the offset does not move; and its own `RuntimeArtefactsPath`, because with the default both installations write into the same user directory and their logs overwrite each other. Each installation runs from its own directory. Nothing checks `ManagementInterfacePort` or `RuntimeArtefactsPath`.

## Running Apart From NEXUS

`Gateway` is only the address players reach the match servers at, and `MasterServer` is where COMPEL and the match server manager find NEXUS's master server. When it starts, COMPEL waits until `MasterServer` answers, logging each try ("Is Not Reachable Yet"), with the status when it answers with anything but a success, and Ctrl+C or a container's stop ends the wait. For a local setup, set `Gateway` and `MasterServer` to the local host's addresses.

COMPEL may run on another machine than NEXUS, or in another container. NEXUS hands its chat server's host to the match server manager after login, as `ChatServer:Host` in the application host settings, so that host must be an address which COMPEL's machine or container can reach. A connection which cannot be established leaves every match server unauthenticated and therefore unregistered. When both run directly on one machine, outside containers, nothing changes.

## Crashes And Stopping

COMPEL starts as two processes in one console window. Running its executable starts the Uptime Sentry Service, which starts the real COMPEL as its child, in the same terminal, and waits for it.

If the match server manager crashes, no match ends. COMPEL starts a new match server manager by itself, which takes back the match servers that are still running, so their matches carry on and their players can rejoin. If COMPEL itself crashes, no match ends either: the Uptime Sentry Service starts COMPEL again, and the new COMPEL takes the matches back in the same way. The service writes one line to the terminal and to `COMPEL.log` each time it does so, and another if that start fails. COMPEL keeps the console log and, on Linux, the error stream file of a crashed match server manager under names with the time of the crash, and keeps only the most recent ones.

Ctrl+C, Ctrl+Break, closing the console window, and a stop signal all stop COMPEL, and a stop ends everything: the match server manager, every match server, including the matches in progress, and the Uptime Sentry Service. COMPEL stops the installation in this order: it asks the match server manager to quit and waits until the manager and its match servers have finished, replays included, kills the manager instead if it does not answer, and then ends every process of the installation that is left. Closing the console window forces the end instead, so a match's replay may be cut short, and it ends a stop which a match server that never finishes holds. Killing the Uptime Sentry Service by force is not supported.

On Windows, COMPEL must run in a console, and running it without one is not supported. On Linux, stop signals need no terminal.

On Linux, the match server manager runs apart from COMPEL's terminal, which shows only COMPEL's lines, and the keys typed there reach only COMPEL. `console.sh`, in COMPEL's installation directory, reaches the match server manager, its fork server, and each match server. What any of them writes straight to its error stream, such as a library's own messages, is kept in the error stream file beside the match server manager's console log. A dropped SSH session is a hang-up, which ends everything, unless COMPEL runs under a terminal multiplexer, such as `tmux`, or as a service.

While any match server of the installation runs, COMPEL skips its synchronisation at start-up and its check for a newer COMPEL, logs that it did, and refuses a synchronisation requested through the management interface, after it waits for any stop in progress to finish, so that the match server manager and every match server run one build. The update waits for the next stop and start.

## Management Interface

COMPEL listens for HTTP requests on `ManagementInterfacePort`, which `COMPEL.json` sets. The `/ping`, `/health`, and `/alive` endpoints are open, and are used for latency and health checks. The management endpoints, which report the status and can trigger a synchronisation, start, stop, or restart match servers, or restart the proxy, all require the `ManagementInterfaceAuthenticationToken` as a bearer token.

COMPEL logs to the console and to a `COMPEL.log` file next to the executable.
