# PlantUML layout comparison: ortho

- PlantUML nightly: `1.2026.11beta1 / aa7cd64`
- PlantUML release: `1.2026.10 / a00edda`
- Diagrams found: 65
- Compared: 57
- Left out, every variant paints the same picture: 0
- Left out, no variant can render it: 3
- Left out, nothing to get wrong: 5

## Totals

| Variant | ok | failed | timeout | time | edges | orthogonal | crossings | label overlaps | median area / graphviz |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| graphviz | 57 | 0 | 0 | 89 s | 1139 | 1107 | 448 | 2 | 1.00 |
| smetana-ortho | 57 | 0 | 0 | 103 s | 1121 | 1111 | 433 | 0 | 1.00 |
| smetana-release | 57 | 0 | 0 | 95 s | 1121 | 190 | 446 | 0 | 0.98 |

## Diagram by diagram against graphviz

Sums are dominated by a few large diagrams. This counts diagrams instead.

| Variant | Number | fewer | same | more |
| --- | --- | --- | --- | --- |
| smetana-ortho | crossings | 17 | 27 | 13 |
| smetana-ortho | label overlaps | 2 | 55 | 0 |
| smetana-release | crossings | 15 | 24 | 18 |
| smetana-release | label overlaps | 2 | 55 | 0 |

## Per repository

Per variant: not rendered / crossings / label overlaps.

| Repository | diagrams | graphviz | smetana-ortho | smetana-release |
| --- | --- | --- | --- | --- |
| baselibs | 10 | 0 / 108 / 0 | 0 / 84 / 0 | 0 / 88 / 0 |
| communication | 11 | 0 / 8 / 0 | 0 / 10 / 0 | 0 / 7 / 0 |
| config_management | 4 | 0 / 20 / 0 | 0 / 29 / 0 | 0 / 25 / 0 |
| crypto | 4 | 0 / 37 / 0 | 0 / 34 / 0 | 0 / 28 / 0 |
| diagnostics | 1 | 0 / 58 / 0 | 0 / 57 / 0 | 0 / 57 / 0 |
| inc_diagnostics | 1 | 0 / 58 / 0 | 0 / 57 / 0 | 0 / 57 / 0 |
| inc_security_crypto | 3 | 0 / 33 / 0 | 0 / 28 / 0 | 0 / 27 / 0 |
| itf | 2 | 0 / 4 / 0 | 0 / 4 / 0 | 0 / 4 / 0 |
| logging | 8 | 0 / 72 / 2 | 0 / 54 / 0 | 0 / 84 / 0 |
| time | 1 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| tooling | 12 | 0 / 50 / 0 | 0 / 76 / 0 | 0 / 69 / 0 |

## Rendered by graphviz only (0)

## Diagrams to look at first

Where smetana-ortho is worse than graphviz.

Per variant: crossings / label overlaps / size.

