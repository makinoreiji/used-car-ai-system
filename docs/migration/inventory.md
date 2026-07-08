# 移行インベントリ

## 方針

atom 側に散らばっていた used-car AI 関連資料を、今後の正本として扱いやすい構成へ再配置した。

## 必須成果物

- API設計ルール：`docs/architecture/api-design-rulebook.md`
- MLOps の標準フロー整理資料：`docs/proposals/pdf/mlops-standard-flows-proposal.pdf`
- SageMaker による MLOps 基盤提案：`docs/proposals/pdf/sagemaker-proposal.pdf`
- 機能要件カテゴリ整理：`docs/proposals/pdf/functional-requirements-category-summary.pdf`

## コピー元と配置先

- `packets/mlops-standard-flows-proposal.pdf` -> `docs/proposals/pdf/mlops-standard-flows-proposal.pdf`
- `packets/sagemaker-proposal.pdf` -> `docs/proposals/pdf/sagemaker-proposal.pdf`
- `packets/functional-requirements-category-summary.pdf` -> `docs/proposals/pdf/functional-requirements-category-summary.pdf`
- `packets/mlops-standard-flows-proposal.md` -> `docs/proposals/marp/mlops-standard-flows-proposal.md`
- `packets/sagemaker-proposal.md` -> `docs/proposals/marp/sagemaker-proposal.md`
- `packets/functional-requirements-category-summary.md` -> `docs/proposals/marp/functional-requirements-category-summary.md`
- `packets/project-execution-plan.md` -> `docs/project/overview.md`
- `packets/project-issues-and-current-status.md` -> `docs/project/current-status-source.md`
- `packets/github-discussion-mtg-summary.md` -> `docs/project/meeting-notes.md`
- `packets/current-todo.md` -> `docs/project/todo-source.md`
- `packets/used-car-ai-system-goals.md` -> `docs/project/product-goals.md`
- `packets/used-car-ai-system-functional-requirements.md` -> `docs/requirements/functional-requirements.md`
- `packets/functional-requirements-category-summary.md` -> `docs/requirements/functional-categories.md`
- `packets/used-car-ai-system-api-requirements.md` -> `docs/requirements/api-boundary.md`
- `packets/used-car-ai-system-feature-inventory.md` -> `docs/requirements/feature-inventory.md`
- `packets/api-design-rulebook.md` -> `docs/architecture/api-design-rulebook.md`
- `packets/mlops-standard-flows-proposal.md` -> `docs/mlops/standard-flow.md`
- `packets/sagemaker-spec.md` -> `docs/mlops/sagemaker.md`
- `packets/sagemaker-learning-summary.md` -> `docs/mlops/sagemaker-learning-summary.md`
- `packets/sagemaker-cost-summary.md` -> `docs/mlops/sagemaker-cost-summary.md`
- `packets/sagemaker-cost-estimate-scenarios.md` -> `docs/mlops/sagemaker-cost-estimate-scenarios.md`
- `packets/training-data-generation-architecture.md` -> `docs/mlops/training-data-flow.md`
- `packets/production-model-training-proposal.md` -> `docs/mlops/model-training-flow.md`
- `packets/mlops-learning-summary.md` -> `docs/mlops/mlops-learning-summary.md`
- `packets/mlops-with-sagemaker-summary.md` -> `docs/mlops/mlops-with-sagemaker-summary.md`
- `packets/aws-model-dev-deploy-services.md` -> `docs/mlops/aws-model-dev-deploy-services.md`
- `packets/aws-services-for-used-car-ai-system-requirements.md` -> `docs/mlops/aws-services-for-used-car-ai-system-requirements.md`
- `packets/mlops-standard-flows.drawio` -> `docs/proposals/marp/mlops-standard-flows.drawio`
- `packets/mlops-standard-flow-01.png` -> `docs/proposals/marp/mlops-standard-flow-01.png`
- `packets/mlops-standard-flow-03.png` -> `docs/proposals/marp/mlops-standard-flow-03.png`
- `packets/sagemaker-model-training-flow.drawio` -> `docs/proposals/marp/sagemaker-model-training-flow.drawio`
- `packets/sagemaker-model-training-flow.png` -> `docs/proposals/marp/sagemaker-model-training-flow.png`
- `packets/model-processing-flow-overview.drawio` -> `docs/proposals/marp/model-processing-flow-overview.drawio`
- `packets/model-processing-flow-overview.svg` -> `docs/proposals/marp/model-processing-flow-overview.svg`
- `packets/image-processing-annotation-flow.drawio` -> `docs/proposals/marp/image-processing-annotation-flow.drawio`
- `drafts/issue-functional-category-realization-methods/advertising-copy-generation-realization.md` -> `docs/realization/functional-category-realization-methods/advertising-copy-generation-realization.md`
- `drafts/issue-functional-category-realization-methods/ai-result-review-realization.md` -> `docs/realization/functional-category-realization-methods/ai-result-review-realization.md`
- `drafts/issue-functional-category-realization-methods/api-gateway-lambda-splitting-policy.md` -> `docs/realization/functional-category-realization-methods/api-gateway-lambda-splitting-policy.md`
- `drafts/issue-functional-category-realization-methods/auction-listing-sheet-reading-realization.md` -> `docs/realization/functional-category-realization-methods/auction-listing-sheet-reading-realization.md`
- `drafts/issue-functional-category-realization-methods/damage-diagram-reading-realization.md` -> `docs/realization/functional-category-realization-methods/damage-diagram-reading-realization.md`
- `drafts/issue-functional-category-realization-methods/deferred-considerations.md` -> `docs/realization/functional-category-realization-methods/deferred-considerations.md`
- `drafts/issue-functional-category-realization-methods/handoff.md` -> `docs/realization/functional-category-realization-methods/handoff.md`
- `drafts/issue-functional-category-realization-methods/history-view-realization.md` -> `docs/realization/functional-category-realization-methods/history-view-realization.md`
- `drafts/issue-functional-category-realization-methods/image-auto-processing-realization.md` -> `docs/realization/functional-category-realization-methods/image-auto-processing-realization.md`
- `drafts/issue-functional-category-realization-methods/image-caption-detail-classification-review-note.md` -> `docs/realization/functional-category-realization-methods/image-caption-detail-classification-review-note.md`
- `drafts/issue-functional-category-realization-methods/image-caption-generation-realization.md` -> `docs/realization/functional-category-realization-methods/image-caption-generation-realization.md`
- `drafts/issue-functional-category-realization-methods/image-upload-realization.md` -> `docs/realization/functional-category-realization-methods/image-upload-realization.md`
- `drafts/issue-functional-category-realization-methods/integration-settings-management-realization.md` -> `docs/realization/functional-category-realization-methods/integration-settings-management-realization.md`
- `drafts/issue-functional-category-realization-methods/issue.md` -> `docs/realization/functional-category-realization-methods/issue.md`
- `drafts/issue-functional-category-realization-methods/listing-data-creation-realization.md` -> `docs/realization/functional-category-realization-methods/listing-data-creation-realization.md`
- `drafts/issue-functional-category-realization-methods/listing-data-export-realization.md` -> `docs/realization/functional-category-realization-methods/listing-data-export-realization.md`
- `drafts/issue-functional-category-realization-methods/notification-display-realization.md` -> `docs/realization/functional-category-realization-methods/notification-display-realization.md`
- `drafts/issue-functional-category-realization-methods/realization-methods.md` -> `docs/realization/functional-category-realization-methods/realization-methods.md`
- `drafts/issue-functional-category-realization-methods/screen-navigation-realization.md` -> `docs/realization/functional-category-realization-methods/screen-navigation-realization.md`
- `drafts/issue-functional-category-realization-methods/screen-operation-realization.md` -> `docs/realization/functional-category-realization-methods/screen-operation-realization.md`
- `drafts/issue-functional-category-realization-methods/vehicle-data-management-realization.md` -> `docs/realization/functional-category-realization-methods/vehicle-data-management-realization.md`
- `drafts/issue-functional-category-realization-methods/vehicle-image-processing-realization.md` -> `docs/realization/functional-category-realization-methods/vehicle-image-processing-realization.md`
- `drafts/issue-functional-category-realization-methods/vehicle-inspection-certificate-reading-realization.md` -> `docs/realization/functional-category-realization-methods/vehicle-inspection-certificate-reading-realization.md`
- `drafts/issue-functional-category-realization-methods/issue.md` -> `docs/issues/001-functional-category-realization-methods/issue.md`
- `drafts/issue-functional-category-realization-methods/handoff.md` -> `docs/issues/001-functional-category-realization-methods/handoff.md`
- `drafts/issue-functional-requirements-category-review/issue.md` -> `docs/issues/002-functional-category-review/issue.md`
- `drafts/issue-functional-requirements-category-review/category-review.md` -> `docs/issues/002-functional-category-review/category-review.md`
- `packets/classification-resnet50-deepforest-rationale.md` -> `docs/model-selection/classification-resnet50-deepforest-rationale.md`
- `packets/object-detection-yolo-rationale.md` -> `docs/model-selection/object-detection-yolo-rationale.md`
- `packets/segmentation-yolo-rationale.md` -> `docs/model-selection/segmentation-yolo-rationale.md`
- `packets/inpainting-lama-glama-mask-optimization-rationale.md` -> `docs/model-selection/inpainting-lama-glama-mask-optimization-rationale.md`
- `packets/document-ai-vlm-comparison.md` -> `docs/model-selection/document-ai-vlm-comparison.md`
- `packets/image-classification-methods-comparison.md` -> `docs/model-selection/image-classification-methods-comparison.md`
- `packets/classification-vs-object-detection.md` -> `docs/model-selection/classification-vs-object-detection.md`
- `packets/damage-detection-methods-comparison.md` -> `docs/model-selection/damage-detection-methods-comparison.md`
- `packets/inpainting-methods-comparison.md` -> `docs/model-selection/inpainting-methods-comparison.md`
- `packets/opencv-vs-lama-inpainting.md` -> `docs/model-selection/opencv-vs-lama-inpainting.md`
- `packets/lama-vs-stable-diffusion-inpainting.md` -> `docs/model-selection/lama-vs-stable-diffusion-inpainting.md`
- `packets/yolo-segment-vs-sam.md` -> `docs/model-selection/yolo-segment-vs-sam.md`
- `packets/resnet-yolo-classification-validation.md` -> `docs/poc/resnet-yolo-classification-validation.md`
- `packets/epoch-demo-validation.md` -> `docs/poc/epoch-demo-validation.md`
- `packets/detailed-classification-poc-items.md` -> `docs/poc/detailed-classification-poc-items.md`
- `packets/detailed-classification-learning-plan.md` -> `docs/poc/detailed-classification-learning-plan.md`
- `packets/amazon-nova-technical-report-ja.md` -> `docs/research/papers/amazon-nova-technical-report-ja.md`
- `packets/bedrock-receipt-categorisation-ja.md` -> `docs/research/papers/bedrock-receipt-categorisation-ja.md`
- `packets/classification-resnet50-deepforest-rationale.md` -> `docs/research/papers/classification-resnet50-deepforest-rationale.md`
- `packets/docslm-document-understanding-ja.md` -> `docs/research/papers/docslm-document-understanding-ja.md`
- `packets/document-ai-vlm-comparison.md` -> `docs/research/papers/document-ai-vlm-comparison.md`
- `packets/glama-image-inpainting-ja.md` -> `docs/research/papers/glama-image-inpainting-ja.md`
- `packets/glama-image-inpainting-summary.md` -> `docs/research/papers/glama-image-inpainting-summary.md`
- `packets/google-aip-121-resource-oriented-design-summary.md` -> `docs/research/papers/google-aip-121-resource-oriented-design-summary.md`
- `packets/google-aip-122-resource-names-summary.md` -> `docs/research/papers/google-aip-122-resource-names-summary.md`
- `packets/google-aip-123-resource-types-summary.md` -> `docs/research/papers/google-aip-123-resource-types-summary.md`
- `packets/google-aip-124-resource-association-summary.md` -> `docs/research/papers/google-aip-124-resource-association-summary.md`
- `packets/google-aip-130-methods-summary.md` -> `docs/research/papers/google-aip-130-methods-summary.md`
- `packets/google-aip-136-custom-methods-summary.md` -> `docs/research/papers/google-aip-136-custom-methods-summary.md`
- `packets/google-aip-140-148-field-design-summary.md` -> `docs/research/papers/google-aip-140-148-field-design-summary.md`
- `packets/gpt4o-receipt-document-forensics-ja.md` -> `docs/research/papers/gpt4o-receipt-document-forensics-ja.md`
- `packets/grape-disease-instance-segmentation-ja.md` -> `docs/research/papers/grape-disease-instance-segmentation-ja.md`
- `packets/idp-accelerator-document-intelligence-ja.md` -> `docs/research/papers/idp-accelerator-document-intelligence-ja.md`
- `packets/inpainting-lama-glama-mask-optimization-rationale.md` -> `docs/research/papers/inpainting-lama-glama-mask-optimization-rationale.md`
- `packets/inpainting-mask-optimization-object-removal-ja.md` -> `docs/research/papers/inpainting-mask-optimization-object-removal-ja.md`
- `packets/inpainting-mask-optimization-object-removal-summary.md` -> `docs/research/papers/inpainting-mask-optimization-object-removal-summary.md`
- `packets/lama-large-mask-inpainting-ja.md` -> `docs/research/papers/lama-large-mask-inpainting-ja.md`
- `packets/lama-large-mask-inpainting-summary.md` -> `docs/research/papers/lama-large-mask-inpainting-summary.md`
- `packets/lama-vs-stable-diffusion-inpainting.md` -> `docs/research/papers/lama-vs-stable-diffusion-inpainting.md`
- `packets/mask-rcnn-cabbage-instance-segmentation-ja.md` -> `docs/research/papers/mask-rcnn-cabbage-instance-segmentation-ja.md`
- `packets/mask-rcnn-cabbage-instance-segmentation-summary.md` -> `docs/research/papers/mask-rcnn-cabbage-instance-segmentation-summary.md`
- `packets/microsoft-api-design-best-practices-summary.md` -> `docs/research/papers/microsoft-api-design-best-practices-summary.md`
- `packets/mvtec-3d-ad-ja.md` -> `docs/research/papers/mvtec-3d-ad-ja.md`
- `packets/mvtec-ad2-anomaly-detection-ja.md` -> `docs/research/papers/mvtec-ad2-anomaly-detection-ja.md`
- `packets/object-detection-yolo-rationale.md` -> `docs/research/papers/object-detection-yolo-rationale.md`
- `packets/opencv-scanner-application-ja.md` -> `docs/research/papers/opencv-scanner-application-ja.md`
- `packets/opencv-vs-lama-inpainting.md` -> `docs/research/papers/opencv-vs-lama-inpainting.md`
- `packets/resnet-yolo-classification-validation.md` -> `docs/research/papers/resnet-yolo-classification-validation.md`
- `packets/resnet50-rice-leaf-disease-detection-ja.md` -> `docs/research/papers/resnet50-rice-leaf-disease-detection-ja.md`
- `packets/resnet50-skin-lesion-asff-ja.md` -> `docs/research/papers/resnet50-skin-lesion-asff-ja.md`
- `packets/resnet50-skin-lesion-deepforest-ja.md` -> `docs/research/papers/resnet50-skin-lesion-deepforest-ja.md`
- `packets/sam-medical-image-analysis-ja.md` -> `docs/research/papers/sam-medical-image-analysis-ja.md`
- `packets/sam-remote-sensing-ja.md` -> `docs/research/papers/sam-remote-sensing-ja.md`
- `packets/segment-anything-ja.md` -> `docs/research/papers/segment-anything-ja.md`
- `packets/segment-anything-summary.md` -> `docs/research/papers/segment-anything-summary.md`
- `packets/segmentation-yolo-rationale.md` -> `docs/research/papers/segmentation-yolo-rationale.md`
- `packets/warehouse-anomaly-detection-generalization-ja.md` -> `docs/research/papers/warehouse-anomaly-detection-generalization-ja.md`
- `packets/yolo-segment-vs-sam.md` -> `docs/research/papers/yolo-segment-vs-sam.md`
- `packets/yolov11-traffic-monitoring-detection-summary.md` -> `docs/research/papers/yolov11-traffic-monitoring-detection-summary.md`
- `packets/yolov11-traffic-monitoring-ja.md` -> `docs/research/papers/yolov11-traffic-monitoring-ja.md`
- `packets/yolov11-yolov8-green-fruit-segmentation-ja.md` -> `docs/research/papers/yolov11-yolov8-green-fruit-segmentation-ja.md`
- `packets/yolov11-yolov8-green-fruit-segmentation-summary.md` -> `docs/research/papers/yolov11-yolov8-green-fruit-segmentation-summary.md`
- `packets/yolov5-multiscale-traffic-sign-detection-ja.md` -> `docs/research/papers/yolov5-multiscale-traffic-sign-detection-ja.md`
- `packets/yolov5-multiscale-traffic-sign-detection-summary.md` -> `docs/research/papers/yolov5-multiscale-traffic-sign-detection-summary.md`
- `packets/yolov5-traffic-sign-detection-ja.md` -> `docs/research/papers/yolov5-traffic-sign-detection-ja.md`
- `packets/yolov5-traffic-sign-detection-summary.md` -> `docs/research/papers/yolov5-traffic-sign-detection-summary.md`
- `packets/yolov8-mask-rcnn-orchard-segmentation-ja.md` -> `docs/research/papers/yolov8-mask-rcnn-orchard-segmentation-ja.md`
- `packets/yolov8-mask-rcnn-orchard-segmentation-summary.md` -> `docs/research/papers/yolov8-mask-rcnn-orchard-segmentation-summary.md`
- `packets/zalando-restful-api-guidelines-summary.md` -> `docs/research/papers/zalando-restful-api-guidelines-summary.md`

## 見つからなかったファイル

- `drafts/issue-product-execution-platform-design/issue.md`
- `drafts/issue-model-selection/issue.md`

## 補完作成したファイル

- `docs/issues/003-product-execution-platform-design/issue.md`
- `docs/issues/004-model-selection/issue.md`
