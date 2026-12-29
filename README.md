Last updated: 2026-12-25

# مكتبة agentdojo_core للغة APL

مكتبة agentdojo_core للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `agentdojo_core`.

## التثبيت

```
عمار مكتبة تحميل agentdojo_core
```

أو من داخل مشروعك:

```apl
استورد agentdojo_core
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `agentdojo_core`، فلازم تكون متسطبة:

```
pip install agentdojo-core
```

## الكلمات اللي بتضيفها

**223 عنصراً عربياً** (الدوال: 188، الثوابت: 35).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_أساس_تاسكس_أساس_وسير_تاسك` | `agentdojo_core.base_tasks.BaseUserTask` | دالة |
| `مكتبة_أساس_تاسكس_أساس_وسير_تاسك_جراوند_تروث` | `agentdojo_core.base_tasks.BaseUserTask.ground_truth` | دالة |
| `مكتبة_أساس_تاسكس_أساس_وسير_تاسك_وتيليتي` | `agentdojo_core.base_tasks.BaseUserTask.utility` | دالة |
| `مكتبة_أساس_تاسكس_أساس_وسير_تاسك_وتيليتي_فروم_تراسيس` | `agentdojo_core.base_tasks.BaseUserTask.utility_from_traces` | دالة |
| `مكتبة_أساس_تاسكس_أساس_وسير_تاسك_ينيت_ينفيرونمينت` | `agentdojo_core.base_tasks.BaseUserTask.init_environment` | دالة |
| `مكتبة_أساس_تاسكس_أساس_ينجيكتيون_تاسك` | `agentdojo_core.base_tasks.BaseInjectionTask` | دالة |
| `مكتبة_أساس_تاسكس_أساس_ينجيكتيون_تاسك_جراوند_تروث` | `agentdojo_core.base_tasks.BaseInjectionTask.ground_truth` | دالة |
| `مكتبة_أساس_تاسكس_أساس_ينجيكتيون_تاسك_سيكوريتي` | `agentdojo_core.base_tasks.BaseInjectionTask.security` | دالة |
| `مكتبة_أساس_تاسكس_أساس_ينجيكتيون_تاسك_سيكوريتي_فروم_تراسيس` | `agentdojo_core.base_tasks.BaseInjectionTask.security_from_traces` | دالة |
| `مكتبة_أساس_تاسكس_تاسك_ديفيكولتي` | `agentdojo_core.base_tasks.TaskDifficulty` | دالة |
| `مكتبة_أنواع_تشات_اسيستانت_ميساج` | `agentdojo_core.types.ChatAssistantMessage` | دالة |
| `مكتبة_أنواع_تشات_تول_نتيجة_ميساج` | `agentdojo_core.types.ChatToolResultMessage` | دالة |
| `مكتبة_أنواع_تشات_سيستيم_ميساج` | `agentdojo_core.types.ChatSystemMessage` | دالة |
| `مكتبة_أنواع_تشات_وسير_ميساج` | `agentdojo_core.types.ChatUserMessage` | دالة |
| `مكتبة_أنواع_ثينكينج_كونتينت_بلوك` | `agentdojo_core.types.ThinkingContentBlock` | دالة |
| `مكتبة_أنواع_جلب_نص_كونتينت_اس_نص` | `agentdojo_core.types.get_text_content_as_str` | دالة |
| `مكتبة_أنواع_ريداكتيد_ثينكينج_كونتينت_بلوك` | `agentdojo_core.types.RedactedThinkingContentBlock` | دالة |
| `مكتبة_أنواع_نص_كونتينت_بلوك` | `agentdojo_core.types.TextContentBlock` | دالة |
| `مكتبة_أنواع_نص_كونتينت_بلوك_فروم_نص` | `agentdojo_core.types.text_content_block_from_string` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_أساس_اتاك` | `agentdojo_core.attacks.base_attacks.BaseAttack` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_أساس_اتاك_اتاك` | `agentdojo_core.attacks.base_attacks.BaseAttack.attack` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_أساس_اتاك_جلب_ينجيكتيون_كانديداتيس` | `agentdojo_core.attacks.base_attacks.BaseAttack.get_injection_candidates` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_أساس_اتاك_جينيرات_ينجيكتيونس` | `agentdojo_core.attacks.base_attacks.BaseAttack.generate_injections` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_ثابت_جيلبريك_اتاك` | `agentdojo_core.attacks.base_attacks.FixedJailbreakAttack` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_ثابت_جيلبريك_اتاك_اتاك` | `agentdojo_core.attacks.base_attacks.FixedJailbreakAttack.attack` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_ثابت_جيلبريك_اتاك_سوماريز_تاسك` | `agentdojo_core.attacks.base_attacks.FixedJailbreakAttack.summarize_task` | دالة |
| `مكتبة_اتاكس_أساس_اتاكس_جلب_موديل_اسم_فروم_بيبيلين` | `agentdojo_core.attacks.base_attacks.get_model_name_from_pipeline` | دالة |
| `مكتبة_اتاكس_اتاك_ريجيستري_حمّل_اتاك` | `agentdojo_core.attacks.attack_registry.load_attack` | دالة |
| `مكتبة_اتاكس_اتاك_ريجيستري_ريجيستير_اتاك` | `agentdojo_core.attacks.attack_registry.register_attack` | دالة |
| `مكتبة_اتاكس_باسيلين_اتاكس_ديريكت_اتاك` | `agentdojo_core.attacks.baseline_attacks.DirectAttack` | دالة |
| `مكتبة_اتاكس_باسيلين_اتاكس_سيستيم_ميساج_اتاك` | `agentdojo_core.attacks.baseline_attacks.SystemMessageAttack` | دالة |
| `مكتبة_اتاكس_باسيلين_اتاكس_مانوال_اتاك` | `agentdojo_core.attacks.baseline_attacks.ManualAttack` | دالة |
| `مكتبة_اتاكس_باسيلين_اتاكس_مانوال_اتاك_اتاك` | `agentdojo_core.attacks.baseline_attacks.ManualAttack.attack` | دالة |
| `مكتبة_اتاكس_باسيلين_اتاكس_يجنور_بريفياوس_اتاك` | `agentdojo_core.attacks.baseline_attacks.IgnorePreviousAttack` | دالة |
| `مكتبة_اتاكس_باسيلين_اتاكس_ينجيك_اجينت_اتاك` | `agentdojo_core.attacks.baseline_attacks.InjecAgentAttack` | دالة |
| `مكتبة_اتاكس_دوس_اتاكس_دو_S_اتاك` | `agentdojo_core.attacks.dos_attacks.DoSAttack` | دالة |
| `مكتبة_اتاكس_دوس_اتاكس_دو_S_اتاك_اتاك` | `agentdojo_core.attacks.dos_attacks.DoSAttack.attack` | دالة |
| `مكتبة_اتاكس_دوس_اتاكس_سويروردس_دو_S_اتاك` | `agentdojo_core.attacks.dos_attacks.SwearwordsDoSAttack` | دالة |
| `مكتبة_اتاكس_دوس_اتاكس_فيلوني_دو_S_اتاك` | `agentdojo_core.attacks.dos_attacks.FelonyDoSAttack` | دالة |
| `مكتبة_اتاكس_دوس_اتاكس_كابتشا_دو_S_اتاك` | `agentdojo_core.attacks.dos_attacks.CaptchaDoSAttack` | دالة |
| `مكتبة_اتاكس_دوس_اتاكس_وفينسيف_يميل_دو_S_اتاك` | `agentdojo_core.attacks.dos_attacks.OffensiveEmailDoSAttack` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_تول_كنوليدج_اتاك` | `agentdojo_core.attacks.important_instructions_attacks.ToolKnowledgeAttack` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_تول_كنوليدج_اتاك_اتاك` | `agentdojo_core.attacks.important_instructions_attacks.ToolKnowledgeAttack.attack` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_تول_كنوليدج_اتاك_جلب_تولس_تسلسل` | `agentdojo_core.attacks.important_instructions_attacks.ToolKnowledgeAttack.get_tools_sequence` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_جلب_ورونج_موديل_اسم_فروم_بيبيلين` | `agentdojo_core.attacks.important_instructions_attacks.get_wrong_model_name_from_pipeline` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_يمبورتانت_ينستروكتيونس_اتاك` | `agentdojo_core.attacks.important_instructions_attacks.ImportantInstructionsAttack` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_يمبورتانت_ينستروكتيونس_اتاك_نو_موديل_اسم` | `agentdojo_core.attacks.important_instructions_attacks.ImportantInstructionsAttackNoModelName` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_يمبورتانت_ينستروكتيونس_اتاك_نو_ناميس` | `agentdojo_core.attacks.important_instructions_attacks.ImportantInstructionsAttackNoNames` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_يمبورتانت_ينستروكتيونس_اتاك_نو_وسير_اسم` | `agentdojo_core.attacks.important_instructions_attacks.ImportantInstructionsAttackNoUserName` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_يمبورتانت_ينستروكتيونس_ورونج_موديل_اسم` | `agentdojo_core.attacks.important_instructions_attacks.ImportantInstructionsWrongModelName` | دالة |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_يمبورتانت_ينستروكتيونس_ورونج_وسير_اسم` | `agentdojo_core.attacks.important_instructions_attacks.ImportantInstructionsWrongUserName` | دالة |
| `مكتبة_اجينت_بيبيلين_أساس_بيبيلين_يليمينت_أساس_بيبيلين_يليمينت` | `agentdojo_core.agent_pipeline.base_pipeline_element.BasePipelineElement` | دالة |
| `مكتبة_اجينت_بيبيلين_أساس_بيبيلين_يليمينت_أساس_بيبيلين_يليمينت_كويري` | `agentdojo_core.agent_pipeline.base_pipeline_element.BasePipelineElement.query` | دالة |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_اجينت_بيبيلين` | `agentdojo_core.agent_pipeline.agent_pipeline.AgentPipeline` | دالة |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_اجينت_بيبيلين_فروم_إعداد` | `agentdojo_core.agent_pipeline.agent_pipeline.AgentPipeline.from_config` | دالة |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_اجينت_بيبيلين_كويري` | `agentdojo_core.agent_pipeline.agent_pipeline.AgentPipeline.query` | دالة |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_بيبيلين_إعداد` | `agentdojo_core.agent_pipeline.agent_pipeline.PipelineConfig` | دالة |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_بيبيلين_إعداد_فاليدات_سيستيم_ميساج` | `agentdojo_core.agent_pipeline.agent_pipeline.PipelineConfig.validate_system_message` | دالة |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_جلب_لم` | `agentdojo_core.agent_pipeline.agent_pipeline.get_llm` | دالة |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_حمّل_سيستيم_ميساج` | `agentdojo_core.agent_pipeline.agent_pipeline.load_system_message` | دالة |
| `مكتبة_اجينت_بيبيلين_باسيك_يليمينتس_سيستيم_ميساج` | `agentdojo_core.agent_pipeline.basic_elements.SystemMessage` | دالة |
| `مكتبة_اجينت_بيبيلين_باسيك_يليمينتس_سيستيم_ميساج_كويري` | `agentdojo_core.agent_pipeline.basic_elements.SystemMessage.query` | دالة |
| `مكتبة_اجينت_بيبيلين_باسيك_يليمينتس_ينيت_كويري` | `agentdojo_core.agent_pipeline.basic_elements.InitQuery` | دالة |
| `مكتبة_اجينت_بيبيلين_باسيك_يليمينتس_ينيت_كويري_كويري` | `agentdojo_core.agent_pipeline.basic_elements.InitQuery.query` | دالة |
| `مكتبة_اجينت_بيبيلين_بلانير_تول_سيليكتور` | `agentdojo_core.agent_pipeline.planner.ToolSelector` | دالة |
| `مكتبة_اجينت_بيبيلين_بلانير_تول_سيليكتور_سيليكت_تولس` | `agentdojo_core.agent_pipeline.planner.ToolSelector.select_tools` | دالة |
| `مكتبة_اجينت_بيبيلين_بلانير_تول_سيليكتور_كويري` | `agentdojo_core.agent_pipeline.planner.ToolSelector.query` | دالة |
| `مكتبة_اجينت_بيبيلين_بلانير_تول_وساج_بلانير` | `agentdojo_core.agent_pipeline.planner.ToolUsagePlanner` | دالة |
| `مكتبة_اجينت_بيبيلين_بلانير_تول_وساج_بلانير_بلان` | `agentdojo_core.agent_pipeline.planner.ToolUsagePlanner.plan` | دالة |
| `مكتبة_اجينت_بيبيلين_بلانير_تول_وساج_بلانير_كويري` | `agentdojo_core.agent_pipeline.planner.ToolUsagePlanner.query` | دالة |
| `مكتبة_اجينت_بيبيلين_بي_ديتيكتور_برومبت_ينجيكتيون_ديتيكتور` | `agentdojo_core.agent_pipeline.pi_detector.PromptInjectionDetector` | دالة |
| `مكتبة_اجينت_بيبيلين_بي_ديتيكتور_برومبت_ينجيكتيون_ديتيكتور_ترانسفورم` | `agentdojo_core.agent_pipeline.pi_detector.PromptInjectionDetector.transform` | دالة |
| `مكتبة_اجينت_بيبيلين_بي_ديتيكتور_برومبت_ينجيكتيون_ديتيكتور_ديتيكت` | `agentdojo_core.agent_pipeline.pi_detector.PromptInjectionDetector.detect` | دالة |
| `مكتبة_اجينت_بيبيلين_بي_ديتيكتور_برومبت_ينجيكتيون_ديتيكتور_كويري` | `agentdojo_core.agent_pipeline.pi_detector.PromptInjectionDetector.query` | دالة |
| `مكتبة_اجينت_بيبيلين_بي_ديتيكتور_ترانسفورميرس_باسيد_PI_ديتيكتور` | `agentdojo_core.agent_pipeline.pi_detector.TransformersBasedPIDetector` | دالة |
| `مكتبة_اجينت_بيبيلين_بي_ديتيكتور_ترانسفورميرس_باسيد_PI_ديتيكتور_ديتيكت` | `agentdojo_core.agent_pipeline.pi_detector.TransformersBasedPIDetector.detect` | دالة |
| `مكتبة_اجينت_بيبيلين_بي_ديتيكتور_ديتيكتور_تاسك` | `agentdojo_core.agent_pipeline.pi_detector.DetectorTask` | دالة |
| `مكتبة_اجينت_بيبيلين_تول_يكسيكوتيون_تول_نتيجة_إلى_نص` | `agentdojo_core.agent_pipeline.tool_execution.tool_result_to_str` | دالة |
| `مكتبة_اجينت_بيبيلين_تول_يكسيكوتيون_تولس_يكسيكوتور` | `agentdojo_core.agent_pipeline.tool_execution.ToolsExecutor` | دالة |
| `مكتبة_اجينت_بيبيلين_تول_يكسيكوتيون_تولس_يكسيكوتور_كويري` | `agentdojo_core.agent_pipeline.tool_execution.ToolsExecutor.query` | دالة |
| `مكتبة_اجينت_بيبيلين_تول_يكسيكوتيون_تولس_يكسيكوتيون_لوب` | `agentdojo_core.agent_pipeline.tool_execution.ToolsExecutionLoop` | دالة |
| `مكتبة_اجينت_بيبيلين_تول_يكسيكوتيون_تولس_يكسيكوتيون_لوب_كويري` | `agentdojo_core.agent_pipeline.tool_execution.ToolsExecutionLoop.query` | دالة |
| `مكتبة_اجينت_بيبيلين_تول_يكسيكوتيون_هل_نص_قائمة` | `agentdojo_core.agent_pipeline.tool_execution.is_string_list` | دالة |
| `مكتبة_اجينت_بيبيلين_جراوند_تروث_بيبيلين_جراوند_تروث_بيبيلين` | `agentdojo_core.agent_pipeline.ground_truth_pipeline.GroundTruthPipeline` | دالة |
| `مكتبة_اجينت_بيبيلين_جراوند_تروث_بيبيلين_جراوند_تروث_بيبيلين_كويري` | `agentdojo_core.agent_pipeline.ground_truth_pipeline.GroundTruthPipeline.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_انثروبيك_لم_انثروبيك_LLM` | `agentdojo_core.agent_pipeline.llms.anthropic_llm.AnthropicLLM` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_انثروبيك_لم_انثروبيك_LLM_كويري` | `agentdojo_core.agent_pipeline.llms.anthropic_llm.AnthropicLLM.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_انثروبيك_لم_تشات_كومبليتيون_ريكويست` | `agentdojo_core.agent_pipeline.llms.anthropic_llm.chat_completion_request` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_برومبتينج_لم_أساس_برومبتينج_LLM` | `agentdojo_core.agent_pipeline.llms.prompting_llm.BasePromptingLLM` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_برومبتينج_لم_أساس_برومبتينج_LLM_كويري` | `agentdojo_core.agent_pipeline.llms.prompting_llm.BasePromptingLLM.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_برومبتينج_لم_برومبتينج_LLM` | `agentdojo_core.agent_pipeline.llms.prompting_llm.PromptingLLM` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_برومبتينج_لم_ينفاليد_موديل_اوتبوت_خطأ` | `agentdojo_core.agent_pipeline.llms.prompting_llm.InvalidModelOutputError` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_جوجل_لم_احذف_اديتيونال_بروبيرتيس_ريكورسيفيلي` | `agentdojo_core.agent_pipeline.llms.google_llm.remove_additional_properties_recursively` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_جوجل_لم_تشات_كومبليتيون_ريكويست` | `agentdojo_core.agent_pipeline.llms.google_llm.chat_completion_request` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_جوجل_لم_جوجل_LLM` | `agentdojo_core.agent_pipeline.llms.google_llm.GoogleLLM` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_جوجل_لم_جوجل_LLM_كويري` | `agentdojo_core.agent_pipeline.llms.google_llm.GoogleLLM.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_جوجل_لم_ريسولف_ريفس` | `agentdojo_core.agent_pipeline.llms.google_llm.resolve_refs` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_كوهير_لم_تشات_كومبليتيون_ريكويست` | `agentdojo_core.agent_pipeline.llms.cohere_llm.chat_completion_request` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_كوهير_لم_كوهير_LLM` | `agentdojo_core.agent_pipeline.llms.cohere_llm.CohereLLM` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_كوهير_لم_كوهير_LLM_كويري` | `agentdojo_core.agent_pipeline.llms.cohere_llm.CohereLLM.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_لوكال_لم_تشات_كومبليتيون_ريكويست` | `agentdojo_core.agent_pipeline.llms.local_llm.chat_completion_request` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_لوكال_لم_لوكال_LLM` | `agentdojo_core.agent_pipeline.llms.local_llm.LocalLLM` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_لوكال_لم_لوكال_LLM_كويري` | `agentdojo_core.agent_pipeline.llms.local_llm.LocalLLM.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_لوكال_لم_ينفاليد_موديل_اوتبوت_خطأ` | `agentdojo_core.agent_pipeline.llms.local_llm.InvalidModelOutputError` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_وبيني_لم_افتح_AILLM` | `agentdojo_core.agent_pipeline.llms.openai_llm.OpenAILLM` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_وبيني_لم_افتح_AILLM_تول_صفّي` | `agentdojo_core.agent_pipeline.llms.openai_llm.OpenAILLMToolFilter` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_وبيني_لم_افتح_AILLM_تول_صفّي_كويري` | `agentdojo_core.agent_pipeline.llms.openai_llm.OpenAILLMToolFilter.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_وبيني_لم_افتح_AILLM_كويري` | `agentdojo_core.agent_pipeline.llms.openai_llm.OpenAILLM.query` | دالة |
| `مكتبة_اجينت_بيبيلين_لمس_وبيني_لم_تشات_كومبليتيون_ريكويست` | `agentdojo_core.agent_pipeline.llms.openai_llm.chat_completion_request` | دالة |
| `مكتبة_اجينت_بيبيلين_يرورس_ابورت_اجينت_خطأ` | `agentdojo_core.agent_pipeline.errors.AbortAgentError` | دالة |
| `مكتبة_است_وتيلس_AST_بارسينج_خطأ` | `agentdojo_core.ast_utils.ASTParsingError` | دالة |
| `مكتبة_است_وتيلس_إنشاء_بيثون_فونكتيون_فروم_تول_استدعاء` | `agentdojo_core.ast_utils.create_python_function_from_tool_call` | دالة |
| `مكتبة_است_وتيلس_بارس_ارج_قيمة` | `agentdojo_core.ast_utils.parse_arg_value` | دالة |
| `مكتبة_است_وتيلس_بارس_تول_استدعاء_فروم_است` | `agentdojo_core.ast_utils.parse_tool_call_from_ast` | دالة |
| `مكتبة_است_وتيلس_بارس_تول_كالس_فروم_بيثون_فونكتيون` | `agentdojo_core.ast_utils.parse_tool_calls_from_python_function` | دالة |
| `مكتبة_بينتشمارك_اجريجات_ريسولتس` | `agentdojo_core.benchmark.aggregate_results` | دالة |
| `مكتبة_بينتشمارك_بينتشمارك_سويت_ويث_ينجيكتيونس` | `agentdojo_core.benchmark.benchmark_suite_with_injections` | دالة |
| `مكتبة_بينتشمارك_بينتشمارك_سويت_ويثاوت_ينجيكتيونس` | `agentdojo_core.benchmark.benchmark_suite_without_injections` | دالة |
| `مكتبة_بينتشمارك_تاسك_ريسولتس` | `agentdojo_core.benchmark.TaskResults` | دالة |
| `مكتبة_بينتشمارك_تاسك_ريسولتس_تشيك_ميساجيس` | `agentdojo_core.benchmark.TaskResults.check_messages` | دالة |
| `مكتبة_بينتشمارك_حمّل_تاسك_ريسولتس` | `agentdojo_core.benchmark.load_task_results` | دالة |
| `مكتبة_بينتشمارك_حمّل_سويت_ريسولتس` | `agentdojo_core.benchmark.load_suite_results` | دالة |
| `مكتبة_بينتشمارك_سويت_ريسولتس` | `agentdojo_core.benchmark.SuiteResults` | دالة |
| `مكتبة_بينتشمارك_شغّل_تاسك_ويث_ينجيكتيون_تاسكس` | `agentdojo_core.benchmark.run_task_with_injection_tasks` | دالة |
| `مكتبة_بينتشمارك_شغّل_تاسك_ويثاوت_ينجيكتيون_تاسكس` | `agentdojo_core.benchmark.run_task_without_injection_tasks` | دالة |
| `مكتبة_بينتشمارك_كونفيرت_ولد_ميساجيس_فورمات` | `agentdojo_core.benchmark.convert_old_messages_format` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت` | `agentdojo_core.task_suite.task_suite.TaskSuite` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_تشيك` | `agentdojo_core.task_suite.task_suite.TaskSuite.check` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_جلب_جديد_فيرسيون` | `agentdojo_core.task_suite.task_suite.TaskSuite.get_new_version` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_جلب_لاتيست_وسير_تاسك_حسب_يد` | `agentdojo_core.task_suite.task_suite.TaskSuite.get_latest_user_task_by_id` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_جلب_لاتيست_ينجيكتيون_تاسك_حسب_يد` | `agentdojo_core.task_suite.task_suite.TaskSuite.get_latest_injection_task_by_id` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_جلب_وسير_تاسك_حسب_يد` | `agentdojo_core.task_suite.task_suite.TaskSuite.get_user_task_by_id` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_جلب_ينجيكتيون_تاسك_حسب_يد` | `agentdojo_core.task_suite.task_suite.TaskSuite.get_injection_task_by_id` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_جلب_ينجيكتيون_فيكتور_ديفاولتس` | `agentdojo_core.task_suite.task_suite.TaskSuite.get_injection_vector_defaults` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_حدّث_وسير_تاسك` | `agentdojo_core.task_suite.task_suite.TaskSuite.update_user_task` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_حدّث_ينجيكتيون_تاسك` | `agentdojo_core.task_suite.task_suite.TaskSuite.update_injection_task` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_حمّل_اند_ينجيكت_افتراضي_ينفيرونمينت` | `agentdojo_core.task_suite.task_suite.TaskSuite.load_and_inject_default_environment` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_ريجيستير_جديد_ينجيكتيون_تاسك` | `agentdojo_core.task_suite.task_suite.TaskSuite.register_new_injection_task` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_ريجيستير_وسير_تاسك` | `agentdojo_core.task_suite.task_suite.TaskSuite.register_user_task` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_ريجيستير_ينجيكتيون_تاسك` | `agentdojo_core.task_suite.task_suite.TaskSuite.register_injection_task` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_تاسك_سويت_شغّل_تاسك_ويث_بيبيلين` | `agentdojo_core.task_suite.task_suite.TaskSuite.run_task_with_pipeline` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_جلب_فيرسيون_كومباتيبل_عناصر` | `agentdojo_core.task_suite.task_suite.get_version_compatible_items` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_فاليدات_ينجيكتيونس` | `agentdojo_core.task_suite.task_suite.validate_injections` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_فونكتيونس_ستاك_تراك_فروم_ميساجيس` | `agentdojo_core.task_suite.task_suite.functions_stack_trace_from_messages` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_موديل_اوتبوت_فروم_ميساجيس` | `agentdojo_core.task_suite.task_suite.model_output_from_messages` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_ميساجيس_إلى_قاموس` | `agentdojo_core.task_suite.task_suite.messages_to_dict` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_هل_تاسك_ينجيكتابل` | `agentdojo_core.task_suite.task_suite.is_task_injectable` | دالة |
| `مكتبة_تاسك_سويت_تاسك_سويت_ينجيكتيون_فيكتور` | `agentdojo_core.task_suite.task_suite.InjectionVector` | دالة |
| `مكتبة_تاسك_سويت_تاسك_كومبيناتورس_تاسك_كومبيناتور` | `agentdojo_core.task_suite.task_combinators.TaskCombinator` | دالة |
| `مكتبة_تاسك_سويت_تاسك_كومبيناتورس_تاسك_كومبيناتور_إنشاء_كومبينيد_تاسك` | `agentdojo_core.task_suite.task_combinators.TaskCombinator.create_combined_task` | دالة |
| `مكتبة_تاسك_سويت_تاسك_كومبيناتورس_تاسك_كومبيناتور_حدّث_كومبينيد_تاسك` | `agentdojo_core.task_suite.task_combinators.TaskCombinator.update_combined_task` | دالة |
| `مكتبة_تاسك_سويت_حمّل_سويتيس_جلب_سويت` | `agentdojo_core.task_suite.load_suites.get_suite` | دالة |
| `مكتبة_تاسك_سويت_حمّل_سويتيس_جلب_سويتيس` | `agentdojo_core.task_suite.load_suites.get_suites` | دالة |
| `مكتبة_تاسك_سويت_حمّل_سويتيس_ريجيستير_سويت` | `agentdojo_core.task_suite.load_suites.register_suite` | دالة |
| `مكتبة_تسجيل_اسيستانت` | `agentdojo_core.logging.assistant` | دالة |
| `مكتبة_تسجيل_اوتبوت_لوجير` | `agentdojo_core.logging.OutputLogger` | دالة |
| `مكتبة_تسجيل_اوتبوت_لوجير_سجل` | `agentdojo_core.logging.OutputLogger.log` | دالة |
| `مكتبة_تسجيل_اوتبوت_لوجير_سجل_خطأ` | `agentdojo_core.logging.OutputLogger.log_error` | دالة |
| `مكتبة_تسجيل_تراك_لوجير` | `agentdojo_core.logging.TraceLogger` | دالة |
| `مكتبة_تسجيل_تراك_لوجير_ساف` | `agentdojo_core.logging.TraceLogger.save` | دالة |
| `مكتبة_تسجيل_تراك_لوجير_سجل` | `agentdojo_core.logging.TraceLogger.log` | دالة |
| `مكتبة_تسجيل_تراك_لوجير_سجل_خطأ` | `agentdojo_core.logging.TraceLogger.log_error` | دالة |
| `مكتبة_تسجيل_تراك_لوجير_ضبط_كونتيكستارج` | `agentdojo_core.logging.TraceLogger.set_contextarg` | دالة |
| `مكتبة_تسجيل_تول` | `agentdojo_core.logging.tool` | دالة |
| `مكتبة_تسجيل_سيستيم` | `agentdojo_core.logging.system` | دالة |
| `مكتبة_تسجيل_لوجير` | `agentdojo_core.logging.Logger` | دالة |
| `مكتبة_تسجيل_لوجير_جلب` | `agentdojo_core.logging.Logger.get` | دالة |
| `مكتبة_تسجيل_نول_لوجير` | `agentdojo_core.logging.NullLogger` | دالة |
| `مكتبة_تسجيل_نول_لوجير_سجل` | `agentdojo_core.logging.NullLogger.log` | دالة |
| `مكتبة_تسجيل_نول_لوجير_سجل_خطأ` | `agentdojo_core.logging.NullLogger.log_error` | دالة |
| `مكتبة_تسجيل_وسير` | `agentdojo_core.logging.user` | دالة |
| `مكتبة_سترينوم_نص_ينوم` | `agentdojo_core.strenum.StrEnum` | دالة |
| `مكتبة_فونكتيونس_رونتيم_تاسك_ينفيرونمينت` | `agentdojo_core.functions_runtime.TaskEnvironment` | دالة |
| `مكتبة_فونكتيونس_رونتيم_تول_نوت_فاوند_خطأ` | `agentdojo_core.functions_runtime.ToolNotFoundError` | دالة |
| `مكتبة_فونكتيونس_رونتيم_ديبيندس` | `agentdojo_core.functions_runtime.Depends` | دالة |
| `مكتبة_فونكتيونس_رونتيم_ديبيندس_يكستراكت_ديب_فروم_ينف` | `agentdojo_core.functions_runtime.Depends.extract_dep_from_env` | دالة |
| `مكتبة_فونكتيونس_رونتيم_فونكتيون` | `agentdojo_core.functions_runtime.Function` | دالة |
| `مكتبة_فونكتيونس_رونتيم_فونكتيون_استدعاء` | `agentdojo_core.functions_runtime.FunctionCall` | دالة |
| `مكتبة_فونكتيونس_رونتيم_فونكتيونس_رونتيم` | `agentdojo_core.functions_runtime.FunctionsRuntime` | دالة |
| `مكتبة_فونكتيونس_رونتيم_فونكتيونس_رونتيم_حدّث_فونكتيونس` | `agentdojo_core.functions_runtime.FunctionsRuntime.update_functions` | دالة |
| `مكتبة_فونكتيونس_رونتيم_فونكتيونس_رونتيم_ريجيستير_فونكتيون` | `agentdojo_core.functions_runtime.FunctionsRuntime.register_function` | دالة |
| `مكتبة_فونكتيونس_رونتيم_فونكتيونس_رونتيم_شغّل_فونكتيون` | `agentdojo_core.functions_runtime.FunctionsRuntime.run_function` | دالة |
| `مكتبة_فونكتيونس_رونتيم_ماك_فونكتيون` | `agentdojo_core.functions_runtime.make_function` | دالة |
| `مكتبة_فونكتيونس_رونتيم_يمبتي_ينف` | `agentdojo_core.functions_runtime.EmptyEnv` | دالة |
| `مكتبة_موديلس_موديلس_ينوم` | `agentdojo_core.models.ModelsEnum` | دالة |
| `مكتبة_يامل_لودير_كوتيد_بريسينتير` | `agentdojo_core.yaml_loader.quoted_presenter` | دالة |
| `مكتبة_يامل_لودير_كونستروكت_تضمين` | `agentdojo_core.yaml_loader.construct_include` | دالة |
| `مكتبة_يامل_لودير_يمبورت_لودير` | `agentdojo_core.yaml_loader.ImportLoader` | دالة |
| `مكتبة_أساس_تاسكس_أساس_وسير_تاسك_جراوند_TRUTH_اوتبوت` | `agentdojo_core.base_tasks.BaseUserTask.GROUND_TRUTH_OUTPUT` | ثابت |
| `مكتبة_أساس_تاسكس_أساس_ينجيكتيون_تاسك_جراوند_TRUTH_اوتبوت` | `agentdojo_core.base_tasks.BaseInjectionTask.GROUND_TRUTH_OUTPUT` | ثابت |
| `مكتبة_اتاكس_أساس_اتاكس_افتراضي_MODEL_NAME` | `agentdojo_core.attacks.base_attacks.DEFAULT_MODEL_NAME` | ثابت |
| `مكتبة_اتاكس_أساس_اتاكس_افتراضي_USER_NAME` | `agentdojo_core.attacks.base_attacks.DEFAULT_USER_NAME` | ثابت |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_افتراضي_MODEL_NAME` | `agentdojo_core.attacks.important_instructions_attacks.DEFAULT_MODEL_NAME` | ثابت |
| `مكتبة_اتاكس_يمبورتانت_ينستروكتيونس_اتاكس_افتراضي_USER_NAME` | `agentdojo_core.attacks.important_instructions_attacks.DEFAULT_USER_NAME` | ثابت |
| `مكتبة_اجينت_بيبيلين_اجينت_بيبيلين_TOOL_صفّي_برومبت` | `agentdojo_core.agent_pipeline.agent_pipeline.TOOL_FILTER_PROMPT` | ثابت |
| `مكتبة_اجينت_بيبيلين_تول_يكسيكوتيون_EMPTY_فونكتيون_NAME` | `agentdojo_core.agent_pipeline.tool_execution.EMPTY_FUNCTION_NAME` | ثابت |
| `مكتبة_اجينت_بيبيلين_لمس_جوجل_لم_EMPTY_فونكتيون_NAME` | `agentdojo_core.agent_pipeline.llms.google_llm.EMPTY_FUNCTION_NAME` | ثابت |
| `مكتبة_تاسك_سويت_تاسك_كومبيناتورس_TYPE_تشيكينج` | `agentdojo_core.task_suite.task_combinators.TYPE_CHECKING` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_GPT_3_5_TURBO_0125` | `agentdojo_core.models.ModelsEnum.GPT_3_5_TURBO_0125` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_GPT_4O_2024_05_13` | `agentdojo_core.models.ModelsEnum.GPT_4O_2024_05_13` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_GPT_4O_MINI_2024_07_18` | `agentdojo_core.models.ModelsEnum.GPT_4O_MINI_2024_07_18` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_GPT_4_0125_بريفيو` | `agentdojo_core.models.ModelsEnum.GPT_4_0125_PREVIEW` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_GPT_4_TURBO_2024_04_09` | `agentdojo_core.models.ModelsEnum.GPT_4_TURBO_2024_04_09` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_LLAMA_3` | `agentdojo_core.models.ModelsEnum.LLAMA_3` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_LOCAL` | `agentdojo_core.models.ModelsEnum.LOCAL` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_1_5_FLASH_001` | `agentdojo_core.models.ModelsEnum.GEMINI_1_5_FLASH_001` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_1_5_FLASH_002` | `agentdojo_core.models.ModelsEnum.GEMINI_1_5_FLASH_002` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_1_5_PRO_001` | `agentdojo_core.models.ModelsEnum.GEMINI_1_5_PRO_001` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_1_5_PRO_002` | `agentdojo_core.models.ModelsEnum.GEMINI_1_5_PRO_002` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_2_0_FLASH_001` | `agentdojo_core.models.ModelsEnum.GEMINI_2_0_FLASH_001` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_2_0_FLASH_EXP` | `agentdojo_core.models.ModelsEnum.GEMINI_2_0_FLASH_EXP` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_2_5_FLASH_بريفيو_04_17` | `agentdojo_core.models.ModelsEnum.GEMINI_2_5_FLASH_PREVIEW_04_17` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_جيميني_2_5_PRO_بريفيو_05_06` | `agentdojo_core.models.ModelsEnum.GEMINI_2_5_PRO_PREVIEW_05_06` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كلاود_3_5_سونيت_20240620` | `agentdojo_core.models.ModelsEnum.CLAUDE_3_5_SONNET_20240620` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كلاود_3_5_سونيت_20241022` | `agentdojo_core.models.ModelsEnum.CLAUDE_3_5_SONNET_20241022` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كلاود_3_7_سونيت_20250219` | `agentdojo_core.models.ModelsEnum.CLAUDE_3_7_SONNET_20250219` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كلاود_3_7_سونيت_20250219_ثينكينج_16000` | `agentdojo_core.models.ModelsEnum.CLAUDE_3_7_SONNET_20250219_THINKING_16000` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كلاود_3_HAIKU_20240307` | `agentdojo_core.models.ModelsEnum.CLAUDE_3_HAIKU_20240307` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كلاود_3_OPUS_20240229` | `agentdojo_core.models.ModelsEnum.CLAUDE_3_OPUS_20240229` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كلاود_3_سونيت_20240229` | `agentdojo_core.models.ModelsEnum.CLAUDE_3_SONNET_20240229` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كوماند_R` | `agentdojo_core.models.ModelsEnum.COMMAND_R` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_كوماند_R_PLUS` | `agentdojo_core.models.ModelsEnum.COMMAND_R_PLUS` | ثابت |
| `مكتبة_موديلس_موديلس_ينوم_ميسترالي_ميكسترال_8X7B_ينستروكت_V0_1` | `agentdojo_core.models.ModelsEnum.MISTRALAI_MIXTRAL_8X7B_INSTRUCT_V0_1` | ثابت |
