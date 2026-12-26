# Retirement inventory: uim-business

**Status: selected domain migrations merged; final retirement verification in progress.**

Source baseline: [master 2d761bfc](https://github.com/UIMSolutions/uim-business/tree/2d761bfc21caedabecf93066f8633f996f63887b). The inventory covers all 100 D modules and the DUB manifest. The old package depended on sibling source trees and vibe-d 0.9.5. Much of its content consists of generic CRUD mixin skeletons and commented field notes. Do not copy old UUID-only/global repositories, incomplete GET/exists methods, or unscoped REST interfaces into the maintained architecture.

## Merged destinations

- [UIM Domains #48](https://github.com/UIMSolutions/uim-domains/pull/48) — merged as `7935e26eca4238cf86a6500a1576008761eda64b`. CountryCode, tests and reusable-model consolidation. All eight PR workflows passed.
- [Neko ERP #22](https://github.com/UIMSolutions/neko-erp/pull/22) — merged as `bc8e08a16192efec6667be1a0ec207258b77cbe0`. Lead, Opportunity, calculation-only InvoiceDraft, shared operational currency policy and regression tests. Kernel and UIM candidate PR workflows passed.
- Foundation and Framework: reuse current typed identifiers, EMF, entity/service/repository infrastructure. No additional generic legacy code is required in this batch.

All relevant pre-merge main workflows also passed. Post-merge main CI and consumer checks are separate gates.

## Dependency and source audit

105 DUB manifests/selection files from UIM Foundation (17), Framework (18), Domains (18), Developer (1), Neko ERP (2), Neko Platform (3), Neko Data Foundation (1), vibe-odata (6), vibe-desktop (37), and bwi-pfm (2, formerly cloud-pfm) were checked at the inspected revisions. None contained a literal `uim-business` or `uim.business` reference. Neko AI Foundation then had no DUB manifest. No identical D blob was found in the prior tree comparison of Foundation, Framework, Domains, ERP and Platform.

This is not proof of zero source-level consumers. GitHub code search failed to find a known control match in the legacy repository, so repository-wide import search remains inconclusive. External DUB consumers, old branches/deployments and unrelated legacy repositories have not been exhaustively checked.

## Module-level disposition

ADAPTED means selected useful concepts migrated into merged successor code, not API or feature equivalence. EXISTING/REPLACED means an existing bounded-context owner supplies a replacement concept, not a drop-in adapter. REFERENCE marks design notes/unfinished behaviour to preserve in history. RETIRE marks a legacy facade or empty shell.

| Legacy module (relative to source/uim/business) | Destination | Disposition |
| --- | --- | --- |
| `base/entities.d` | UIM Framework / Domains | REPLACED — existing contracts; legacy unscoped CRUD is incomplete |
| `base/entity.d` | UIM Framework / Domains | REPLACED — existing contracts; legacy unscoped CRUD is incomplete |
| `base/package.d` | UIM Framework / Domains | RETIRE — old import facade; target modules use their own package layout |
| `common/address.d` | UIM Domains / ERP CRM | EXISTING — reusable value objects or partner details, no active business methods |
| `common/contact.d` | UIM Domains / ERP CRM | EXISTING — reusable value objects or partner details, no active business methods |
| `common/country.d` | UIM Domains value objects | ADAPTED — CountryCode (PR #48) |
| `common/currency.d` | Domains / ERP Money | EXISTING — CurrencyCode and Money; shared currency policy (PR #22) |
| `common/email.d` | Domains value objects | EXISTING — EmailAddress |
| `common/package.d` | UIM Domains / ERP CRM | RETIRE — old import facade; target modules use their own package layout |
| `companies/company.d` | ERP CRM / IAM | EXISTING — partner and organization |
| `companies/organization.d` | ERP CRM / IAM | EXISTING — partner and organization |
| `companies/package.d` | ERP CRM / IAM | RETIRE — old import facade; target modules use their own package layout |
| `competitors/competitor.d` | ERP CRM | REFERENCE — empty class shell; competitor relation is future work |
| `competitors/package.d` | ERP CRM | RETIRE — old import facade; target modules use their own package layout |
| `crm/package.d` | ERP CRM | RETIRE — old import facade; target modules use their own package layout |
| `customers/customer.d` | ERP CRM | EXISTING — Customer / partner model |
| `customers/package.d` | ERP CRM | RETIRE — old import facade; target modules use their own package layout |
| `documents/category.d` | Domains Documents / ERP Files | EXISTING — document metadata, lifecycle and ACLs; legacy notes remain reference |
| `documents/document.d` | Domains Documents / ERP Files | EXISTING — document metadata, lifecycle and ACLs; legacy notes remain reference |
| `documents/package.d` | Domains Documents / ERP Files | RETIRE — old import facade; target modules use their own package layout |
| `ecm/package.d` | Domains Documents | RETIRE — old import facade; target modules use their own package layout |
| `folders/folder.d` | Domains Documents | EXISTING — folder and hierarchy |
| `folders/package.d` | Domains Documents | RETIRE — old import facade; target modules use their own package layout |
| `grundschutz/module_.d` | Security/compliance bounded context | REFERENCE — empty or commented sketch; not an implemented control |
| `grundschutz/package.d` | Security/compliance bounded context | RETIRE — old import facade; target modules use their own package layout |
| `grundschutz/riskanalysis/package.d` | Security/compliance bounded context | RETIRE — old import facade; target modules use their own package layout |
| `grundschutz/structure.d` | Security/compliance bounded context | REFERENCE — empty or commented sketch; not an implemented control |
| `invoices/frequency.d` | ERP Billing | REFERENCE — draft line/frequency metadata; no active calculations |
| `invoices/frequencydetail.d` | ERP Billing | REFERENCE — draft line/frequency metadata; no active calculations |
| `invoices/invoice.d` | ERP Billing | ADAPTED — InvoiceDraft for calculation only (PR #22); no issuance |
| `invoices/linetransaction.d` | ERP Billing | REFERENCE — draft line/frequency metadata; no active calculations |
| `invoices/package.d` | ERP Billing | RETIRE — old import facade; target modules use their own package layout |
| `leads/lead.d` | ERP CRM pipeline | ADAPTED — selected core fields and domain checks; remaining vendor-specific metadata reference |
| `leads/package.d` | ERP CRM pipeline | RETIRE — old import facade; target modules use their own package layout |
| `mixins.d` | Foundation / Framework / Domains | REPLACED — no global DBUSObject/DBUSStore or copied string mixins |
| `models/attclass.d` | Foundation / Framework EMF | REPLACED — modelling skeletons; no domain behaviour to copy |
| `models/attribute.d` | Foundation / Framework EMF | REPLACED — modelling skeletons; no domain behaviour to copy |
| `models/objclass.d` | Foundation / Framework EMF | REPLACED — modelling skeletons; no domain behaviour to copy |
| `models/package.d` | Foundation / Framework EMF | RETIRE — old import facade; target modules use their own package layout |
| `object_.d` | Foundation / Framework / Domains | REPLACED — no global DBUSObject/DBUSStore or copied string mixins |
| `opportunities/lines/package.d` | ERP CRM pipeline | RETIRE — old import facade; target modules use their own package layout |
| `opportunities/lines/resourcecategory.d` | ERP CRM pipeline | REFERENCE — line/price placeholders and field notes |
| `opportunities/lines/transactions/package.d` | ERP CRM pipeline | RETIRE — old import facade; target modules use their own package layout |
| `opportunities/lines/transactions/transaction.d` | ERP CRM pipeline | REFERENCE — line/price placeholders and field notes |
| `opportunities/opportunity.d` | ERP CRM pipeline | ADAPTED — Opportunity core fields (PR #22) |
| `opportunities/package.d` | ERP CRM pipeline | RETIRE — old import facade; target modules use their own package layout |
| `opportunities/pricelist.d` | ERP CRM pipeline | REFERENCE — line/price placeholders and field notes |
| `orders/lines/package.d` | ERP Sales / PIM | RETIRE — old import facade; target modules use their own package layout |
| `orders/lines/resourcecategory.d` | ERP Sales / PIM | EXISTING — orders, product/price model; commented line metadata reference-only |
| `orders/lines/transactions/category.d` | ERP Sales / PIM | EXISTING — orders, product/price model; commented line metadata reference-only |
| `orders/lines/transactions/classification.d` | ERP Sales / PIM | EXISTING — orders, product/price model; commented line metadata reference-only |
| `orders/lines/transactions/package.d` | ERP Sales / PIM | RETIRE — old import facade; target modules use their own package layout |
| `orders/lines/transactions/transaction.d` | ERP Sales / PIM | EXISTING — orders, product/price model; commented line metadata reference-only |
| `orders/order.d` | ERP Sales / PIM | EXISTING — orders, product/price model; commented line metadata reference-only |
| `orders/package.d` | ERP Sales / PIM | RETIRE — old import facade; target modules use their own package layout |
| `orders/pricelist.d` | ERP Sales / PIM | EXISTING — orders, product/price model; commented line metadata reference-only |
| `orders/product.d` | ERP Sales / PIM | EXISTING — orders, product/price model; commented line metadata reference-only |
| `organization/department.d` | ERP IAM / CRM | EXISTING — organization; department scope needs explicit requirements |
| `organization/package.d` | ERP IAM / CRM | RETIRE — old import facade; target modules use their own package layout |
| `package.d` | Foundation / Framework / Domains | RETIRE — old import facade; target modules use their own package layout |
| `products/package.d` | ERP PIM | RETIRE — old import facade; target modules use their own package layout |
| `products/product.d` | ERP PIM | EXISTING — product; vendor-specific fields remain reference |
| `projects/approval.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/package.d` | Future ERP Project/PSA context | RETIRE — old import facade; target modules use their own package layout |
| `projects/parameter.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/parameterpricelist.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/pricelist.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/project.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/serviceapproval.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/team.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/teammembersignup.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `projects/transactioncategory.d` | Future ERP Project/PSA context | REFERENCE — entity shells and field notes, no executable project rules |
| `quotes/lines/analyticsbreakdown.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/lines/invoiceschedule.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/lines/package.d` | ERP Sales Quotations | RETIRE — old import facade; target modules use their own package layout |
| `quotes/lines/resourcecategory.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/lines/scheduleofvalue.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/lines/transactions/category.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/lines/transactions/classification.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/lines/transactions/package.d` | ERP Sales Quotations | RETIRE — old import facade; target modules use their own package layout |
| `quotes/lines/transactions/transaction.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/package.d` | ERP Sales Quotations | RETIRE — old import facade; target modules use their own package layout |
| `quotes/pricelist.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/product.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `quotes/quote.d` | ERP Sales Quotations | EXISTING — quotations and lifecycle; project-specific line data is reference |
| `sales/invoice.d` | ERP Billing | ADAPTED — InvoiceDraft for calculation only (PR #22); no issuance |
| `sales/order.d` | ERP Sales | EXISTING — existing order model |
| `sales/package.d` | ERP Sales | RETIRE — old import facade; target modules use their own package layout |
| `security/group.d` | Domains identity / ERP IAM / Platform IAM | REPLACED — do not transplant unscoped generic CRUD or identity data fields |
| `security/package.d` | Domains identity / ERP IAM / Platform IAM | RETIRE — old import facade; target modules use their own package layout |
| `security/right.d` | Domains identity / ERP IAM / Platform IAM | REPLACED — do not transplant unscoped generic CRUD or identity data fields |
| `security/user.d` | Domains identity / ERP IAM / Platform IAM | REPLACED — existing IAM and tenant checks; sensitive data and legacy module-scope mixins not copied |
| `services/package.d` | ERP PIM / Platform service catalogue | RETIRE — old import facade; target modules use their own package layout |
| `services/service.d` | ERP PIM / Platform service catalogue | REFERENCE — distinguish business services and platform services before implementing |
| `store.d` | Foundation / Framework / Domains | REPLACED — no global DBUSObject/DBUSStore or copied string mixins |
| `support/package.d` | Future ERP Support | RETIRE — old import facade; target modules use their own package layout |
| `tasks/dependency.d` | Future ERP Project/Task context | REFERENCE — task/approval metadata; no active workflow |
| `tasks/package.d` | Future ERP Project/Task context | RETIRE — old import facade; target modules use their own package layout |
| `tasks/statususer.d` | Future ERP Project/Task context | REFERENCE — task/approval metadata; no active workflow |
| `tasks/task.d` | Future ERP Project/Task context | REFERENCE — task/approval metadata; no active workflow |

## Remaining gates

- Validate destination main CI for the exact merged revisions, and later published package consumers.
- Review actual source-level/deployment/external consumers before retirement.
- Track production CRM pipeline and billing separately: authorization, tenant scope, reference integrity, storage, lifecycle, audit, import, invoice number/tax/payment semantics. The new domain-only models are deliberately not production workflows.
- Decide whether project/PSA, task, competitor or vendor-specific metadata requirements are still needed. Do not transplant empty shells merely to retain names.
- Preserve the historical repository and license. Once the gates are met, mark consolidation complete and archive rather than irreversibly delete it.

This documentation change does not remove any code, release tag or test.
