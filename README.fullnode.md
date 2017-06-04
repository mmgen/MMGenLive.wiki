## Running a full bitcoin node on your MMGenLive system

### Setting up the node using the automated script ‘mmlive-node-setup’

To set up a full node using the automated script, you need a hard drive of at
least 300 GB capacity installed on or attached to your computer.  The disk will
be reformatted and repartitioned.  Any existing data on it will be lost.
If you have more than one >300GB disk installed, you’ll be prompted to choose
which one you want to use.

(If you’d prefer use a blockchain on an existing partition rather than reformat
your disk, refer to the instructions in `doc/README.MMGenLive`.)

First enable networking and ensure you’re connected to the Internet:

        mmlive-networking-enable
        ping bitcoin.org (exit with Ctrl-C)

MMGenLive relies on NetworkManager, which should work in most situations.
Setting up more advanced network configurations such as VPNs, PPPoE or tunnels
is beyond the scope of this introduction.

Now upgrade the system with the latest changes from the Github repository:

        mmlive-upgrade

Execute the following command to set up the node for use with a blockchain on
the hard drive:

        mmlive-node-setup

You may optionally install not only the blockchain but the MMGenLive system
itself on the hard drive.  This is highly recommended, as it improves
performance, reduces power consumption and frees up your USB stick.  If you
choose not to do this now, you can always do it later by running:

        mmlive-node-setup -d

### Running the node

Now start your node:

        mmlive-node-start

If all goes well, it will connect to other nodes on the Bitcoin network and
start syncing the blockchain.  You may follow your syncing progress by examining
the log file:

        tail -f ~/.bitcoin/debug.log (exit with Ctrl-C)

Syncing the full blockchain can take up to a day or more, depending on the power
of your CPU and, to a lesser extent, the speed of your disk and network
connection.  You can stop and restart your node whenever you want.  Stop it with
the command:

       bitcoin-cli stop

### Running a Tor hidden node

If you’d prefer to run your node exclusively as a Tor hidden service, then first
start Tor:

        mmlive-tor-start

Then start your node with the `-T` switch:

        mmlive-node-start -T

You’ll have no connections at first until you seed your node with one or more
existing nodes on the network.  The following command will try to connect to a
list of known onion nodes one by one until it succeeds:

        mmlive-onion-nodes-add

If you still have no connections, you’ll have to search the Internet or inquire
on Bitcoin forums for working onion nodes.  Once you’ve obtained one, add it to
the command line like this:

        mmlive-node-start -T -s <working onion node>
