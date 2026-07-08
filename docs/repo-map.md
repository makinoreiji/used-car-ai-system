# Repository Map

## 概要

このファイルは、used-car-ai-system repository のディレクトリ・ファイル構造を示す map である。

AI / Codex がこの repo を扱うときは、まず `AGENTS.md`、`README.md`、`docs/current-status.md` を読み、その後にこの map で必要な資料の置き場所を確認する。

## 主要ディレクトリ

| パス | 役割 |
| --- | --- |
| `docs/project/` | PJ の概要、現状、会議メモ、ゴール |
| `docs/requirements/` | 機能要件、機能カテゴリ、API境界、機能棚卸し |
| `docs/realization/` | 機能カテゴリごとの実現方式検討 |
| `docs/architecture/` | 全体設計、API設計、データ設計、認証認可 |
| `docs/mlops/` | MLOps、SageMaker、学習・継続改善フロー |
| `docs/model-selection/` | 分類、検知、セグメンテーション、インペイント等のモデル選定 |
| `docs/poc/` | PoC 検証結果、検証項目 |
| `docs/research/` | 論文、記事、学習メモ |
| `docs/proposals/` | 提案資料の Markdown、PDF、図 |
| `docs/issues/` | 作業 issue と handoff |
| `docs/migration/` | 移行インベントリ |

## ファイルツリー

