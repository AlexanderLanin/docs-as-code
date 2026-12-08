# PlantUML layout comparison: other

- PlantUML nightly: `1.2026.11beta1 / 9529bad`
- PlantUML release: `1.2026.10 / a00edda`
- PlantUML fix/smetana-ortho-label-placement: `local build`
- Diagrams found: 1485
- Compared: 251
- Left out, every variant paints the same picture: 0
- Left out, no variant can render it: 127
- Left out, nothing to get wrong: 1107

## Totals

| Variant | ok | failed | timeout | time | edges | orthogonal | crossings | text overlaps | far labels | median area / graphviz |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| graphviz | 249 | 2 | 0 | 327 s | 2805 | 483 | 1618 | 26 | 57 (4%) | 1.00 |
| smetana-local | 251 | 0 | 0 | 334 s | 2763 | 446 | 3709 | 36 | 56 (4%) | 0.87 |
| smetana | 251 | 0 | 0 | 324 s | 2763 | 446 | 3709 | 36 | 56 (4%) | 0.87 |
| smetana-release | 251 | 0 | 0 | 345 s | 2766 | 473 | 3506 | 69 | 61 (4%) | 0.85 |

## Diagram by diagram against graphviz

Sums are dominated by a few large diagrams. This counts diagrams instead.

| Variant | Number | fewer | same | more |
| --- | --- | --- | --- | --- |
| smetana-local | crossings | 31 | 199 | 19 |
| smetana-local | text overlaps | 16 | 204 | 29 |
| smetana-local | far labels | 7 | 236 | 6 |
| smetana | crossings | 31 | 199 | 19 |
| smetana | text overlaps | 16 | 204 | 29 |
| smetana | far labels | 7 | 236 | 6 |
| smetana-release | crossings | 32 | 191 | 26 |
| smetana-release | text overlaps | 9 | 197 | 43 |
| smetana-release | far labels | 7 | 232 | 10 |

## Diagram by diagram: smetana-local against smetana

| Variant | Number | fewer | same | more |
| --- | --- | --- | --- | --- |
| smetana-local | crossings | 0 | 251 | 0 |
| smetana-local | text overlaps | 0 | 251 | 0 |
| smetana-local | far labels | 0 | 251 | 0 |

## Per repository

Per variant: not rendered / crossings / text overlaps.

| Repository | diagrams | graphviz | smetana-local | smetana | smetana-release |
| --- | --- | --- | --- | --- | --- |
| baselibs | 9 | 0 / 24 / 0 | 0 / 25 / 0 | 0 / 25 / 0 | 0 / 28 / 0 |
| baselibs_rust | 3 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| communication | 36 | 0 / 368 / 1 | 0 / 404 / 3 | 0 / 404 / 3 | 0 / 398 / 14 |
| config_management | 6 | 0 / 7 / 0 | 0 / 9 / 0 | 0 / 9 / 0 | 0 / 9 / 0 |
| crypto | 14 | 0 / 105 / 1 | 0 / 98 / 0 | 0 / 98 / 0 | 0 / 98 / 2 |
| inc_security_crypto | 6 | 0 / 6 / 0 | 0 / 5 / 0 | 0 / 5 / 0 | 0 / 5 / 0 |
| inc_someip_gateway | 6 | 0 / 9 / 0 | 0 / 8 / 0 | 0 / 8 / 0 | 0 / 10 / 1 |
| lifecycle | 20 | 0 / 7 / 0 | 0 / 4 / 1 | 0 / 4 / 1 | 0 / 4 / 1 |
| logging | 29 | 0 / 982 / 10 | 0 / 3052 / 0 | 0 / 3052 / 0 | 0 / 2838 / 0 |
| persistency | 2 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| time | 19 | 0 / 14 / 0 | 0 / 13 / 0 | 0 / 13 / 0 | 0 / 13 / 0 |
| tooling | 101 | 2 / 96 / 14 | 0 / 91 / 32 | 0 / 91 / 32 | 0 / 103 / 51 |

