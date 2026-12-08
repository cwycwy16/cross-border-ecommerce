# 任务记录约定

每批使用一个 tasks.json 作为任务状态来源；报告与 image-provenance.json 从相同记录汇总，避免重复维护不同结论。此约定是记录契约，不是已经实现的自动调度器。

每项包含：task_id、product_id、sku、purpose、language、source_path、source_sha256、source_size、target_ratio、target_size、blocks、protected_regions、status、attempts、accepted_output。
blocks 中每项包含 block_id、source_text、action（translate/preserve/pending）、final_text、semantic_review、source_region；output_region 仅在实际定位后填写，未知为 null。
每次 attempts 包含 attempt_id、input_paths、prompt、started_at、finished_at、actual_tool、tool_receipt（无回执为 null）、output_path、output_size、error、review。所有时间带时区；未知值不编造。
review 分别记录翻译、商品、风格与完整性、比例、来源记录的 pass/fail/pending 和证据；只有五项均通过才可设为 passed。像素尺寸例外单独记录。

状态使用 pending/running/awaiting_review/passed/failed/unknown。超时且结果不明为 unknown；重启先核查 running/unknown，不直接重复提交。source_sha256、定稿译文或目标画布改变时建立新修订，不覆盖旧结果。

输出采用 商品ID/用途/语言/原文件名主干；尝试稿加 attempt_id，存于工作目录，只有通过稿进入交付目录。多个代理各写自己的任务记录，主控汇总，禁止并发覆盖同一个 JSON。无待改文字且画布合格时允许 source_reuse，attempts 记录复用及检查，不伪造生图回执。

provenance 保持质量清单中的必需字段；复合和缩放须追溯原图及模型输出。验收记录引用实际查看的文件，不能只引用提示词。
