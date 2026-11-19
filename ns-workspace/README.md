# Personal Terraform NethServer workspace

1. Create a `davidep.auto.tfvars` file, like the following:

       sshkeys  = ["davidep"]
       do_token = "secret"
       project  = "davidep"
       domain   = "dp.nethserver.net"

2. Create and select a new workspace `cluster0`

       terraform workspace new cluster0

3. Create two nodes for `cluster0`

       terraform apply -var 'nodes={"rl1":"ams3","dn2":"sfo3"}'
       # -> rl1.dp.nethserver.net
       # -> dn2.dp.nethserver.net

4. Add another node to it:

       terraform apply -var 'nodes={"rl1":"ams3","dn2":"sfo3","rl3":"lon1"}'
       # -> rl3.dp.nethserver.net

5. Destroy the cluster

       terraform destroy -var 'nodes={}'

To work with multiple cluster instances just add more Terraform
workspaces. E.g.:

    terraform workspace new cluster1
    terraform apply -var 'nodes={"rl5":"ams3","rl6":"sfo3","dn7":"sgp1"}'
    terraform workspace select cluster0
    terraform destroy -var 'nodes={"rl1":"ams3","dn2":"sfo3"}'

Nodes of the same region share a VPC private network, named after the
workspace and the region.

## The `nodes` variable

The `nodes` variable is a map. Each item represents a cluster node.

- The item _key_ is the node host name: an OS prefix followed by a
  number. The prefix selects the OS image:

  * `rl` is for Rocky Linux 9 (NS8)
  * `al` is for AlmaLinux 9 (NS8)
  * `dn` is for Debian 13 (NS8)
  * `cs` is for CentOS Stream 9 (NS8)
  * `nscom` is for NethServer 7 Community
  * `nsent` is for NethServer 7 Enterprise

  The NS8 prefixes run the NS8 install script through
  `cloud-init-ns8.yml`. The NethServer 7 prefixes use
  `cloud-init-ns7.yml`, which ignores the NS8 install, SSH port,
  kernel and my.nethesis.it options described below.

- The item _value_ selects the VPS region. Refer to `doctl compute region list` output for
  a list of valid region codes.

The node FQDN is `<key>.<domain>`, with an `A` DNS record created in the
`domain` zone.

## Install alternative images

Set `install_url` to download an alternative install script (default is
`install.sh` from the ns8-core `main` branch). For instance

    terraform apply -var nodes='{"rl1":"ams3"}' -var install_url=http://myinstall.io/ns8-install.sh

If the resource is not found, install is skipped

Set `install_args` to a space-separated list of image URLs (default
`ghcr.io/nethserver/core:latest`). Those image override the default ones, for instance:

    terraform apply -var nodes='{"rl1":"ams3"}' -var install_args="ghcr.io/nethserver/core:newfeature ghcr.io/nethserver/traefik:newfeature"

Set `testing_modules=true` to enable the testing versions in the
repository configuration.

## Droplet size

Set the `dropletsz` variable to a DigitalOcean size slug to change the
droplet size (default `s-2vcpu-2gb-intel`). List the available slugs
with `doctl compute size list`.

    terraform apply -var nodes='{"rl1":"ams3"}' -var dropletsz=s-2vcpu-4gb

## Additional volume

Each node gets an additional XFS volume of `volumesz` GiB (default `2`).
Set `volumesz=0` to skip the volume.

## Enable swap space

The `swapsz` variable sets the size of a disk swap file (default `4000`).
One unit corresponds to one "Mebibyte" (1024*1024 bytes). Set it to `0`
to disable swap.

## Kernel updates

The NS8 install applies all pending OS updates, kernel included, and
cloud-init reboots the node at the end of the procedure. For a faster
provisioning set `kernel_update=false`: kernel, kmod, microcode and grub2
packages are excluded from DNF updates (no effect on Debian) and no
reboot occurs.

    terraform apply -var nodes='{"rl1":"ams3"}' -var kernel_update=false

## SSH access and root password

The `sshkeys` are DigitalOcean SSH key names, authorized for `root` and
`cloud-user`. They are also copied to `/etc/nethserver/skel/.ssh`, so NS8
module users get them too.

Set `sshport` to expose SSH on another public port (default `22`): a
firewalld redirect forwards it to port 22, and port 22 is closed.

The root password is `root_password`, or a random one if empty. Read the
random password with:

    terraform output -raw root_password

## Acme staging environment

Set `acme_staging=false` to disable the ACME staging environment and use
the production one.

## DNS aliases

Set `cnames` to a list of names: for each node a `CNAME` record named
after each item plus the node number points to the node FQDN. For
example `cnames=["webtop"]` with node `rl1` creates
`webtop1.<domain>` -> `rl1.<domain>`.

## DigitalOcean API rate limit

`do_requests_per_second` throttles the DigitalOcean API calls (default
`10`; `0` disables throttling) to avoid rate limit errors.

## Create the cluster and register it on my.nethesis.it

Set `my_token` to a my.nethesis.it API token (`myk_...`) and
`my_organization_id` to the Customer ID the system belongs to.
For example put in your personal `.auto.tfvars` file:

    my_token = "myk_..."
    my_organization_id = "yxxhqrlc7sjd"

For each node Terraform creates a my.nethesis.it system named after the
node FQDN under `my_organization_id`, and passes its secret to cloud-init.
The node then runs `create-cluster` with the default admin credentials and
registers the cluster with `set-subscription`.

    terraform apply -var nodes='{"rl1":"ams3"}'

`my_url` selects the my.nethesis.it instance (default is the beta one).
The systems are deleted from my.nethesis.it on `terraform destroy`, so
keep `my_token` set when destroying.
