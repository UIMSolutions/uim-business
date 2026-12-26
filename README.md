# uim-business

**Legacy package — consolidation in progress.** Do not introduce this as a new dependency.

The selected domain migrations have been merged into the maintained repositories:

- [uim-domains — PR #48](https://github.com/UIMSolutions/uim-domains/pull/48): reusable country/currency/email and document/identity-domain ownership.
- [neko-erp — PR #22](https://github.com/UIMSolutions/neko-erp/pull/22): CRM pipeline, billing calculation draft, existing partner and sales structures.
- [uim-foundation](https://github.com/UIMSolutions/uim-foundation) and [uim-framework](https://github.com/UIMSolutions/uim-framework): existing typed identifiers, EMF and infrastructure rather than legacy CRUD mixins.

See [MIGRATION.md](MIGRATION.md) for all 100 source modules, audited dependencies, merged revisions and remaining gates. Source history remains available for unresolved requirements. Migration completion and production workflow equivalence are not asserted.