```text
used-car-ai-system/
- AGENTS.md
- docs/
    - architecture/
        - api-design-rulebook.md
        - auth-and-permission.md
        - data-model.md
        - README.md
        - system-overview.md
    - current-status.md
    - decisions.md
    - issues/
        - 001-functional-category-realization-methods/
            - handoff.md
            - issue.md
        - 002-functional-category-review/
            - category-review.md
            - issue.md
        - 003-product-execution-platform-design/
            - issue.md
        - 004-model-selection/
            - issue.md
        - README.md
    - migration/
        - inventory.md
    - mlops/
        - aws-model-dev-deploy-services.md
        - aws-services-for-used-car-ai-system-requirements.md
        - mlops-learning-summary.md
        - mlops-with-sagemaker-summary.md
        - model-training-flow.md
        - README.md
        - sagemaker-cost-estimate-scenarios.md
        - sagemaker-cost-summary.md
        - sagemaker-learning-summary.md
        - sagemaker.md
        - standard-flow.md
        - training-data-flow.md
    - model-selection/
        - classification-resnet50-deepforest-rationale.md
        - classification-vs-object-detection.md
        - damage-detection-methods-comparison.md
        - document-ai-vlm-comparison.md
        - image-classification-methods-comparison.md
        - inpainting-lama-glama-mask-optimization-rationale.md
        - inpainting-methods-comparison.md
        - lama-vs-stable-diffusion-inpainting.md
        - object-detection-yolo-rationale.md
        - opencv-vs-lama-inpainting.md
        - README.md
        - segmentation-yolo-rationale.md
        - yolo-segment-vs-sam.md
    - open-issues.md
    - poc/
        - detailed-classification-learning-plan.md
        - detailed-classification-poc-items.md
        - epoch-demo-validation.md
        - README.md
        - resnet-yolo-classification-validation.md
    - project/
        - current-status-source.md
        - meeting-notes.md
        - overview.md
        - product-goals.md
        - todo-source.md
    - proposals/
        - marp/
            - functional-requirements-category-summary.md
            - image-processing-annotation-flow.drawio
            - mlops-standard-flow-01.png
            - mlops-standard-flow-03.png
            - mlops-standard-flows-proposal.md
            - mlops-standard-flows.drawio
            - model-processing-flow-overview.drawio
            - model-processing-flow-overview.svg
            - sagemaker-model-training-flow.drawio
            - sagemaker-model-training-flow.png
            - sagemaker-proposal.md
        - pdf/
            - functional-requirements-category-summary.pdf
            - mlops-standard-flows-proposal.pdf
            - sagemaker-proposal.pdf
        - README.md
    - realization/
        - functional-category-realization-methods/
            - advertising-copy-generation-realization.md
            - ai-result-review-realization.md
            - api-gateway-lambda-splitting-policy.md
            - auction-listing-sheet-reading-realization.md
            - damage-diagram-reading-realization.md
            - deferred-considerations.md
            - handoff.md
            - history-view-realization.md
            - image-auto-processing-realization.md
            - image-caption-detail-classification-review-note.md
            - image-caption-generation-realization.md
            - image-upload-realization.md
            - integration-settings-management-realization.md
            - issue.md
            - listing-data-creation-realization.md
            - listing-data-export-realization.md
            - notification-display-realization.md
            - realization-methods.md
            - screen-navigation-realization.md
            - screen-operation-realization.md
            - vehicle-data-management-realization.md
            - vehicle-image-processing-realization.md
            - vehicle-inspection-certificate-reading-realization.md
        - mlops-platform/
        - product-execution-platform/
        - README.md
    - requirements/
        - api-boundary.md
        - feature-inventory.md
        - functional-categories.md
        - functional-requirements.md
    - research/
        - articles/
        - learning-notes/
        - papers/
            - amazon-nova-technical-report-ja.md
            - bedrock-receipt-categorisation-ja.md
            - classification-resnet50-deepforest-rationale.md
            - docslm-document-understanding-ja.md
            - document-ai-vlm-comparison.md
            - glama-image-inpainting-ja.md
            - glama-image-inpainting-summary.md
            - google-aip-121-resource-oriented-design-summary.md
            - google-aip-122-resource-names-summary.md
            - google-aip-123-resource-types-summary.md
            - google-aip-124-resource-association-summary.md
            - google-aip-130-methods-summary.md
            - google-aip-136-custom-methods-summary.md
            - google-aip-140-148-field-design-summary.md
            - gpt4o-receipt-document-forensics-ja.md
            - grape-disease-instance-segmentation-ja.md
            - idp-accelerator-document-intelligence-ja.md
            - inpainting-lama-glama-mask-optimization-rationale.md
            - inpainting-mask-optimization-object-removal-ja.md
            - inpainting-mask-optimization-object-removal-summary.md
            - lama-large-mask-inpainting-ja.md
            - lama-large-mask-inpainting-summary.md
            - lama-vs-stable-diffusion-inpainting.md
            - mask-rcnn-cabbage-instance-segmentation-ja.md
            - mask-rcnn-cabbage-instance-segmentation-summary.md
            - microsoft-api-design-best-practices-summary.md
            - mvtec-3d-ad-ja.md
            - mvtec-ad2-anomaly-detection-ja.md
            - object-detection-yolo-rationale.md
            - opencv-scanner-application-ja.md
            - opencv-vs-lama-inpainting.md
            - resnet-yolo-classification-validation.md
            - resnet50-rice-leaf-disease-detection-ja.md
            - resnet50-skin-lesion-asff-ja.md
            - resnet50-skin-lesion-deepforest-ja.md
            - sam-medical-image-analysis-ja.md
            - sam-remote-sensing-ja.md
            - segment-anything-ja.md
            - segment-anything-summary.md
            - segmentation-yolo-rationale.md
            - warehouse-anomaly-detection-generalization-ja.md
            - yolo-segment-vs-sam.md
            - yolov11-traffic-monitoring-detection-summary.md
            - yolov11-traffic-monitoring-ja.md
            - yolov11-yolov8-green-fruit-segmentation-ja.md
            - yolov11-yolov8-green-fruit-segmentation-summary.md
            - yolov5-multiscale-traffic-sign-detection-ja.md
            - yolov5-multiscale-traffic-sign-detection-summary.md
            - yolov5-traffic-sign-detection-ja.md
            - yolov5-traffic-sign-detection-summary.md
            - yolov8-mask-rcnn-orchard-segmentation-ja.md
            - yolov8-mask-rcnn-orchard-segmentation-summary.md
            - zalando-restful-api-guidelines-summary.md
        - README.md
    - roadmap.md
- README.md
```
