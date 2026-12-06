<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Dashbrr

This is an [Ansible](https://www.ansible.com/) role which installs [Dashbrr](https://github.com/autobrr/dashbrr) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Dashbrr is a dashboard for monitoring and managing the services of a media stack, such as Autobrr, the *arr applications, download clients and media servers, with live health checks and status updates.

See the project's [documentation](https://github.com/autobrr/dashbrr/blob/main/README.md) to learn what Dashbrr does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Dashbrr with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# dashbrr                                                              #
#                                                                      #
########################################################################

dashbrr_enabled: true

########################################################################
#                                                                      #
# /dashbrr                                                             #
#                                                                      #
########################################################################
```

### Set the hostname

To enable Dashbrr you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
dashbrr_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

>[!NOTE]
> The `dashbrr_path_prefix` variable can be adjusted to host under a subpath (e.g. `dashbrr_path_prefix: /dashbrr`).

### Configuring database

#### Specify database

Dashbrr can use either Postgres or SQLite, and you need to choose one.

To use Postgres, add the following configuration to your `vars.yml` file:

```yaml
dashbrr_database_type: postgres
```

Set `sqlite` to use SQLite. The SQLite database is stored in the directory specified with `dashbrr_data_path`.

For other settings, check variables such as `dashbrr_database_*` on [`defaults/main.yml`](../defaults/main.yml).

#### Configuring connection to the database server (optional)

By default the role is configured to establish connection with the Postgres server via the Unix socket. You can mount the Unix socket by adding the following configuration to your `vars.yml` file:

```yaml
# Specify the path to the Postgres Unix socket path on the host (bind-mount source)
dashbrr_database_socket_path_host: ""
```

Setting it enables to connect to the Postgres server via Unix socket mounted in the container at `/run-postgres/.s.PGSQL.5432`.

If TCP connection is preferred, connection via the Unix socket can be disabled by adding the following configuration to your `vars.yml` file:

```yaml
# Disable the connection to Postgres server via a Unix socket
dashbrr_database_socket_enabled: false

dashbrr_database_hostname: YOUR_POSTGRES_SERVER_HOSTNAME_HERE
dashbrr_database_port: 5432
```

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `dashbrr_environment_variables_additional_variables` variable

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Dashbrr becomes available at the specified hostname like `https://example.com`.

To get started, open the URL with a web browser, and register the account.

### Create the first account promptly

Dashbrr has no default credentials. Instead, as long as it has no user, it lets anybody who can reach it register one, and whoever does so first owns the instance.

Because this role publishes Dashbrr on a public hostname, the window between installing it and creating your account is a window in which a stranger can claim the instance. To prevent it, it is recommended to create your account immediately after installing.

If you would rather not race anybody, you can create the account on the server before the service is ever reachable. To do so, adjust the command below as your playbook sets them, and run it on the server after running `ansible-playbook -i inventory/hosts setup.yml --tags=setup-dashbrr` but before starting the service:

```sh
docker run --rm \
  --user=UID_HERE:GID_HERE \
  --env-file=DASHBRR_BASE_PATH_HERE/env \
  --mount type=bind,src=DASHBRR_DATA_PATH_HERE,dst=/config \
  ghcr.io/autobrr/dashbrr:DASHBRR_IMAGE_TAG_HERE \
  user create YOUR_USERNAME_HERE YOUR_PASSWORD_HERE
```

The password is passed on the command line, so clear it from your shell history afterwards. If Dashbrr connects to Postgres via the Unix socket, mount the socket as well (`--mount type=bind,src=YOUR_POSTGRES_RUN_PATH_HERE,dst=/run-postgres`), or, for a TCP connection to a Postgres container, attach it to that container's network (`--network=YOUR_POSTGRES_NETWORK_HERE`).

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu dashbrr` (or how you/your playbook named the service, e.g. `mash-dashbrr`).
