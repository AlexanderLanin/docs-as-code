# PlantUML layout comparison: ortho

- PlantUML nightly: `1.2026.11beta1 / 9529bad`
- PlantUML release: `1.2026.10 / a00edda`
- PlantUML fix/smetana-ortho-label-placement: `local build`
- Diagrams found: 65
- Compared: 58
- Left out, every variant paints the same picture: 0
- Left out, no variant can render it: 3
- Left out, nothing to get wrong: 4

## Totals

| Variant | ok | failed | timeout | time | edges | orthogonal | crossings | text overlaps | far labels | median area / graphviz |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| graphviz | 58 | 0 | 0 | 86 s | 1209 | 1108 | 471 | 8 | 4 (1%) | 1.00 |
| smetana-ortho-local | 58 | 0 | 0 | 95 s | 1191 | 1123 | 467 | 0 | 11 (2%) | 1.00 |
| smetana-ortho | 58 | 0 | 0 | 95 s | 1191 | 1123 | 467 | 0 | 31 (5%) | 1.00 |
| smetana-release | 58 | 0 | 0 | 91 s | 1189 | 190 | 393 | 1 | 35 (6%) | 0.98 |

## Diagram by diagram against graphviz

Sums are dominated by a few large diagrams. This counts diagrams instead.

| Variant | Number | fewer | same | more |
| --- | --- | --- | --- | --- |
| smetana-ortho-local | crossings | 15 | 26 | 17 |
| smetana-ortho-local | text overlaps | 8 | 50 | 0 |
| smetana-ortho-local | far labels | 3 | 48 | 7 |
| smetana-ortho | crossings | 15 | 26 | 17 |
| smetana-ortho | text overlaps | 8 | 50 | 0 |
| smetana-ortho | far labels | 1 | 38 | 19 |
| smetana-release | crossings | 18 | 28 | 12 |
| smetana-release | text overlaps | 7 | 51 | 0 |
| smetana-release | far labels | 2 | 36 | 20 |

## Diagram by diagram: smetana-ortho-local against smetana-ortho

| Variant | Number | fewer | same | more |
| --- | --- | --- | --- | --- |
| smetana-ortho-local | crossings | 0 | 58 | 0 |
| smetana-ortho-local | text overlaps | 0 | 58 | 0 |
| smetana-ortho-local | far labels | 15 | 43 | 0 |

## Per repository

Per variant: not rendered / crossings / text overlaps.

| Repository | diagrams | graphviz | smetana-ortho-local | smetana-ortho | smetana-release |
| --- | --- | --- | --- | --- | --- |
| baselibs | 10 | 0 / 108 / 0 | 0 / 84 / 0 | 0 / 84 / 0 | 0 / 72 / 0 |
| communication | 12 | 0 / 11 / 2 | 0 / 13 / 0 | 0 / 13 / 0 | 0 / 6 / 0 |
| config_management | 4 | 0 / 20 / 0 | 0 / 29 / 0 | 0 / 29 / 0 | 0 / 22 / 0 |
| crypto | 4 | 0 / 38 / 1 | 0 / 38 / 0 | 0 / 38 / 0 | 0 / 27 / 0 |
| diagnostics | 1 | 0 / 58 / 0 | 0 / 57 / 0 | 0 / 57 / 0 | 0 / 55 / 0 |
| inc_diagnostics | 1 | 0 / 58 / 0 | 0 / 57 / 0 | 0 / 57 / 0 | 0 / 55 / 0 |
| inc_security_crypto | 3 | 0 / 34 / 1 | 0 / 32 / 0 | 0 / 32 / 0 | 0 / 26 / 0 |
| itf | 2 | 0 / 4 / 0 | 0 / 4 / 0 | 0 / 4 / 0 | 0 / 4 / 0 |
| logging | 8 | 0 / 83 / 2 | 0 / 71 / 0 | 0 / 71 / 0 | 0 / 64 / 0 |
| time | 1 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 | 0 / 0 / 0 |
| tooling | 12 | 0 / 57 / 2 | 0 / 82 / 0 | 0 / 82 / 0 | 0 / 62 / 1 |

