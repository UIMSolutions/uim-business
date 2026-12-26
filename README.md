# uim-business

**Retired legacy package — active development has moved to the maintained UIM and Neko repositories.** Do not introduce this as a new dependency.

The selected domain migrations have been merged into the maintained repositories:

- [uim-domains — PR #48](https://github.com/UIMSolutions/uim-domains/pull/48): reusable country/currency/email and document/identity-domain ownership.
- [neko-erp — PR #22](https://github.com/UIMSolutions/neko-erp/pull/22): CRM pipeline, billing calculation draft, existing partner and sales structures.
- [uim-foundation](https://github.com/UIMSolutions/uim-foundation) and [uim-framework](https://github.com/UIMSolutions/uim-framework): existing typed identifiers, EMF and infrastructure rather than legacy CRUD mixins.

See [MIGRATION.md](MIGRATION.md) for all 100 source modules, pinned audit revisions, successful CI and known limitations. Remaining functional implementation work is tracked in [Neko ERP issue #23](https://github.com/UIMSolutions/neko-erp/issues/23). Preserve this repository as a historical archive; source history remains available for unresolved requirements. Production workflow equivalence is not asserted.
