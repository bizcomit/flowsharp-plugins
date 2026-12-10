# Rules, data, expressions and references

JSON rules use recursive `all`/`any`/`not`, canonical operators, field/value, adjacent graph targets, explicit priority and default rules. Accepted operators and the existing normalizer describe current behavior without adding aliases. `evalMode: "js"` uses boolean JavaScript in the sandbox rather than a substituted JSON condition. An empty target means removal/noncreation of a rule rather than an invented destination.

Business data schema, forms and design schema differ. Output paths and Ask references must be declared; reserved runtime keys do not become business fields. Document fields require canonical references/configuration and publication checks, not an arbitrary attachment object.

The `data_forms` section lists the Data Schema options. Keep the base type when declaring `format` on a string, `enum` on a scalar, or `items.type` on a text or number list. Strict mode enforces these options on new writes.

To preview a form from the declared fields, use `preview_form_from_fields` or `POST /flows/:id/form-from-fields`. The `data_forms` contract describes the inputs and result. Preview requires `manage` access. Saving is a separate design operation.

Templates receive caller-specific context: `item.data`, item metadata and `flow.vars`/`global.vars` when supplied. `library` only exists when already provided; this contract adds no RAG or Library reads. Context is governed and field-specific: expressions supported in a Webhook body are not necessarily supported in URL/headers. Auto scripts receive `item` and explicit capabilities rather than a full Node environment. Return values and writes remain distinct in rules too.

Providers, assistants/presets, connectors, events, SOPs, users/teams and child flows resolve in the authorized tenant; never invent customer UUIDs/endpoints. Role, key scope when applicable, category/flow ACL, reference ownership and version state are separate checks. Portable secret variables are placeholders requiring target-side configuration. No policy, wizard prompts, credentials or real data are added to flow exports. Redaction markers do not prove execution readiness.
