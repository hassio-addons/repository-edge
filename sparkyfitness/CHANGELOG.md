- ⬆️ Update SparkyFitness to v1.14.1 (#3)

* ⬆️ Update SparkyFitness to v1.14.1

* 🔨 Prepare the app for SparkyFitness 1.14.1

- Install the PostgreSQL contrib package, for the unaccent extension
- Refresh the Ingress patch, and cover Huawei, COROS and challenge invites
- Drop remembered sign-ins after restoring a stored backup as well
- Let SparkyFitness answer the addresses AI clients look for a sign-in at
- Give the app time to stop cleanly

---------

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
Co-authored-by: Franck Nijhof <git@frenck.dev>
