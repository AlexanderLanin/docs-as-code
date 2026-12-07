# PlantUML layout comparison: other

- PlantUML nightly: `1.2026.11beta1 / aa7cd64`
- PlantUML release: `1.2026.10 / a00edda`
- Diagrams found: 1481
- Compared: 234
- Left out, every variant paints the same picture: 0
- Left out, no variant can render it: 127
- Left out, nothing to get wrong: 1120

## Totals

| Variant | ok | failed | timeout | time | edges | orthogonal | crossings | label overlaps | median area / graphviz |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| graphviz | 232 | 2 | 0 | 308 s | 2645 | 478 | 4408 | 2 | 1.00 |
| smetana | 233 | 1 | 0 | 326 s | 2596 | 466 | 5118 | 0 | 0.87 |
| smetana-release | 234 | 0 | 0 | 323 s | 2608 | 470 | 7966 | 0 | 0.87 |

## Diagram by diagram against graphviz

Sums are dominated by a few large diagrams. This counts diagrams instead.

| Variant | Number | fewer | same | more |
| --- | --- | --- | --- | --- |
| smetana | crossings | 40 | 176 | 15 |
| smetana | label overlaps | 2 | 229 | 0 |
| smetana-release | crossings | 40 | 167 | 25 |
| smetana-release | label overlaps | 2 | 230 | 0 |

## Per repository

Per variant: not rendered / crossings / label overlaps.

| Repository | diagrams | graphviz | smetana | smetana-release |
| --- | --- | --- | --- | --- |
| baselibs | 9 | 0 / 35 / 0 | 0 / 36 / 0 | 0 / 38 / 0 |
| baselibs_rust | 3 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| communication | 36 | 0 / 445 / 0 | 0 / 450 / 0 | 0 / 459 / 0 |
| config_management | 6 | 0 / 11 / 0 | 0 / 13 / 0 | 0 / 12 / 0 |
| crypto | 14 | 0 / 117 / 0 | 0 / 105 / 0 | 0 / 105 / 0 |
| inc_security_crypto | 6 | 0 / 8 / 0 | 0 / 8 / 0 | 0 / 8 / 0 |
| inc_someip_gateway | 6 | 0 / 9 / 0 | 0 / 9 / 0 | 0 / 11 / 0 |
| lifecycle | 20 | 0 / 9 / 0 | 0 / 4 / 0 | 0 / 6 / 0 |
| logging | 29 | 0 / 3644 / 2 | 0 / 4380 / 0 | 0 / 7204 / 0 |
| persistency | 2 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| time | 19 | 0 / 14 / 0 | 1 / 13 / 0 | 0 / 13 / 0 |
| tooling | 84 | 2 / 116 / 0 | 0 / 100 / 0 | 0 / 110 / 0 |

## Rendered by graphviz only (1)

| Diagram | Variant | Status |
| --- | --- | --- |
| time/score/time/docs/detailed_design/_assets/class_overview.puml | smetana | crash |

## Diagrams to look at first

Where smetana is worse than graphviz.

Per variant: crossings / label overlaps / size.

| Diagram | graphviz | smetana | smetana-release |
| --- | --- | --- | --- |
| logging/docs/components/datarouter/detailed_design/_assets/datarouter_units.puml | 589 / 0 / 563×4542 | 1116 / 0 / 563×3783 | 2134 / 0 / 563×3785 |
| logging/score/datarouter/doc/design/uml/datarouter_units.puml | 589 / 0 / 563×4542 | 1116 / 0 / 563×3783 | 2134 / 0 / 563×3785 |
| time/score/time/docs/detailed_design/_assets/class_overview.puml | 0 / 0 / 1677×1248 | crash | 0 / 0 / 2090×1161 |
| communication/score/message_passing/dependability/software_architectural_design/static_design.puml | 54 / 0 / 1546×956 | 103 / 0 / 1134×798 | 110 / 0 / 1160×798 |
| tooling/validation/ai_checker/_assets/deployment_diagram.puml | 5 / 0 / 1422×981 | 10 / 0 / 1301×905 | 6 / 0 / 1831×905 |
| config_management/score/config_management/config_daemon/detailed_design/assets/component_view.puml | 10 / 0 / 1153×1197 | 13 / 0 / 810×629 | 12 / 0 / 810×629 |
| communication/score/mw/com/design/skeleton_proxy/skeleton_binding_model.puml | 8 / 0 / 3123×1921 | 10 / 0 / 4128×1716 | 12 / 0 / 3995×1716 |
| baselibs/score/mw/log/docs/detailed_design/_assets/non_verbose_logging_static.puml | 8 / 0 / 1803×811 | 9 / 0 / 1755×749 | 9 / 0 / 1624×749 |
| communication/score/mw/com/impl/bindings/lola/dependability/event_data_control/lola_event_allocate_activity.puml | 0 / 0 / 635×671 | 1 / 0 / 620×662 | 0 / 0 / 636×662 |
| communication/score/mw/com/impl/bindings/lola/dependability/event_data_control/shared_mem_layout_classdiagram.puml | 7 / 0 / 3709×1669 | 8 / 0 / 3570×1513 | 9 / 0 / 3587×1513 |
| crypto/score/crypto/src/daemon/mediator/docs/architecture/mediator_composition.puml | 34 / 0 / 1881×1120 | 35 / 0 / 1562×945 | 35 / 0 / 1562×945 |
| crypto/score/crypto/src/daemon/mediator/docs/architecture/mediator_overview.puml | 0 / 0 / 1342×617 | 1 / 0 / 1233×549 | 1 / 0 / 1233×549 |
| crypto/score/crypto/src/ipc/message_passing_adapter/docs/architecture/message_passing_adapter_architecture.puml | 2 / 0 / 1346×1067 | 3 / 0 / 1190×846 | 3 / 0 / 1190×846 |
| inc_someip_gateway/score/socom/docs/design/models/state_diagram_service_state.puml | 0 / 0 / 901×258 | 1 / 0 / 839×224 | 1 / 0 / 839×224 |
| tooling/plantuml/parser/integration_test/component_diagram/package_component_interface_binding/package_component_interface_binding.puml | 0 / 0 / 262×255 | 1 / 0 / 285×197 | 0 / 0 / 261×194 |
| tooling/plantuml/parser/integration_test/component_diagram/package_seooc_interface_binding/package_seooc_interface_binding.puml | 0 / 0 / 240×255 | 1 / 0 / 280×197 | 0 / 0 / 239×194 |
| communication/score/mw/com/rust/design/field_trait_diagram.puml | 0 / 0 / 1870×995 | 0 / 0 / 1905×1127 | 0 / 0 / 1905×1127 |
| crypto/score/crypto/src/ipc/message_passing_adapter/docs/detailed_design/message_passing_adapter_server_state_machines.puml | 7 / 0 / 3449×3201 | 5 / 0 / 3444×3351 | 8 / 0 / 3754×2833 |
| tooling/plantuml/parser/integration_test/component_diagram/arrow_lollipop/arrow_lollipop.puml | 0 / 0 / 544×187 | 0 / 0 / 513×202 | 0 / 0 / 513×202 |
| tooling/bazel/rules/rules_score/docs/_assets/safety_analysis_linkage.puml | 5 / 0 / 1730×832 | 0 / 0 / 1722×845 | 0 / 0 / 1722×845 |
| tooling/bazel/rules/rules_score/examples/seooc/design/static_design.puml | 1 / 0 / 568×151 | 1 / 0 / 518×166 | 1 / 0 / 518×166 |

All diagrams side by side: `../index.html`.
