Last updated: 2026-12-07

# مكتبة fastcrud للغة APL

مكتبة fastcrud للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `fastcrud`.

## التثبيت

```
عمار مكتبة تحميل fastcrud
```

أو من داخل مشروعك:

```apl
استورد fastcrud
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `fastcrud`، فلازم تكون متسطبة:

```
pip install fastcrud
```

## الكلمات اللي بتضيفها

**220 عنصراً عربياً** (الدوال: 208، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فاستكرود_أنواع_جلب_مولتي_ريسبونس_قاموس` | `fastcrud.types.GetMultiResponseDict` | دالة |
| `فاستكرود_أنواع_جلب_مولتي_ريسبونس_موديل` | `fastcrud.types.GetMultiResponseModel` | دالة |
| `فاستكرود_أنواع_وبسيرت_مولتي_ريسبونس_قاموس` | `fastcrud.types.UpsertMultiResponseDict` | دالة |
| `فاستكرود_أنواع_وبسيرت_مولتي_ريسبونس_موديل` | `fastcrud.types.UpsertMultiResponseModel` | دالة |
| `فاستكرود_فاستابي_ديبيندينسيس_إنشاء_اوتو_فيلد_ينجيكتور` | `fastcrud.fastapi_dependencies.create_auto_field_injector` | دالة |
| `فاستكرود_فاستابي_ديبيندينسيس_إنشاء_ديناميك_فيلتيرس` | `fastcrud.fastapi_dependencies.create_dynamic_filters` | دالة |
| `فاستكرود_فاستابي_ديبيندينسيس_ابلي_موديل_بك` | `fastcrud.fastapi_dependencies.apply_model_pk` | دالة |
| `فاستكرود_فاستابي_ديبيندينسيس_ينجيكت_ديبيندينسيس` | `fastcrud.fastapi_dependencies.inject_dependencies` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_بريماري_مفاتيح_ماتشينج` | `fastcrud.crud.policy_enforcement.primary_keys_matching` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_بريماري_مفتاح_من` | `fastcrud.crud.policy_enforcement.primary_key_of` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_بريماري_مفتاح_ين` | `fastcrud.crud.policy_enforcement.primary_key_in` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_رو_ين_ريتش` | `fastcrud.crud.policy_enforcement.row_in_reach` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ريفوس_روس_فيلينج_تشيك` | `fastcrud.crud.policy_enforcement.refuse_rows_failing_check` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ريفوس_ريلاتيونشيب_بيانات` | `fastcrud.crud.policy_enforcement.refuse_relationship_data` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ريفوس_ستشيما_ريكويرينج_هيدين` | `fastcrud.crud.policy_enforcement.refuse_schema_requiring_hidden` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ريفوس_كولومنس_ثات_ار_نوت_كولومنس` | `fastcrud.crud.policy_enforcement.refuse_columns_that_are_not_columns` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ريفوس_هيدين_ينبوت` | `fastcrud.crud.policy_enforcement.refuse_hidden_input` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ريفوس_ونوريتابل_بيانات` | `fastcrud.crud.policy_enforcement.refuse_unwritable_data` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_كونديتيونس_ين_ريتش` | `fastcrud.crud.policy_enforcement.conditions_in_reach` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_مفاتيح_ين_ريتش` | `fastcrud.crud.policy_enforcement.keys_in_reach` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_هيدين_كولومن_مفاتيح` | `fastcrud.crud.policy_enforcement.hidden_column_keys` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_هيدين_كولومنس_من` | `fastcrud.crud.policy_enforcement.hidden_columns_of` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ويثاوت_هيدين_فيلدس` | `fastcrud.crud.policy_enforcement.without_hidden_fields` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_ويثاوت_هيدين_كولومنس` | `fastcrud.crud.policy_enforcement.without_hidden_columns` | دالة |
| `فاستكرود_كرود_بوليسي_ينفورسيمينت_يكسيستينج_مفاتيح` | `fastcrud.crud.policy_enforcement.existing_keys` | دالة |
| `فاستكرود_كرود_بيانات_بريباراتيون_بريبار_حدّث_بيانات` | `fastcrud.crud.data_preparation.prepare_update_data` | دالة |
| `فاستكرود_كرود_بيانات_بريباراتيون_ينستانتيات_ريلاتيد_وبجيكتس` | `fastcrud.crud.data_preparation.instantiate_related_objects` | دالة |
| `فاستكرود_كرود_داتاباس_سبيسيفيك_وبسيرت_مولتي_بوستجريسقل` | `fastcrud.crud.database_specific.upsert_multi_postgresql` | دالة |
| `فاستكرود_كرود_داتاباس_سبيسيفيك_وبسيرت_مولتي_سقليت` | `fastcrud.crud.database_specific.upsert_multi_sqlite` | دالة |
| `فاستكرود_كرود_داتاباس_سبيسيفيك_وبسيرت_مولتي_ميسقل` | `fastcrud.crud.database_specific.upsert_multi_mysql` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD` | `fastcrud.crud.fast_crud.FastCRUD` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_إنشاء` | `fastcrud.crud.fast_crud.FastCRUD.create` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_احذف` | `fastcrud.crud.fast_crud.FastCRUD.delete` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_جلب` | `fastcrud.crud.fast_crud.FastCRUD.get` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_جلب_جوينيد` | `fastcrud.crud.fast_crud.FastCRUD.get_joined` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_جلب_مولتي` | `fastcrud.crud.fast_crud.FastCRUD.get_multi` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_جلب_مولتي_جوينيد` | `fastcrud.crud.fast_crud.FastCRUD.get_multi_joined` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_جلب_مولتي_حسب_كورسور` | `fastcrud.crud.fast_crud.FastCRUD.get_multi_by_cursor` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_حدّث` | `fastcrud.crud.fast_crud.FastCRUD.update` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_دب_احذف` | `fastcrud.crud.fast_crud.FastCRUD.db_delete` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_سيليكت` | `fastcrud.crud.fast_crud.FastCRUD.select` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_عدد` | `fastcrud.crud.fast_crud.FastCRUD.count` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_وبسيرت` | `fastcrud.crud.fast_crud.FastCRUD.upsert` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_وبسيرت_مولتي` | `fastcrud.crud.fast_crud.FastCRUD.upsert_multi` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_ويث_بوليسي` | `fastcrud.crud.fast_crud.FastCRUD.with_policy` | دالة |
| `فاستكرود_كرود_فاست_كرود_فاست_CRUD_يكسيستس` | `fastcrud.crud.fast_crud.FastCRUD.exists` | دالة |
| `فاستكرود_كرود_فاليداتيون_ريفوس_ويثاوت_فيلتيرس` | `fastcrud.crud.validation.refuse_without_filters` | دالة |
| `فاستكرود_كرود_فاليداتيون_فاليدات_باجيناتيون_بارامس` | `fastcrud.crud.validation.validate_pagination_params` | دالة |
| `فاستكرود_كرود_فاليداتيون_فاليدات_جوينيد_كويري_بارامس` | `fastcrud.crud.validation.validate_joined_query_params` | دالة |
| `فاستكرود_كرود_فاليداتيون_فاليدات_حدّث_احذف_وبيراتيون` | `fastcrud.crud.validation.validate_update_delete_operation` | دالة |
| `فاستكرود_كرود_يكسيكوتيون_هاندل_جوينيد_فيلتيرس_ديليجاتيون` | `fastcrud.crud.execution.handle_joined_filters_delegation` | دالة |
| `فاستكرود_كرود_يكسيكوتيون_يكسيكوت_حدّث_اند_ريتورن_ريسبونس` | `fastcrud.crud.execution.execute_update_and_return_response` | دالة |
| `فاستكرود_كور_إعداد_اربط_كونفيجس_اربط_إعداد` | `fastcrud.core.config.join_configs.JoinConfig` | دالة |
| `فاستكرود_كور_إعداد_اربط_كونفيجس_اربط_إعداد_تشيك_فاليد_اربط_نوع` | `fastcrud.core.config.join_configs.JoinConfig.check_valid_join_type` | دالة |
| `فاستكرود_كور_إعداد_اربط_كونفيجس_اربط_إعداد_تشيك_فاليد_ريلاتيونشيب_نوع` | `fastcrud.core.config.join_configs.JoinConfig.check_valid_relationship_type` | دالة |
| `فاستكرود_كور_إعداد_اربط_كونفيجس_اربط_إعداد_تشيك_نيستيد_حد_اربط_نوع` | `fastcrud.core.config.join_configs.JoinConfig.check_nested_limit_join_type` | دالة |
| `فاستكرود_كور_إعداد_اربط_كونفيجس_اربط_إعداد_تشيك_وهير_كونديتيونس` | `fastcrud.core.config.join_configs.JoinConfig.check_where_conditions` | دالة |
| `فاستكرود_كور_إعداد_اربط_كونفيجس_عدد_إعداد` | `fastcrud.core.config.join_configs.CountConfig` | دالة |
| `فاستكرود_كور_إعداد_اربط_كونفيجس_عدد_إعداد_تشيك_وهير_كونديتيونس` | `fastcrud.core.config.join_configs.CountConfig.check_where_conditions` | دالة |
| `فاستكرود_كور_إعداد_بوليسي_كونفيجس_بوليسي_إعداد` | `fastcrud.core.config.policy_configs.PolicyConfig` | دالة |
| `فاستكرود_كور_إعداد_بوليسي_كونفيجس_بوليسي_إعداد_تشيك_إنشاء` | `fastcrud.core.config.policy_configs.PolicyConfig.check_create` | دالة |
| `فاستكرود_كور_إعداد_بوليسي_كونفيجس_بوليسي_إعداد_تشيك_رول` | `fastcrud.core.config.policy_configs.PolicyConfig.check_rule` | دالة |
| `فاستكرود_كور_إعداد_بوليسي_كونفيجس_بوليسي_إعداد_تشيك_كونديتيونس` | `fastcrud.core.config.policy_configs.PolicyConfig.check_conditions` | دالة |
| `فاستكرود_كور_إعداد_بوليسي_كونفيجس_بوليسي_إعداد_تشيك_كونديتيونس_فور` | `fastcrud.core.config.policy_configs.PolicyConfig.check_conditions_for` | دالة |
| `فاستكرود_كور_إعداد_بوليسي_كونفيجس_بوليسي_إعداد_جرانتس` | `fastcrud.core.config.policy_configs.PolicyConfig.grants` | دالة |
| `فاستكرود_كور_إعداد_بوليسي_كونفيجس_بوليسي_إعداد_رو_كونديتيونس` | `fastcrud.core.config.policy_configs.PolicyConfig.row_conditions` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_CRUD_ميثودس` | `fastcrud.core.config.crud_configs.CRUDMethods` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_CRUD_ميثودس_تشيك_فاليد_ميثود` | `fastcrud.core.config.crud_configs.CRUDMethods.check_valid_method` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_إنشاء_إعداد` | `fastcrud.core.config.crud_configs.CreateConfig` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_إنشاء_إعداد_تشيك_اوتو_فيلدس` | `fastcrud.core.config.crud_configs.CreateConfig.check_auto_fields` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_احذف_إعداد` | `fastcrud.core.config.crud_configs.DeleteConfig` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_احذف_إعداد_تشيك_اوتو_فيلدس` | `fastcrud.core.config.crud_configs.DeleteConfig.check_auto_fields` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_حدّث_إعداد` | `fastcrud.core.config.crud_configs.UpdateConfig` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_حدّث_إعداد_تشيك_اوتو_فيلدس` | `fastcrud.core.config.crud_configs.UpdateConfig.check_auto_fields` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_صفّي_إعداد` | `fastcrud.core.config.crud_configs.FilterConfig` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_صفّي_إعداد_بارس_جوينيد_صفّي` | `fastcrud.core.config.crud_configs.FilterConfig.parse_joined_filter` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_صفّي_إعداد_تشيك_صفّي_أنواع` | `fastcrud.core.config.crud_configs.FilterConfig.check_filter_types` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_صفّي_إعداد_جلب_بارامس` | `fastcrud.core.config.crud_configs.FilterConfig.get_params` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_صفّي_إعداد_هل_جوينيد_صفّي` | `fastcrud.core.config.crud_configs.FilterConfig.is_joined_filter` | دالة |
| `فاستكرود_كور_إعداد_كرود_كونفيجس_فاليدات_جوينيد_صفّي_مسار` | `fastcrud.core.config.crud_configs.validate_joined_filter_path` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور` | `fastcrud.core.join_processing.JoinProcessor` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور_بروسيس_مولتي_اربط` | `fastcrud.core.join_processing.JoinProcessor.process_multi_join` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور_بروسيس_واحد_إلى_كثير_اربط` | `fastcrud.core.join_processing.JoinProcessor.process_one_to_many_join` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور_بروسيس_واحد_إلى_واحد_اربط` | `fastcrud.core.join_processing.JoinProcessor.process_one_to_one_join` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور_جلب_اربط_ينسبيكتور` | `fastcrud.core.join_processing.JoinProcessor.get_join_inspector` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور_ديدوبليكات_اند_رتّب_اربط_عناصر` | `fastcrud.core.join_processing.JoinProcessor.deduplicate_and_sort_join_items` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور_فاليدات_ستشيما_كومباتيبيليتي` | `fastcrud.core.join_processing.JoinProcessor.validate_schema_compatibility` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_اربط_بروسيسور_ينيتياليز_بر_نيستيد_بيانات` | `fastcrud.core.join_processing.JoinProcessor.initialize_pre_nested_data` | دالة |
| `فاستكرود_كور_اربط_بروسيسينج_هاندل_نول_بريماري_مفتاح_مولتي_اربط` | `fastcrud.core.join_processing.handle_null_primary_key_multi_join` | دالة |
| `فاستكرود_كور_باجيناتيون_إنشاء_باجيناتيد_ريسبونس` | `fastcrud.core.pagination.create_paginated_response` | دالة |
| `فاستكرود_كور_باجيناتيون_إنشاء_قائمة_ريسبونس` | `fastcrud.core.pagination.create_list_response` | دالة |
| `فاستكرود_كور_باجيناتيون_باجيناتيد_ريسبونس` | `fastcrud.core.pagination.paginated_response` | دالة |
| `فاستكرود_كور_باجيناتيون_باجيناتيد_ريكويست_كويري` | `fastcrud.core.pagination.PaginatedRequestQuery` | دالة |
| `فاستكرود_كور_باجيناتيون_باجيناتيد_قائمة_ريسبونس` | `fastcrud.core.pagination.PaginatedListResponse` | دالة |
| `فاستكرود_كور_باجيناتيون_قائمة_ريسبونس` | `fastcrud.core.pagination.ListResponse` | دالة |
| `فاستكرود_كور_باجيناتيون_كورسور_باجيناتيد_ريكويست_كويري` | `fastcrud.core.pagination.CursorPaginatedRequestQuery` | دالة |
| `فاستكرود_كور_باجيناتيون_كورسور_باجيناتيد_ريكويست_كويري_كويرك_كورسور` | `fastcrud.core.pagination.CursorPaginatedRequestQuery.coerce_cursor` | دالة |
| `فاستكرود_كور_باجيناتيون_كومبوت_وفسيت` | `fastcrud.core.pagination.compute_offset` | دالة |
| `فاستكرود_كور_بروتوكولس_CRUD_ينستانك` | `fastcrud.core.protocols.CRUDInstance` | دالة |
| `فاستكرود_كور_بروتوكولس_CRUD_ينستانك_جلب_مولتي_جوينيد` | `fastcrud.core.protocols.CRUDInstance.get_multi_joined` | دالة |
| `فاستكرود_كور_بروتوكولس_بيانات_بروسيسور` | `fastcrud.core.protocols.DataProcessor` | دالة |
| `فاستكرود_كور_بروتوكولس_بيانات_بروسيسور_بروسيس_جوينيد_بيانات` | `fastcrud.core.protocols.DataProcessor.process_joined_data` | دالة |
| `فاستكرود_كور_بروتوكولس_داتاباس_ادابتير` | `fastcrud.core.protocols.DatabaseAdapter` | دالة |
| `فاستكرود_كور_بروتوكولس_داتاباس_ادابتير_جلب_دياليكت_اسم` | `fastcrud.core.protocols.DatabaseAdapter.get_dialect_name` | دالة |
| `فاستكرود_كور_بروتوكولس_داتاباس_ادابتير_سوبورتس_ريتورنينج_كلاوس` | `fastcrud.core.protocols.DatabaseAdapter.supports_returning_clause` | دالة |
| `فاستكرود_كور_بروتوكولس_داتاباس_ادابتير_سوبورتس_وبسيرت` | `fastcrud.core.protocols.DatabaseAdapter.supports_upsert` | دالة |
| `فاستكرود_كور_بروتوكولس_داتاباس_ادابتير_وبسيرت_مولتيبل` | `fastcrud.core.protocols.DatabaseAdapter.upsert_multiple` | دالة |
| `فاستكرود_كور_بروتوكولس_ريسبونس_فورماتير` | `fastcrud.core.protocols.ResponseFormatter` | دالة |
| `فاستكرود_كور_بروتوكولس_ريسبونس_فورماتير_فورمات_جوينيد_ريسبونس` | `fastcrud.core.protocols.ResponseFormatter.format_joined_response` | دالة |
| `فاستكرود_كور_بروتوكولس_ريسبونس_فورماتير_فورمات_سينجل_ريسبونس` | `fastcrud.core.protocols.ResponseFormatter.format_single_response` | دالة |
| `فاستكرود_كور_بروتوكولس_ريسبونس_فورماتير_فورمات_مولتي_ريسبونس` | `fastcrud.core.protocols.ResponseFormatter.format_multi_response` | دالة |
| `فاستكرود_كور_بروتوكولس_صفّي_بروسيسور` | `fastcrud.core.protocols.FilterProcessor` | دالة |
| `فاستكرود_كور_بروتوكولس_صفّي_بروسيسور_بارس_فيلتيرس` | `fastcrud.core.protocols.FilterProcessor.parse_filters` | دالة |
| `فاستكرود_كور_بروتوكولس_صفّي_بروسيسور_سيبارات_جوينيد_فيلتيرس` | `fastcrud.core.protocols.FilterProcessor.separate_joined_filters` | دالة |
| `فاستكرود_كور_بروتوكولس_فاليداتيون_بروسيسور` | `fastcrud.core.protocols.ValidationProcessor` | دالة |
| `فاستكرود_كور_بروتوكولس_فاليداتيون_بروسيسور_فاليدات_باجيناتيون_بارامس` | `fastcrud.core.protocols.ValidationProcessor.validate_pagination_params` | دالة |
| `فاستكرود_كور_بروتوكولس_فاليداتيون_بروسيسور_فاليدات_جوينيد_كويري_بارامس` | `fastcrud.core.protocols.ValidationProcessor.validate_joined_query_params` | دالة |
| `فاستكرود_كور_بروتوكولس_فاليداتيون_بروسيسور_فاليدات_حدّث_احذف_وبيراتيون` | `fastcrud.core.protocols.ValidationProcessor.validate_update_delete_operation` | دالة |
| `فاستكرود_كور_بروتوكولس_كويري_بويلدير` | `fastcrud.core.protocols.QueryBuilder` | دالة |
| `فاستكرود_كور_بروتوكولس_كويري_بويلدير_ابلي_باجيناتيون` | `fastcrud.core.protocols.QueryBuilder.apply_pagination` | دالة |
| `فاستكرود_كور_بروتوكولس_كويري_بويلدير_ابلي_سورتينج` | `fastcrud.core.protocols.QueryBuilder.apply_sorting` | دالة |
| `فاستكرود_كور_بروتوكولس_كويري_بويلدير_ابلي_فيلتيرس` | `fastcrud.core.protocols.QueryBuilder.apply_filters` | دالة |
| `فاستكرود_كور_بروتوكولس_كويري_بويلدير_بويلد_أساس_سيليكت` | `fastcrud.core.protocols.QueryBuilder.build_base_select` | دالة |
| `فاستكرود_كور_بروتوكولس_موديل_ينتروسبيكتور` | `fastcrud.core.protocols.ModelIntrospector` | دالة |
| `فاستكرود_كور_بروتوكولس_موديل_ينتروسبيكتور_جلب_بريماري_مفاتيح` | `fastcrud.core.protocols.ModelIntrospector.get_primary_keys` | دالة |
| `فاستكرود_كور_بروتوكولس_موديل_ينتروسبيكتور_جلب_ريلاتيونشيبس` | `fastcrud.core.protocols.ModelIntrospector.get_relationships` | دالة |
| `فاستكرود_كور_بروتوكولس_موديل_ينتروسبيكتور_جلب_كولومن_أنواع` | `fastcrud.core.protocols.ModelIntrospector.get_column_types` | دالة |
| `فاستكرود_كور_بروتوكولس_موديل_ينتروسبيكتور_جلب_كولومن_ناميس` | `fastcrud.core.protocols.ModelIntrospector.get_column_names` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_إنشاء_باجيناتيد_ريسبونس_بيانات` | `fastcrud.core.data.transforms.create_paginated_response_data` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_بويلد_كولومن_لابيل` | `fastcrud.core.data.transforms.build_column_label` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_رتّب_نيستيد_قائمة` | `fastcrud.core.data.transforms.sort_nested_list` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_فورمات_سينجل_ريسبونس` | `fastcrud.core.data.transforms.format_single_response` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_فورمات_مولتي_ريسبونس` | `fastcrud.core.data.transforms.format_multi_response` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_كونفيرت_إلى_بيدانتيك_موديلس` | `fastcrud.core.data.transforms.convert_to_pydantic_models` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_هاندل_واحد_إلى_كثير` | `fastcrud.core.data.transforms.handle_one_to_many` | دالة |
| `فاستكرود_كور_بيانات_ترانسفورمس_هاندل_واحد_إلى_واحد` | `fastcrud.core.data.transforms.handle_one_to_one` | دالة |
| `فاستكرود_كور_بيانات_فورماتينج_بروسيس_جوينيد_بيانات` | `fastcrud.core.data.formatting.process_joined_data` | دالة |
| `فاستكرود_كور_بيانات_فورماتينج_فورمات_جوينيد_ريسبونس` | `fastcrud.core.data.formatting.format_joined_response` | دالة |
| `فاستكرود_كور_بيانات_نيستينج_بروسيس_بيانات_فيلدس` | `fastcrud.core.data.nesting.process_data_fields` | دالة |
| `فاستكرود_كور_بيانات_نيستينج_بروسيس_جوينيد_فيلد` | `fastcrud.core.data.nesting.process_joined_field` | دالة |
| `فاستكرود_كور_بيانات_نيستينج_جلب_نيستيد_مفتاح_فور_اربط` | `fastcrud.core.data.nesting.get_nested_key_for_join` | دالة |
| `فاستكرود_كور_بيانات_نيستينج_كلينوب_نول_جوينس` | `fastcrud.core.data.nesting.cleanup_null_joins` | دالة |
| `فاستكرود_كور_بيانات_نيستينج_نيست_اربط_بيانات` | `fastcrud.core.data.nesting.nest_join_data` | دالة |
| `فاستكرود_كور_فيلتيرينج_بروسيسور_صفّي_بروسيسور` | `fastcrud.core.filtering.processor.FilterProcessor` | دالة |
| `فاستكرود_كور_فيلتيرينج_بروسيسور_صفّي_بروسيسور_بارس_فيلتيرس` | `fastcrud.core.filtering.processor.FilterProcessor.parse_filters` | دالة |
| `فاستكرود_كور_فيلتيرينج_بروسيسور_صفّي_بروسيسور_سيبارات_جوينيد_فيلتيرس` | `fastcrud.core.filtering.processor.FilterProcessor.separate_joined_filters` | دالة |
| `فاستكرود_كور_فيلتيرينج_بروسيسور_صفّي_بروسيسور_ينتيربريت_فيلتيرس` | `fastcrud.core.filtering.processor.FilterProcessor.interpret_filters` | دالة |
| `فاستكرود_كور_فيلتيرينج_بروسيسور_وهير_كونديتيونس` | `fastcrud.core.filtering.processor.where_conditions` | دالة |
| `فاستكرود_كور_فيلتيرينج_صفّي_موديل_صفّي` | `fastcrud.core.filtering.filter_model.Filter` | دالة |
| `فاستكرود_كور_فيلتيرينج_فاليداتورس_فاليدات_جوينيد_صفّي_فورمات` | `fastcrud.core.filtering.validators.validate_joined_filter_format` | دالة |
| `فاستكرود_كور_فيلتيرينج_فاليداتورس_فاليدات_صفّي_وبيراتور` | `fastcrud.core.filtering.validators.validate_filter_operator` | دالة |
| `فاستكرود_كور_فيلتيرينج_وبيراتورس_جلب_سقلالتشيمي_صفّي` | `fastcrud.core.filtering.operators.get_sqlalchemy_filter` | دالة |
| `فاستكرود_كور_فيلتيرينج_وبيراتورس_جلب_وبيراتور_وراب_نوع` | `fastcrud.core.filtering.operators.get_operator_wrap_type` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_اوتو_ديتيكت_اربط_شرط` | `fastcrud.core.field_management.auto_detect_join_condition` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_بويلد_ريلاتيونشيب_جوينس_إعداد` | `fastcrud.core.field_management.build_relationship_joins_config` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_ديسكوفير_موديل_ريلاتيونشيبس` | `fastcrud.core.field_management.discover_model_relationships` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_ريسولف_ريلاتيونشيب_إعداد` | `fastcrud.core.field_management.resolve_relationship_config` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_يكستراكت_ستشيما_كولومنس` | `fastcrud.core.field_management.extract_schema_columns` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_يكستراكت_كل_كولومنس` | `fastcrud.core.field_management.extract_all_columns` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_يكستراكت_ماتشينج_كولومنس_فروم_ستشيما` | `fastcrud.core.field_management.extract_matching_columns_from_schema` | دالة |
| `فاستكرود_كور_فيلد_ماناجيمينت_يملك_تابل_وفيرلاب` | `fastcrud.core.field_management.has_table_overlap` | دالة |
| `فاستكرود_كور_كويري_بويلدير_SQL_كويري_بويلدير` | `fastcrud.core.query.builder.SQLQueryBuilder` | دالة |
| `فاستكرود_كور_كويري_بويلدير_SQL_كويري_بويلدير_ابلي_باجيناتيون` | `fastcrud.core.query.builder.SQLQueryBuilder.apply_pagination` | دالة |
| `فاستكرود_كور_كويري_بويلدير_SQL_كويري_بويلدير_ابلي_سورتينج` | `fastcrud.core.query.builder.SQLQueryBuilder.apply_sorting` | دالة |
| `فاستكرود_كور_كويري_بويلدير_SQL_كويري_بويلدير_ابلي_فيلتيرس` | `fastcrud.core.query.builder.SQLQueryBuilder.apply_filters` | دالة |
| `فاستكرود_كور_كويري_بويلدير_SQL_كويري_بويلدير_بريبار_جوينس` | `fastcrud.core.query.builder.SQLQueryBuilder.prepare_joins` | دالة |
| `فاستكرود_كور_كويري_بويلدير_SQL_كويري_بويلدير_بويلد_أساس_سيليكت` | `fastcrud.core.query.builder.SQLQueryBuilder.build_base_select` | دالة |
| `فاستكرود_كور_كويري_بويلدير_بويلد_جوينيد_كويري` | `fastcrud.core.query.builder.build_joined_query` | دالة |
| `فاستكرود_كور_كويري_بويلدير_يكسيكوت_جوينيد_كويري` | `fastcrud.core.query.builder.execute_joined_query` | دالة |
| `فاستكرود_كور_كويري_جوينس_اربط_بويلدير` | `fastcrud.core.query.joins.JoinBuilder` | دالة |
| `فاستكرود_كور_كويري_جوينس_اربط_بويلدير_بريبار_جوينس` | `fastcrud.core.query.joins.JoinBuilder.prepare_joins` | دالة |
| `فاستكرود_كور_كويري_سورتينج_رتّب_بروسيسور` | `fastcrud.core.query.sorting.SortProcessor` | دالة |
| `فاستكرود_كور_كويري_سورتينج_رتّب_بروسيسور_ابلي_سورتينج_إلى_ستاتيمينت` | `fastcrud.core.query.sorting.SortProcessor.apply_sorting_to_statement` | دالة |
| `فاستكرود_كور_كويري_كارتيسيان_ديسكريب_فروم_كلاوس` | `fastcrud.core.query.cartesian.describe_from_clause` | دالة |
| `فاستكرود_كور_كويري_كارتيسيان_ريفوس_ا_كارتيسيان_ضرب` | `fastcrud.core.query.cartesian.refuse_a_cartesian_product` | دالة |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_اربط_لينك` | `fastcrud.core.query.one_to_many.JoinLink` | دالة |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_بارينت_لينك_اتريبوتيس` | `fastcrud.core.query.one_to_many.parent_link_attributes` | دالة |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_ريفوس_كونديتيونس_اوتسيد_ث_ريلاتيد_موديل` | `fastcrud.core.query.one_to_many.refuse_conditions_outside_the_related_model` | دالة |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_فيتش_اند_ميرج_واحد_إلى_كثير` | `fastcrud.core.query.one_to_many.fetch_and_merge_one_to_many` | دالة |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_فيتش_واحد_إلى_كثير_ويث_حد` | `fastcrud.core.query.one_to_many.fetch_one_to_many_with_limit` | دالة |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_قسّم_اربط_شرط` | `fastcrud.core.query.one_to_many.split_join_condition` | دالة |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_قسّم_اربط_كونفيجس` | `fastcrud.core.query.one_to_many.split_join_configs` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_إنشاء_كومبوسيت_مفتاح` | `fastcrud.core.introspection.create_composite_key` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_أول_بريماري_مفتاح` | `fastcrud.core.introspection.get_first_primary_key` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_بريماري_مفتاح_كولومنس` | `fastcrud.core.introspection.get_primary_key_columns` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_بريماري_مفتاح_ناميس` | `fastcrud.core.introspection.get_primary_key_names` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_بيثون_نوع` | `fastcrud.core.introspection.get_python_type` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_سقلالتشيمي_كولومن_أنواع` | `fastcrud.core.introspection.get_sqlalchemy_column_types` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_فريد_كولومنس` | `fastcrud.core.introspection.get_unique_columns` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_كولومن_أنواع` | `fastcrud.core.introspection.get_column_types` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_موديل_كولومن` | `fastcrud.core.introspection.get_model_column` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_جلب_موديل_ينسبيكتور` | `fastcrud.core.introspection.get_model_inspector` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_فاليدات_موديل_يملك_تابل` | `fastcrud.core.introspection.validate_model_has_table` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_موديل_ينسبيكتور` | `fastcrud.core.introspection.ModelInspector` | دالة |
| `فاستكرود_كور_ينتروسبيكتيون_هل_ويد_نوع` | `fastcrud.core.introspection.is_uuid_type` | دالة |
| `فاستكرود_يكسيبتيونس_اكسيس_اكسيس_دينيد` | `fastcrud.exceptions.access.AccessDenied` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_باد_ريكويست_استثناء` | `fastcrud.exceptions.http_exceptions.BadRequestException` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_دوبليكات_قيمة_استثناء` | `fastcrud.exceptions.http_exceptions.DuplicateValueException` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_فوربيدين_استثناء` | `fastcrud.exceptions.http_exceptions.ForbiddenException` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_كوستوم_استثناء` | `fastcrud.exceptions.http_exceptions.CustomException` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_معدل_حد_استثناء` | `fastcrud.exceptions.http_exceptions.RateLimitException` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_نوت_فاوند_استثناء` | `fastcrud.exceptions.http_exceptions.NotFoundException` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_وناوثوريزيد_استثناء` | `fastcrud.exceptions.http_exceptions.UnauthorizedException` | دالة |
| `فاستكرود_يكسيبتيونس_هتب_يكسيبتيونس_ونبروسيسابل_ينتيتي_استثناء` | `fastcrud.exceptions.http_exceptions.UnprocessableEntityException` | دالة |
| `فاستكرود_يندبوينت_كرود_راوتير_كرود_راوتير` | `fastcrud.endpoint.crud_router.crud_router` | دالة |
| `فاستكرود_يندبوينت_يندبوينت_كريتور_يندبوينت_كريتور` | `fastcrud.endpoint.endpoint_creator.EndpointCreator` | دالة |
| `فاستكرود_يندبوينت_يندبوينت_كريتور_يندبوينت_كريتور_أضف_راوتيس_إلى_راوتير` | `fastcrud.endpoint.endpoint_creator.EndpointCreator.add_routes_to_router` | دالة |
| `فاستكرود_يندبوينت_يندبوينت_كريتور_يندبوينت_كريتور_أضف_كوستوم_راوت` | `fastcrud.endpoint.endpoint_creator.EndpointCreator.add_custom_route` | دالة |
| `فاستكرود_فاستابي_ديبيندينسيس_TYPE_تشيكينج` | `fastcrud.fastapi_dependencies.TYPE_CHECKING` | ثابت |
| `فاستكرود_كرود_داتاباس_سبيسيفيك_TYPE_تشيكينج` | `fastcrud.crud.database_specific.TYPE_CHECKING` | ثابت |
| `فاستكرود_كرود_فاليداتيون_TYPE_تشيكينج` | `fastcrud.crud.validation.TYPE_CHECKING` | ثابت |
| `فاستكرود_كرود_يكسيكوتيون_TYPE_تشيكينج` | `fastcrud.crud.execution.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_اربط_بروسيسينج_TYPE_تشيكينج` | `fastcrud.core.join_processing.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_بروتوكولس_TYPE_تشيكينج` | `fastcrud.core.protocols.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_بيانات_فورماتينج_TYPE_تشيكينج` | `fastcrud.core.data.formatting.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_بيانات_نيستينج_TYPE_تشيكينج` | `fastcrud.core.data.nesting.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_فيلتيرينج_بروسيسور_TYPE_تشيكينج` | `fastcrud.core.filtering.processor.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_فيلد_ماناجيمينت_TYPE_تشيكينج` | `fastcrud.core.field_management.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_كويري_بويلدير_TYPE_تشيكينج` | `fastcrud.core.query.builder.TYPE_CHECKING` | ثابت |
| `فاستكرود_كور_كويري_واحد_إلى_كثير_TYPE_تشيكينج` | `fastcrud.core.query.one_to_many.TYPE_CHECKING` | ثابت |