## Rendered by graphviz only (0)

## Diagrams to look at first

Where smetana-ortho-local is worse than graphviz.

Per variant: crossings / text overlaps / size.

| Diagram | graphviz | smetana-ortho-local | smetana-ortho | smetana-release |
| --- | --- | --- | --- | --- |
| tooling/bazel/rules/rules_score/docs/_assets/safety_analysis_doc_pipeline.puml | 40 / 0 / 1700×979 | 63 / 0 / 1770×1072 | 63 / 0 / 1770×1072 | 53 / 0 / 1770×1072 |
| config_management/score/config_management/config_daemon/detailed_design/calibration/assets/calibration_plugin_class_diagram.puml | 12 / 0 / 6682×2343 | 26 / 0 / 6479×2286 | 26 / 0 / 6479×2286 | 20 / 0 / 6479×2286 |
| communication/score/mw/service/design/static_design_proxy.puml | 0 / 0 / 1246×3604 | 4 / 0 / 1390×3267 | 4 / 0 / 1390×3267 | 2 / 0 / 1982×3267 |
| baselibs/score/filesystem/design/structure.puml | 2 / 0 / 3439×1669 | 6 / 0 / 3195×1486 | 6 / 0 / 3195×1486 | 5 / 0 / 4054×1486 |
| logging/docs/features/logging/architecture/_assets/dlt_plugin.puml | 7 / 0 / 1568×1229 | 9 / 0 / 1470×1450 | 9 / 0 / 1470×1450 | 10 / 0 / 1468×1436 |
| tooling/bazel/rules/rules_score/docs/_assets/tooling_chain.puml | 1 / 1 / 2064×428 | 3 / 0 / 2167×417 | 3 / 0 / 2167×417 | 2 / 0 / 2167×417 |
| baselibs/score/os/diagrams/osal_arch.puml | 6 / 0 / 1969×581 | 8 / 0 / 1824×532 | 8 / 0 / 1824×532 | 8 / 0 / 1824×532 |
| crypto/score/crypto/src/ipc/message_passing_adapter/docs/detailed_design/message_passing_adapter_server_ownership.puml | 5 / 0 / 1745×1480 | 6 / 0 / 1787×1726 | 6 / 0 / 1787×1726 | 1 / 0 / 1822×1726 |
| tooling/bazel/rules/rules_score/src/test_case_coverage/assets/component_diagram.puml | 11 / 1 / 1571×625 | 12 / 0 / 1970×590 | 12 / 0 / 1970×590 | 3 / 1 / 1970×555 |
| communication/score/memory/shared/design/redesign_proposal/assets/static_design.puml | 1 / 0 / 4776×2644 | 2 / 0 / 4926×2796 | 2 / 0 / 4926×2796 | 2 / 0 / 4201×2796 |
| baselibs/score/concurrency/design/structural_view.puml | 0 / 0 / 3633×1297 | 1 / 0 / 3419×1288 | 1 / 0 / 3419×1288 | 0 / 0 / 3475×1315 |
| baselibs/score/os/utils/qnx/resource_manager/detailed_design/ResourceManager_ClassDiagram.puml | 0 / 0 / 2733×1518 | 1 / 0 / 2615×1477 | 1 / 0 / 2615×1477 | 3 / 0 / 2615×1477 |
| communication/score/memory/shared/factory_resources/dependability/class_diagram_factory_resources.puml | 4 / 0 / 4810×2962 | 5 / 0 / 5656×2452 | 5 / 0 / 5656×2452 | 0 / 0 / 4590×3210 |
| crypto/score/crypto/docs/architecture/data_plane_daemon_overview.puml | 13 / 1 / 2834×2025 | 14 / 0 / 2721×1976 | 14 / 0 / 2724×1976 | 8 / 0 / 2777×1976 |
| inc_security_crypto/score/crypto/docs/architecture/data_plane_daemon_overview.puml | 14 / 1 / 2787×2041 | 15 / 0 / 2651×1992 | 15 / 0 / 2654×1992 | 8 / 0 / 2707×1992 |
| logging/score/datarouter/doc/design/remote_logging.plantuml | 0 / 0 / 1019×1096 | 1 / 0 / 960×1162 | 1 / 0 / 960×1162 | 1 / 0 / 956×1162 |
| tooling/bazel/rules/rules_score/docs/_assets/seooc_flow.puml | 0 / 0 / 1805×960 | 1 / 0 / 1440×882 | 1 / 0 / 1440×882 | 0 / 0 / 1440×882 |
| diagnostics/score/mw/diag/design/diag_api_rust.puml | 58 / 0 / 6566×2320 | 57 / 0 / 6803×3672 | 57 / 0 / 6803×3672 | 55 / 0 / 6803×3742 |
| inc_diagnostics/score/mw/diag/design/diag_api_rust.puml | 58 / 0 / 6566×2320 | 57 / 0 / 6803×3672 | 57 / 0 / 6803×3672 | 55 / 0 / 6803×3742 |
| baselibs/score/serialization/detailed_design/static_architecture.puml | 0 / 0 / 1558×432 | 0 / 0 / 1935×429 | 0 / 0 / 1935×429 | 0 / 0 / 1730×429 |
| tooling/bazel/rules/rules_score/docs/_assets/seooc_architecture_validation.puml | 0 / 0 / 587×692 | 0 / 0 / 660×745 | 0 / 0 / 660×745 | 0 / 0 / 616×745 |
| logging/docs/features/logging/architecture/_assets/mw_log_repository_boundary.puml | 0 / 0 / 2171×399 | 0 / 0 / 2188×435 | 0 / 0 / 2188×435 | 1 / 0 / 2188×470 |
| baselibs/score/json/detailed_design/class_diagram.puml | 74 / 0 / 2633×1478 | 61 / 0 / 2523×1689 | 61 / 0 / 2523×1689 | 50 / 0 / 2703×1689 |
| communication/score/memory/shared/design/bounds_checking.puml | 1 / 1 / 1894×750 | 1 / 0 / 1991×776 | 1 / 0 / 1991×776 | 1 / 0 / 1772×776 |
| crypto/score/crypto/docs/architecture/provider_architecture.puml | 18 / 0 / 4601×1340 | 18 / 0 / 4455×1474 | 18 / 0 / 4455×1474 | 18 / 0 / 4455×1474 |
| communication/score/memory/shared/pointer_arithmetic/dependability/class_diagram_pointer_arithmetic.puml | 0 / 0 / 1131×546 | 0 / 0 / 1132×581 | 0 / 0 / 1132×581 | 0 / 0 / 1132×581 |
| inc_security_crypto/score/crypto/docs/architecture/provider_architecture.puml | 18 / 0 / 4364×1340 | 17 / 0 / 4218×1474 | 17 / 0 / 4218×1474 | 18 / 0 / 4218×1474 |
| communication/score/memory/shared/design/redesign_proposal/assets/shared_memory_resource_hierarchy.puml | 2 / 0 / 3372×1948 | 1 / 0 / 3364×2068 | 1 / 0 / 3364×2068 | 0 / 0 / 3088×2068 |
| communication/score/mw/com/rust/design/method_overview.puml | 0 / 0 / 439×582 | 0 / 0 / 459×582 | 0 / 0 / 459×582 | 0 / 0 / 459×582 |
| tooling/bazel/rules/rules_score/docs/_assets/aou_forwarding_one_seooc.puml | 0 / 0 / 776×411 | 0 / 0 / 773×430 | 0 / 0 / 773×430 | 0 / 0 / 766×430 |

All diagrams side by side: `../index.html`.
