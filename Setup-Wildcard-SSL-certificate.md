# Pre-Requisites
- You should have the bench installed
- Private IP mapped with Domain

# How To Setup?
Your setup should be configured for DNS Based multitenancy mode. By default, this mode is disabled. You can switch it on / off using the command,

```
bench config dns_multitenant on
```

After setting up DNS Multitenancy, run the command to generate Wildcard SSL

```
sudo bench setup wildcard-ssl erpnext.xyz --email test@example.com
```

While generating SSL certificate, the Let's Encrypt verifies the domain ownership. In ownership verification, the Certbot will share a text record to add to your DNS.

```
Please deploy a DNS TXT record under the name

_acme-challenge.erpnext.xyz with the following value:
J50GNXkhGmKCfn-0LQJcknVGtPEAQ_U_WajcLXgqWqo
```

## Note
By default, the bench requests certbot to generate the certificate for the wildcard domain as well as for the base domain. Thus the Certbot shares two text reccords.

You can escape base domain, while generating SSL certificate, using `--exclude-base-domain`
eg:
```
sudo bench setup wildcard-ssl erpnext.xyz --exclude-base-domain 
```
## How to check text record propagation over DNS?

As Certbot shares two text records against **_acme-challenge**, we need to verify first text record propagation before updating value for second text record.

You can use **dig** command to check text record propagation
eg:
```
dig -t TXT _acme-challenge.erpnext.xyz
```


