---
layout: post
title: Safer Autosigning (and another vulnerability fix)
date: 2026-12-08
github_username: binford2k
---

Happy Tuesday!
We have [another security release](https://github.com/OpenVoxProject/openvox-server/security/advisories/GHSA-rm4w-5jg9-ppj6) for an  attack that takes advantage of lax autosigning policies.

Go schedule an OpenVox server package update and restart, then come back and read about how to configure a safer form of autosign.
{: .alert .alert-warning }

Most of the vulnerabilities that we've patched in OpenVox over the last year have required a signed agent certificate to actually exploit.
This means that an attacker would need to do one of the following:
- compromise an existing trusted agent node
- trick an admin into signing a malicious certificate signing request
- rely on an infrastructure to have lax autosigning policies

As it turns out, a whole lot of infrastructures trust their DNS completely and rely on basic autosigning!
I'm here to convince you that policy-based autosigning is far more secure and can be almost as easy to use.

## The types of autosigning that OpenVox supports

If you don't configure autosigning, an administrator must manually approve each certificate request, either at the command line or via a console GUI like Foreman.
This can be very tedious, so many infrastructures configure the CA to automatically sign CSRs that meet various requirements.

### Naïve autosigning

The CA can be configured to sign all CSRs unconditionally by specifying `autosign = true`.
***Never do this***.
This relies on complete trust in your perimeter security and we haven't lived in a world in which that's remotely reasonable for many years.
See [Cloudflare's article on the Zero Trust model](https://www.cloudflare.com/learning/security/glossary/what-is-zero-trust/) for more information.
Even for test environments, you should take the time to specify `certname` patterns in `autosign.conf`.

### Basic autosigning

The most common form of autosign involves writing a list of certnames or certname patterns into the `autosign.conf`.
If an incoming CSR matches any of the rules and doesn't already exist, then it's automatically signed.
Remember that the certname is often the same as the agent node's FQDN, but it in fact can be set to any string.
This makes basic autosigning slightly better than naïve autosigning because it requires the attacker to guess a certname that will match a specified pattern and hasn't already been used.
This is often trivially easy to do, so we consider it to be effectively just naïve with extra steps.

### Policy based autosigning

If the file pointed to by the `autosign` configuration setting is executable, then OpenVox will run it against the incoming CSR and the exit code will indicate whether the certificate should be signed.
This means that you can write any rules you like to determine whether a CSR is valid and should be signed.
You might bake a pre-shared key into your provisioning pipeline and gate requests on that, you might connect to your CMDB, you might use JWT tokens.

## Autosign gem

For good reason, most of us don't want to be writing security critical tooling.
Instead, you can use the de facto standard [autosign](https://github.com/voxpupuli/autosign) gem.
It offers out-of-the-box CSR validation for both JWT tokens and pre-shared keys.
It also lets you chain your own script for custom workflows using the same API.

To configure it, you'd just specify the path to `autosign-validator` as your `autosign` setting in `puppet.conf` on the CA server.

```
puppet config set autosign $(which autosign-validator) --section server
```

Then generate a default config with a JWT secret in `/etc/autosign.conf`.

```
autosign config setup
```

Now this CA node can generate JWT tokens for new nodes.

```
autosign generate foo.example.com
```

If you'd prefer, you can copy the `autosign.conf` configuration to your provisioning pipeline.
Run the generator with the `--quiet` flag and redirect the output directly to `/etc/puppetlabs/puppet/csr_attributes.yaml` while building the new node.
As long as the JWT secret matches, your tokens will validate.
{: .alert .alert-info }

### Pre-shared keys

If generating tokens during provisioning is unwieldy and your security stance allows for it, then you can configure pre-shared keys as `challengePassword` entries for the CSR.
Add a config block into `/etc/autosign.conf` listing each token.

``` yaml
password_list:
  password: "hunter2"
  password: "CPE1704TKS"
```

If you use pre-shared keys, please remember to delete the `csr_attributes.yaml` file on the agent after it generates the CSR.
Otherwise, every node has the plain-text key allowing new CSRs to be autosigned, reducing your security profile to "weakest link" again.
{: .alert .alert-warning }

## More information

As you can now see, just a small bit of setup elevates your security model maturity and increases the complexity by an order of magnitude that a potential attacker must navigate to compromise your infrastructure.
We hope that this convinces you to move away from the built in naïve & basic autosigning capabilities.

The [autosign](https://github.com/voxpupuli/autosign) gem's repo has more usage and troubleshooting information.
