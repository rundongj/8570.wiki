Getting started

---

``` bash
// prepare.sh
// usage: source ./prepare.sh
export XEN_ROOT=$(pwd)"/xen-4.4.1/"
echo $XEN_ROOT
export MINIOS_ROOT=$XEN_ROOT"extras/mini-os/"
echo $MINIOS_ROOT
export CLICKOS_ROOT=$(pwd)"/clickos/"
echo $CLICKOS_ROOT
export TOOLCHAIN_ROOT=$(pwd)"/toolchain/"
echo $TOOLCHAIN_ROOT
export COSMOS_ROOT=$(pwd)"/cosmos/"
echo $COSMOS_ROOT
export OPEN_VSWITCH=$(pwd)"/openvswitch-2.5.0/"
echo $OPEN_VSWITCH
cd $OPEN_VSWITCH
/sbin/modprobe openvswitch
mkdir -p /usr/local/etc/openvswitch
ovsdb-tool create /usr/local/etc/openvswitch/conf.db vswitchd/vswitch.ovsschema
ovsdb-server --remote=punix:/usr/local/var/run/openvswitch/db.sock --remote=db:Open_vSwitch,Open_vSwitch,manager_options --private-key=db:Open_vSwitch,SSL,private_key --certificate=db:Open_vSwitch,SSL,certificate --bootstrap-ca-cert=db:Open_vSwitch,SSL,ca_cert --pidfile --detach
ovs-vsctl --no-wait init
ovs-vswitchd --pidfile --detach
ovs-vsctl add-br ovs-lan
ovs-vsctl show
``` 

---

``` bash
// build.sh
// .../clickOS/minios/build.sh
cd $CLICKOS_ROOT
./configure --enable-minios --with-xen=$XEN_ROOT --with-minios=$MINIOS_ROOT
make minios
``` 