## Rendered by graphviz only (0)

## Diagrams to look at first

Where smetana-local is worse than graphviz.

Per variant: crossings / text overlaps / size.

| Diagram | graphviz | smetana-local | smetana | smetana-release |
| --- | --- | --- | --- | --- |
| logging/docs/components/datarouter/detailed_design/_assets/datarouter_units.puml | 241 / 3 / 563×4542 | 793 / 0 / 563×3783 | 793 / 0 / 563×3783 | 907 / 0 / 563×3785 |
| logging/score/datarouter/doc/design/uml/datarouter_units.puml | 241 / 3 / 563×4542 | 793 / 0 / 563×3783 | 793 / 0 / 563×3783 | 907 / 0 / 563×3785 |
| logging/docs/components/mw_log/detailed_design/_assets/verbose_logging_static.puml | 212 / 1 / 544×4202 | 704 / 0 / 544×3425 | 704 / 0 / 544×3425 | 487 / 0 / 544×3430 |
| logging/score/mw/log/design/backend/datarouter_backend/verbose_logging_static.puml | 212 / 1 / 544×4202 | 704 / 0 / 544×3425 | 704 / 0 / 544×3425 | 487 / 0 / 544×3430 |
| communication/score/message_passing/dependability/software_architectural_design/static_design.puml | 38 / 0 / 1546×956 | 79 / 0 / 1148×905 | 79 / 0 / 1148×905 | 74 / 11 / 1160×798 |
| config_management/score/config_management/config_daemon/detailed_design/assets/component_view.puml | 6 / 0 / 1153×1197 | 9 / 0 / 948×693 | 9 / 0 / 948×693 | 9 / 0 / 810×629 |
| tooling/validation/ai_checker/_assets/deployment_diagram.puml | 5 / 0 / 1422×981 | 8 / 0 / 1301×948 | 8 / 0 / 1301×948 | 5 / 0 / 1831×905 |
| communication/score/mw/com/design/skeleton_proxy/skeleton_binding_model.puml | 8 / 0 / 3123×1921 | 10 / 0 / 4128×1716 | 10 / 0 / 4128×1716 | 12 / 0 / 3995×1716 |
| tooling/bazel/rules/rules_score/examples/seooc/design/static_design.puml | 1 / 0 / 568×151 | 1 / 2 / 518×166 | 1 / 2 / 518×166 | 1 / 2 / 518×166 |
| communication/score/mw/com/dependability/architectural_design/static_design/public_api.puml | 213 / 0 / 15797×1344 | 215 / 0 / 15177×1291 | 215 / 0 / 15177×1291 | 214 / 0 / 15177×1291 |
| communication/score/mw/com/impl/bindings/lola/dependability/event_data_control/shared_mem_layout_classdiagram.puml | 5 / 0 / 3581×1653 | 7 / 0 / 3464×1497 | 7 / 0 / 3464×1497 | 6 / 0 / 3464×1497 |
| logging/docs/components/datarouter/detailed_design/_assets/detail-ipc.puml | 4 / 1 / 1143×370 | 6 / 0 / 1120×359 | 6 / 0 / 1120×359 | 2 / 0 / 1120×359 |
| logging/score/datarouter/doc/design/uml/detail-ipc.puml | 4 / 1 / 1143×370 | 6 / 0 / 1120×359 | 6 / 0 / 1120×359 | 2 / 0 / 1120×359 |
| tooling/bazel/rules/rules_score/docs/_assets/SeoocExample_StaticDesign.puml | 1 / 0 / 693×334 | 0 / 2 / 620×316 | 0 / 2 / 620×316 | 0 / 2 / 605×279 |
| tooling/plantuml/parser/integration_test/component_diagram/package_component_interface_binding/package_component_interface_binding.puml | 0 / 0 / 262×255 | 1 / 1 / 285×197 | 1 / 1 / 285×197 | 0 / 1 / 261×194 |
| tooling/plantuml/parser/integration_test/component_diagram/package_seooc_interface_binding/package_seooc_interface_binding.puml | 0 / 0 / 240×255 | 1 / 1 / 280×197 | 1 / 1 / 280×197 | 0 / 1 / 239×194 |
| baselibs/score/mw/log/docs/detailed_design/_assets/backend_registration_component_diagram.puml | 16 / 0 / 2135×1523 | 17 / 0 / 1937×1430 | 17 / 0 / 1937×1430 | 17 / 0 / 1937×1430 |
| communication/score/mw/com/design/skeleton_proxy/proxy_binding_model.puml | 5 / 0 / 4017×3465 | 5 / 1 / 3822×3380 | 5 / 1 / 3822×3380 | 6 / 1 / 3817×3380 |
| communication/score/mw/com/impl/bindings/lola/dependability/event_data_control/lola_event_allocate_activity.puml | 0 / 0 / 635×671 | 1 / 0 / 620×662 | 1 / 0 / 620×662 | 0 / 0 / 636×662 |
| communication/score/mw/com/impl/configuration/dependability/structural_view_refactored.puml | 8 / 0 / 4119×1095 | 9 / 0 / 3938×1064 | 9 / 0 / 3938×1064 | 8 / 0 / 3938×1064 |
| communication/score/someip/dependability/architectural_design/static_design/overall.puml | 36 / 1 / 1331×961 | 35 / 2 / 1201×869 | 35 / 2 / 1201×869 | 33 / 2 / 983×822 |
| lifecycle/docs/features/lifecycle/architecture/_assets/external_monitoring_static.puml | 0 / 0 / 693×129 | 0 / 1 / 628×137 | 0 / 1 / 628×137 | 0 / 1 / 628×137 |
| tooling/bazel/rules/rules_score/test/artifacts/dependable_element/clickable/interface_overview.puml | 0 / 0 / 256×234 | 0 / 1 / 227×241 | 0 / 1 / 227×241 | 0 / 1 / 227×241 |
| tooling/plantuml/parser/integration_test/class_diagram/class_diagram_positive/class_diagram_positive.puml | 2 / 0 / 1566×1150 | 3 / 0 / 1453×1157 | 3 / 0 / 1453×1157 | 3 / 0 / 1453×1157 |
| tooling/plantuml/parser/integration_test/component_diagram/binding_sources/input.puml | 4 / 0 / 1064×729 | 5 / 0 / 808×730 | 5 / 0 / 808×730 | 6 / 0 / 747×605 |
| tooling/plantuml/parser/integration_test/component_diagram/port_directional_interface_binding/port_directional_interface_binding.puml | 0 / 0 / 355×334 | 0 / 1 / 291×252 | 0 / 1 / 291×252 | 0 / 1 / 247×252 |
| tooling/validation/core/integration_test/component_internal_api/negative_interface_missing_from_internal_api/component_diagram.puml | 0 / 0 / 375×290 | 0 / 1 / 329×277 | 0 / 1 / 329×277 | 0 / 1 / 329×277 |
| tooling/validation/core/integration_test/component_internal_api/negative_interface_missing_from_internal_api_with_suggestion/component_diagram.puml | 0 / 0 / 375×290 | 0 / 1 / 329×277 | 0 / 1 / 329×277 | 0 / 1 / 329×277 |
| tooling/validation/core/integration_test/component_internal_api/positive_interface_match/component_diagram.puml | 0 / 0 / 375×290 | 0 / 1 / 329×277 | 0 / 1 / 329×277 | 0 / 1 / 329×277 |
| tooling/validation/core/integration_test/component_model/negative_duplicate_unit_alias_casefolded/component_diagram.puml | 0 / 0 / 378×291 | 0 / 1 / 333×278 | 0 / 1 / 333×278 | 0 / 1 / 333×278 |

All diagrams side by side: `../index.html`.
