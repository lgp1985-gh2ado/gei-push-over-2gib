# One Git push exceeds 2 GiB

Twenty-two consecutive commits each add one independent 98 MiB incompressible Git blob. Every commit is below 2 GiB and every file below 100 MiB; the combined transfer pack exceeds 2 GiB. Azure Repos is seeded incrementally. For a direct Git test, push main in one operation to an empty disposable GitHub repository. GEI controls how it sends data, so its result may differ.

This repository contains synthetic data only. It is a source fixture, not a record of a migration result.

[Documented migration limits](https://docs.github.com/en/migrations/using-github-enterprise-importer/ado/understand-migrations-from-azure-devops-to-github#limitations-on-migrated-data)