| Diagram | graphviz | smetana-ortho | smetana-release |
| --- | --- | --- | --- |
| tooling/bazel/rules/rules_score/docs/_assets/safety_analysis_doc_pipeline.puml | 40 / 0 / 1700×979 | 63 / 0 / 1770×1072 | 60 / 0 / 1770×1072 |
| config_management/score/config_management/config_daemon/detailed_design/calibration/assets/calibration_plugin_class_diagram.puml | 12 / 0 / 6682×2343 | 26 / 0 / 6479×2286 | 23 / 0 / 6479×2286 |
| communication/score/mw/service/design/static_design_proxy.puml | 0 / 0 / 1246×3604 | 4 / 0 / 1390×3267 | 2 / 0 / 1982×3267 |
| baselibs/score/filesystem/design/structure.puml | 2 / 0 / 3439×1669 | 6 / 0 / 3195×1486 | 7 / 0 / 4054×1486 |
| tooling/bazel/rules/rules_score/src/test_case_coverage/assets/component_diagram.puml | 4 / 0 / 1571×625 | 6 / 0 / 1970×590 | 3 / 0 / 1970×555 |
| tooling/bazel/rules/rules_score/docs/_assets/tooling_chain.puml | 1 / 0 / 2064×428 | 3 / 0 / 2167×417 | 2 / 0 / 2167×417 |
| baselibs/score/os/diagrams/osal_arch.puml | 6 / 0 / 1969×581 | 8 / 0 / 1824×532 | 13 / 0 / 1824×532 |
| crypto/score/crypto/src/ipc/message_passing_adapter/docs/detailed_design/message_passing_adapter_server_ownership.puml | 5 / 0 / 1745×1480 | 6 / 0 / 1787×1726 | 1 / 0 / 1822×1726 |
| baselibs/score/concurrency/design/structural_view.puml | 0 / 0 / 3633×1297 | 1 / 0 / 3419×1288 | 0 / 0 / 3475×1315 |
| baselibs/score/os/utils/qnx/resource_manager/detailed_design/ResourceManager_ClassDiagram.puml | 0 / 0 / 2733×1518 | 1 / 0 / 2615×1477 | 3 / 0 / 2615×1477 |
| communication/score/memory/shared/factory_resources/dependability/class_diagram_factory_resources.puml | 4 / 0 / 4810×2962 | 5 / 0 / 5656×2452 | 0 / 0 / 4590×3210 |
| logging/score/datarouter/doc/design/remote_logging.plantuml | 0 / 0 / 1019×1096 | 1 / 0 / 960×1162 | 1 / 0 / 956×1162 |
| tooling/bazel/rules/rules_score/docs/_assets/seooc_flow.puml | 0 / 0 / 1805×960 | 1 / 0 / 1440×882 | 0 / 0 / 1440×882 |
| diagnostics/score/mw/diag/design/diag_api_rust.puml | 58 / 0 / 6566×2320 | 57 / 0 / 6803×3672 | 57 / 0 / 6803×3742 |
| inc_diagnostics/score/mw/diag/design/diag_api_rust.puml | 58 / 0 / 6566×2320 | 57 / 0 / 6803×3672 | 57 / 0 / 6803×3742 |
| baselibs/score/serialization/detailed_design/static_architecture.puml | 0 / 0 / 1558×432 | 0 / 0 / 1935×429 | 0 / 0 / 1730×429 |
| tooling/bazel/rules/rules_score/docs/_assets/seooc_architecture_validation.puml | 0 / 0 / 587×692 | 0 / 0 / 660×745 | 0 / 0 / 616×745 |
| logging/docs/features/logging/architecture/_assets/mw_log_repository_boundary.puml | 0 / 0 / 2171×399 | 0 / 0 / 2188×435 | 2 / 0 / 2188×470 |
| logging/docs/features/logging/architecture/_assets/dlt_plugin.puml | 4 / 0 / 1568×1229 | 4 / 0 / 1470×1436 | 8 / 0 / 1468×1436 |
| baselibs/score/json/detailed_design/class_diagram.puml | 74 / 0 / 2633×1478 | 61 / 0 / 2523×1689 | 58 / 0 / 2703×1689 |
| communication/score/memory/shared/design/redesign_proposal/assets/static_design.puml | 0 / 0 / 4776×2644 | 0 / 0 / 4926×2796 | 1 / 0 / 4201×2796 |
| communication/score/memory/shared/design/bounds_checking.puml | 1 / 0 / 1894×750 | 1 / 0 / 1991×776 | 1 / 0 / 1772×776 |
| crypto/score/crypto/docs/architecture/provider_architecture.puml | 18 / 0 / 4601×1340 | 18 / 0 / 4455×1474 | 19 / 0 / 4455×1474 |
| inc_security_crypto/score/crypto/docs/architecture/provider_architecture.puml | 18 / 0 / 4364×1340 | 17 / 0 / 4218×1474 | 19 / 0 / 4218×1474 |
| communication/score/memory/shared/design/redesign_proposal/assets/shared_memory_resource_hierarchy.puml | 1 / 0 / 3372×1948 | 0 / 0 / 3364×2068 | 0 / 0 / 3088×2068 |
| communication/score/mw/com/rust/design/method_overview.puml | 0 / 0 / 439×582 | 0 / 0 / 459×582 | 0 / 0 / 459×582 |
| tooling/bazel/rules/rules_score/docs/_assets/aou_forwarding_one_seooc.puml | 0 / 0 / 776×411 | 0 / 0 / 773×430 | 0 / 0 / 766×430 |
| time/score/time/docs/detailed_design/_assets/architecture_layers.puml | 0 / 0 / 2027×901 | 0 / 0 / 2080×913 | 0 / 0 / 2209×913 |
| config_management/score/config_management/config_daemon/detailed_design/class_diagrams/config_daemon_sa.puml | 8 / 0 / 3258×927 | 3 / 0 / 3233×965 | 2 / 0 / 3233×979 |
| logging/docs/components/mw_log/detailed_design/_assets/inter_process_communication.puml | 0 / 1 / 2104×291 | 0 / 0 / 2424×260 | 2 / 0 / 2424×224 |

All diagrams side by side: `../index.html`.
