If need to re-enable IKEv1 for some reason, you need to add `ikev1-policy=accept` to the `config setup` section of `/etc/ipsec.conf` and change the `ikev2=insist` to `ikev2=no` on the `/etc/ipsec.d/oci-ipsec.conf` in both `conn` session.

A common issue with you see is the ipsec status to show that there's no `ipsec-tunnel-0` connection.