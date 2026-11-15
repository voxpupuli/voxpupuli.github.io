---
layout: post
title: Module best practices
date: 2026-12-28
summary: Preferred patterns for new and modernized Puppet modules, and the older patterns they replace.
---

These are the preferred patterns in new code and when modernizing existing
modules. Anything CI or the [lint plugins][lint-plugins] already enforce isn't
repeated here. See also the [pull request review guide](/docs/reviewing_pr/).

| Old | New |
| --- | --- |
| Plain `String` secrets | `Sensitive` |
| `include` for internal subclasses | `contain` |
| `String` everywhere | `String[1]`, [stdlib types][stdlib-types], `Enum`, ... |
| `inherits foo::params` | Module data in `data/` |
| `hiera()`, `hiera_hash()`, `hiera_array()` | Automatic parameter lookup |
| `Facter::Util::Resolution.exec`, `.which` | `Facter::Core::Execution.execute`, `.which` |
| Ruby functions in `lib/puppet/parser/functions/` | Namespaced functions in `functions/` or `lib/puppet/functions/` |
| `exec` with `curl` or `wget` | [puppet/archive][archive] |
| ERB templates | EPP templates with typed parameters |
| A parameter per config option | A `Hash` rendered with `stdlib::to_yaml` and friends |
| `create_resources()` | `each` |

## Secrets

Use `Sensitive` for passwords, tokens and keys. Only unwrap the value where
it's used, and wrap the result again:

```puppet
class foo (
  Sensitive[String[1]] $password,
) {
  file { $foo::config_file:
    ensure  => file,
    content => Sensitive(epp('foo/foo.conf.epp', {
      'password' => $password.unwrap,
    })),
  }
}
```

Users can convert plain Hiera values:

```yaml
lookup_options:
  foo::password:
    convert_to: 'Sensitive'
```

## contain instead of include

Use `contain` for subclasses so that ordering against `Class['foo']` applies
to everything inside it:

```puppet
class foo {
  contain foo::install
  contain foo::config
  contain foo::service

  Class['foo::install']
  -> Class['foo::config']
  ~> Class['foo::service']
}
```

Don't declare internal classes with `class { 'foo::config': ... }`. Let them
read `$foo::*` parameters directly, and mark them private:

```puppet
# @summary Manages the foo configuration
# @api private
class foo::config {
  assert_private()

  file { $foo::config_file:
    ensure => file,
  }
}
```

## Data types

Use the most specific type that fits, such as `Enum` with the values the
service accepts. Use `String[1]` rather than `String` unless an empty string is
valid. Put complex, reused structures in type aliases in `types/`.

## Data in modules instead of params.pp

Class parameters are looked up in Hiera automatically (`foo::package_name`),
so module data only needs a `hiera.yaml` in the module root:

```yaml
---
version: 5
defaults:
  datadir: 'data'
  data_hash: 'yaml_data'
hierarchy:
  - name: 'Operating system major release'
    path: '%{facts.os.name}-%{facts.os.release.major}.yaml'
  - name: 'Operating system'
    path: '%{facts.os.name}.yaml'
  - name: 'Operating system family'
    path: '%{facts.os.family}.yaml'
  - name: 'Common'
    path: 'common.yaml'
```

Put common and OS-specific values in `data/`:

```yaml
# data/common.yaml
---
foo::package_name: 'foo'
```

```yaml
# data/RedHat.yaml
---
foo::package_name: 'foo-server'
```

[openvox-strings][openvox-strings] 7.0+ documents defaults from the class
signature and the first static hierarchy file (usually `data/common.yaml`), but
not from OS-specific files. Describe those in the `@param` text:

```puppet
# @param package_name
#   Name of the package. Defaults to `foo` on Debian and `foo-server` on RedHat.
# @param config_dir
#   Configuration directory.
# @param config_file
#   Main configuration file.
class foo (
  String[1]            $package_name,
  Stdlib::Absolutepath $config_dir  = '/etc/foo',
  Stdlib::Absolutepath $config_file = "${config_dir}/foo.conf",
) {
  # ...
}
```

