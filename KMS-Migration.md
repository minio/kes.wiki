This guide explains some concepts and best practices about migrating keys stored at the KMS.

1. [**Concepts**](#concepts)

```
                      ╔═══════════════════════════════════════════════╗
                      ║                               ┌───────────┐   ║
                      ║                      ╭────────┤   KMS 1   │   ║
┌────────────┐        ║  ┌────────────┐      │        └───────────┘   ║
│ KES Client ├────────╫──┤ KES Server ├──────┤⇅                       ║
└────────────┘        ║  └────────────┘      ┊        ┌───────────┐   ║
                      ║                      ╰┄┄┄┄┄┄┄┄┤   KMS 2   │   ║
                      ║                               └───────────┘   ║                  
                      ╚═══════════════════════════════════════════════╝
```

***

### Concepts

In general, a KES server is connected to a KMS which acts as persistent and secure key store.
The KES server stores all master keys at the KMS. However, sometimes it is necessary to move
from one KMS instance to another one - for instance when moving from a cloud service to a on-prem
solution. In such a case, some or all master keys must be migrated to the new KMS instance. While
it may be possible to do that manually with KMS-specific tooling we don't recommend doing such a
migration by hand.

Migrating the master keys is a very critical operation. Migrating individual keys by hand increases
the risk of exposing or loosing a master key. Therefore, the KES CLI provides a migration tool:
```
$ kes tool migrate --help
Usage:
    kes tool migrate [options] [<pattern>]

Options:
    --from <PATH>          Path to the configuration file of the server that
                           should be migrated
    --to   <PATH>          Path to the configuration file of the server that
                           is the migration target

    -f, --force            Migrate keys even if a key with the same name exists
                           at the target. The existing keys will be deleted

    --merge                Merge the source into the target by only migrating
                           those keys that do not exist at the target

    -q, --quiet            Don't print migration progress and statistics.
    -h, --help             Show list of command-line options

Migrate keys from one KMS to another KMS. The KMS access credentials are
taken from the KES config files specified via the --from and --to flags.

Both, the source and target KMS, must be reachable from the machine 
performing the migration.
```

The `migrate` command supports migrating master keys from an arbitrary KMS instance
to another arbitrary KMS instance. For instance, it can migrate a Hashicorp Vault instance
to another Hashicorp Vault instance. However, it can also migrate a Hashcorp Vault instance
to e.g. AWS SecretsManager and vice versa. So, the KMS instances don't need to be of the
same type.

There is one important restriction, though. The `migrate` command has to have direct access to
both KMS instances at the same time. For instance, given that the source KMS is running at 
`A` and the target KMS is running at `B` then the `migrate` command needs to be run at `C` which
can directly access `A` as well as `B`:
```

A┌─────────────┐            B┌─────────────┐
 │    KMS 1    │             │    KMS 2    │  
 └──────┬──────┘             └──────┬──────┘
        │↓                          │↑
        └────────────┬──────────────┘
                    ↓│↑
             C┌──────┴──────┐
              │   migrate   │
              └─────────────┘
```