# Core invariants

Preserve immutable query snapshots, every hard-link directory entry and explicit coverage. SQLite is authoritative; derived caches must be discardable. Commit reconciliation and its event cursor together.

Avoid routine full-volume scans. Do not follow directory symlinks or hydrate cloud placeholders. Content work remains cancellable. Use synthetic fixtures. Keep unsafe code behind safe APIs and document safety invariants at the call site.