* Values derived from other parameters belong in the class, not in Hiera.
* Declare merge behavior for `Hash` and `Array` parameters with
  `lookup_options` in `data/common.yaml`:

  ```yaml
  ---
  lookup_options:
    foo::config:
      merge: deep
  ```

* Don't call `lookup()` or `hiera*()` in manifests.
* Removing `params.pp` is `backwards-incompatible` if anything references
  `$foo::params::*`.

## Custom facts

Use `Facter::Core::Execution.execute` and `.which` in custom facts. The
`Facter::Util::Resolution` methods are deprecated. Unlike `exec`, `execute`
raises on failure; pass `on_fail: nil` to keep the old behavior. See
[Cleaning up deprecation warnings][facter-deprecations].

## Namespaced functions

Write new functions in the Puppet language in `functions/`, or with the Ruby
API in `lib/puppet/functions/foo/`. Both are called as `foo::name`. Don't add
functions to `lib/puppet/parser/functions/`. Call stdlib functions by their
`stdlib::` names (see [stdlib 9][stdlib-9]).

## Avoid

* `defined()` depends on evaluation order. Offer a `manage_*` parameter
  instead.
* Resource collectors (`Package <| |>`) realize all matching virtual resources
  and can override attributes set by other modules.
* Raw `augeas` changes aren't validated until the agent runs, and depend on
  the installed lens. Manage the whole file if the module owns it,
  otherwise use `ini_setting`, `concat`, `file_line` or an
  [augeasproviders][augeasproviders] type.

## EPP instead of ERB

Declare typed parameters and pass values explicitly. Don't read class variables
or facts inside the template:

```epp
<%- |
  Stdlib::Port     $port,
  Array[String[1]] $listen,
| -%>
port = <%= $port %>
<% $listen.each |$address| { -%>
listen = <%= $address %>
<% } -%>
```

```puppet
file { $foo::config_file:
  ensure  => file,
  content => epp('foo/foo.conf.epp', {
    'port'   => $foo::port,
    'listen' => $foo::listen,
  }),
}
```

When converting an existing ERB template, keep the output identical to avoid
config changes and service restarts.

## Config hash instead of a parameter per option

For YAML, JSON or TOML config files, take a `Hash` and serialize it with
`stdlib::to_yaml`, `stdlib::to_json_pretty` or `stdlib::to_toml`. Users can
then set any upstream option without the module needing a new parameter:

```puppet
class foo (
  Hash[String[1], Any] $config = {},
) {
  file { $foo::config_file:
    ensure  => file,
    content => stdlib::to_yaml($config),
  }
}
```

## Iteration instead of create_resources

Iterate with `each` and pass the attributes with a splat:

```puppet
class foo (
  Stdlib::CreateResources $vhosts = {},
) {
  $vhosts.each |$vhost, $attributes| {
    foo::vhost { $vhost:
      * => $attributes,
    }
  }
}
```

## Acceptance tests

Add acceptance tests for new features and bug fixes where possible.
[voxpupuli-acceptance][acceptance] has a shared example that checks
idempotency:

```ruby
require 'spec_helper_acceptance'

describe 'foo' do
  it_behaves_like 'an idempotent resource' do
    let(:manifest) { 'include foo' }
  end

  describe service('foo') do
    it { is_expected.to be_enabled }
    it { is_expected.to be_running }
  end
end
```

See [how to run the tests][run-tests] to run them locally.

[acceptance]: https://github.com/voxpupuli/voxpupuli-acceptance
[archive]: https://github.com/voxpupuli/puppet-archive
[augeasproviders]: https://github.com/voxpupuli/puppet-augeasproviders_core
[facter-deprecations]: /blog/2026/09/08/cleaning-up-deprecation-warnings/
[lint-plugins]: https://github.com/voxpupuli/voxpupuli-puppet-lint-plugins
[openvox-strings]: https://github.com/voxpupuli/openvox-strings
[run-tests]: /docs/how_to_run_tests/#running-acceptance-tests
[stdlib-9]: /blog/2023/07/01/stdlib-9/
[stdlib-types]: https://github.com/puppetlabs/puppetlabs-stdlib/blob/main/REFERENCE.md#data-types
