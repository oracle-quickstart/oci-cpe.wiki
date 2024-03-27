This error can occurs rarely. The current workaround is to `terraform destroy` what was created and `terraform apply` again.

The error looks-like this on the Terraform or Stack Logs:

```shell
oci_core_ipsec_connection_tunnel_management.tunnel[0]: Creation complete after 2m16s [id=ocid1.ipsectunnel.oc1.iad.aaaaaaaa42hll7z43ml3dwxn6zfxgzny5kebny3bb7lfem4xxxxxxxxxxxxxx]

Error: 409-IncorrectState, Resource ocid1.ipsecconnection.oc1.iad.aaaaaaaaqijjvul4dvjq5r6snijjyt4d4qpfns6ljgxirzionyyyyyyyyyyyy is in an invalid state Provisioning

Suggestion: The resource is in a conflicted state. Please retry again or contact support for help with service: Core Ip Sec Connection Tunnel Management

Documentation: https://registry.terraform.io/providers/oracle/oci/latest/docs/resources/core_ip_sec_connection_tunnel_management

API Reference: https://docs.oracle.com/iaas/api/#/en/iaas/20160918/IPSecConnectionTunnelSharedSecret/UpdateIPSecConnectionTunnelSharedSecret

Request Target: PUT https://iaas.us-ashburn-1.oraclecloud.com/20160918/ipsecConnections/ocid1.ipsecconnection.oc1.iad.aaaaaaaaqijjvul4dvjq5r6snijjyt4d4qpfns6ljgxirzzzzzzzzzzzz/tunnels/ocid1.ipsectunnel.oc1.iad.aaaaaaaann2c5zhag4krr36jr7re3jwe6iojdsy5ewhe7wwwwwwwwwwwwwq/sharedSecret

Provider version: 4.123.0, released on 2023-05-31. This provider is 42 Update(s) behind to current.

Service: Core Ip Sec Connection Tunnel Management

Operation Name: UpdateIPSecConnectionTunnelSharedSecret

OPC request ID: 94fd785c3bcdbff8df26669f6ff3344e/0930FA367A448F3E94EC115C3E538834/F34827D1C00541B999999999999365C

  with oci_core_ipsec_connection_tunnel_management.tunnel[1],
  on main.tf line 90, in resource "oci_core_ipsec_connection_tunnel_management" "tunnel" 
  90: resource "oci_core_ipsec_connection_tunnel_management" "tunnel" {
 

```