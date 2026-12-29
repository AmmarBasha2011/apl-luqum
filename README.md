Last updated: 2026-12-04

# مكتبة luqum للغة APL

مكتبة luqum للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `luqum`.

## التثبيت

```
عمار مكتبة تحميل luqum
```

أو من داخل مشروعك:

```apl
استورد luqum
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `luqum`، فلازم تكون متسطبة:

```
pip install luqum
```

## الكلمات اللي بتضيفها

**239 عنصراً عربياً** (الدوال: 225، الثوابت: 14).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل` | `luqum.auto_head_tail.AutoHeadTail` | دالة |
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل_أضف_ذيل` | `luqum.auto_head_tail.AutoHeadTail.add_tail` | دالة |
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل_أضف_رأس` | `luqum.auto_head_tail.AutoHeadTail.add_head` | دالة |
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل_فيسيت_أساس_وبيراتيون` | `luqum.auto_head_tail.AutoHeadTail.visit_base_operation` | دالة |
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل_فيسيت_مدى` | `luqum.auto_head_tail.AutoHeadTail.visit_range` | دالة |
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل_فيسيت_نوت` | `luqum.auto_head_tail.AutoHeadTail.visit_not` | دالة |
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل_فيسيت_ونكنون_وبيراتيون` | `luqum.auto_head_tail.AutoHeadTail.visit_unknown_operation` | دالة |
| `لوكوم_بارسير_ب_إلى_اس_تيرم` | `luqum.parser.p_to_as_term` | دالة |
| `لوكوم_بارسير_ب_بروكسيميتي` | `luqum.parser.p_proximity` | دالة |
| `لوكوم_بارسير_ب_بوستينج` | `luqum.parser.p_boosting` | دالة |
| `لوكوم_بارسير_ب_بوسيبلي_نيجاتيف_تيرم` | `luqum.parser.p_possibly_negative_term` | دالة |
| `لوكوم_بارسير_ب_تيرمس` | `luqum.parser.p_terms` | دالة |
| `لوكوم_بارسير_ب_جراوبينج` | `luqum.parser.p_grouping` | دالة |
| `لوكوم_بارسير_ب_جريتيرثان` | `luqum.parser.p_greaterthan` | دالة |
| `لوكوم_بارسير_ب_خطأ` | `luqum.parser.p_error` | دالة |
| `لوكوم_بارسير_ب_ريجيكس` | `luqum.parser.p_regex` | دالة |
| `لوكوم_بارسير_ب_فراس_ور_بوسيبلي_نيجاتيف_تيرم` | `luqum.parser.p_phrase_or_possibly_negative_term` | دالة |
| `لوكوم_بارسير_ب_فراس_ور_تيرم` | `luqum.parser.p_phrase_or_term` | دالة |
| `لوكوم_بارسير_ب_فوزي` | `luqum.parser.p_fuzzy` | دالة |
| `لوكوم_بارسير_ب_فيلد_سيرتش` | `luqum.parser.p_field_search` | دالة |
| `لوكوم_بارسير_ب_كوتينج` | `luqum.parser.p_quoting` | دالة |
| `لوكوم_بارسير_ب_ليسثان` | `luqum.parser.p_lessthan` | دالة |
| `لوكوم_بارسير_ب_مدى` | `luqum.parser.p_range` | دالة |
| `لوكوم_بارسير_ب_يكسبريسيون_اند` | `luqum.parser.p_expression_and` | دالة |
| `لوكوم_بارسير_ب_يكسبريسيون_زائد` | `luqum.parser.p_expression_plus` | دالة |
| `لوكوم_بارسير_ب_يكسبريسيون_ناقص` | `luqum.parser.p_expression_minus` | دالة |
| `لوكوم_بارسير_ب_يكسبريسيون_نوت` | `luqum.parser.p_expression_not` | دالة |
| `لوكوم_بارسير_ب_يكسبريسيون_ور` | `luqum.parser.p_expression_or` | دالة |
| `لوكوم_بارسير_ب_يكسبريسيون_وناري` | `luqum.parser.p_expression_unary` | دالة |
| `لوكوم_بارسير_ب_يكسبريسيون_يمبليسيت` | `luqum.parser.p_expression_implicit` | دالة |
| `لوكوم_بارسير_بارس` | `luqum.parser.parse` | دالة |
| `لوكوم_بارسير_ت_BOOST` | `luqum.parser.t_BOOST` | دالة |
| `لوكوم_بارسير_ت_MINUS` | `luqum.parser.t_MINUS` | دالة |
| `لوكوم_بارسير_ت_PLUS` | `luqum.parser.t_PLUS` | دالة |
| `لوكوم_بارسير_ت_REGEX` | `luqum.parser.t_REGEX` | دالة |
| `لوكوم_بارسير_ت_TERM` | `luqum.parser.t_TERM` | دالة |
| `لوكوم_بارسير_ت_ابروكس` | `luqum.parser.t_APPROX` | دالة |
| `لوكوم_بارسير_ت_جريتيرثان` | `luqum.parser.t_GREATERTHAN` | دالة |
| `لوكوم_بارسير_ت_خطأ` | `luqum.parser.t_error` | دالة |
| `لوكوم_بارسير_ت_ربارين` | `luqum.parser.t_RPAREN` | دالة |
| `لوكوم_بارسير_ت_ربراكيت` | `luqum.parser.t_RBRACKET` | دالة |
| `لوكوم_بارسير_ت_سيباراتور` | `luqum.parser.t_SEPARATOR` | دالة |
| `لوكوم_بارسير_ت_فراس` | `luqum.parser.t_PHRASE` | دالة |
| `لوكوم_بارسير_ت_كولومن` | `luqum.parser.t_COLUMN` | دالة |
| `لوكوم_بارسير_ت_لبارين` | `luqum.parser.t_LPAREN` | دالة |
| `لوكوم_بارسير_ت_لبراكيت` | `luqum.parser.t_LBRACKET` | دالة |
| `لوكوم_بارسير_ت_ليسثان` | `luqum.parser.t_LESSTHAN` | دالة |
| `لوكوم_بارسير_سيمبل_توكين` | `luqum.parser.simple_token` | دالة |
| `لوكوم_بريتي_بريتيفير` | `luqum.pretty.Prettifier` | دالة |
| `لوكوم_تري_أساس_ابروكس` | `luqum.tree.BaseApprox` | دالة |
| `لوكوم_تري_أساس_جمّع` | `luqum.tree.BaseGroup` | دالة |
| `لوكوم_تري_أساس_وبيراتيون` | `luqum.tree.BaseOperation` | دالة |
| `لوكوم_تري_إلى` | `luqum.tree.To` | دالة |
| `لوكوم_تري_إنشاء_وبيراتيون` | `luqum.tree.create_operation` | دالة |
| `لوكوم_تري_افتح_مدى` | `luqum.tree.OpenRange` | دالة |
| `لوكوم_تري_اند_وبيراتيون` | `luqum.tree.AndOperation` | دالة |
| `لوكوم_تري_بروكسيميتي` | `luqum.tree.Proximity` | دالة |
| `لوكوم_تري_بروهيبيت` | `luqum.tree.Prohibit` | دالة |
| `لوكوم_تري_بوست` | `luqum.tree.Boost` | دالة |
| `لوكوم_تري_تيرم` | `luqum.tree.Term` | دالة |
| `لوكوم_تري_تيرم_تكرار_ويلدكاردس` | `luqum.tree.Term.iter_wildcards` | دالة |
| `لوكوم_تري_تيرم_قسّم_ويلدكاردس` | `luqum.tree.Term.split_wildcards` | دالة |
| `لوكوم_تري_تيرم_هل_ويلدكارد` | `luqum.tree.Term.is_wildcard` | دالة |
| `لوكوم_تري_تيرم_يملك_ويلدكارد` | `luqum.tree.Term.has_wildcard` | دالة |
| `لوكوم_تري_جمّع` | `luqum.tree.Group` | دالة |
| `لوكوم_تري_جمّع_إلى_فيلدجراوب` | `luqum.tree.group_to_fieldgroup` | دالة |
| `لوكوم_تري_ريجيكس` | `luqum.tree.Regex` | دالة |
| `لوكوم_تري_زائد` | `luqum.tree.Plus` | دالة |
| `لوكوم_تري_سيرتش_فيلد` | `luqum.tree.SearchField` | دالة |
| `لوكوم_تري_عنصر` | `luqum.tree.Item` | دالة |
| `لوكوم_تري_عنصر_سبان` | `luqum.tree.Item.span` | دالة |
| `لوكوم_تري_عنصر_كلون_عنصر` | `luqum.tree.Item.clone_item` | دالة |
| `لوكوم_تري_فراس` | `luqum.tree.Phrase` | دالة |
| `لوكوم_تري_فروم` | `luqum.tree.From` | دالة |
| `لوكوم_تري_فوزي` | `luqum.tree.Fuzzy` | دالة |
| `لوكوم_تري_فيلد_جمّع` | `luqum.tree.FieldGroup` | دالة |
| `لوكوم_تري_كلمة` | `luqum.tree.Word` | دالة |
| `لوكوم_تري_لاشيء_عنصر` | `luqum.tree.NoneItem` | دالة |
| `لوكوم_تري_مدى` | `luqum.tree.Range` | دالة |
| `لوكوم_تري_منطقي_وبيراتيون` | `luqum.tree.BoolOperation` | دالة |
| `لوكوم_تري_نوت` | `luqum.tree.Not` | دالة |
| `لوكوم_تري_ور_وبيراتيون` | `luqum.tree.OrOperation` | دالة |
| `لوكوم_تري_وناري` | `luqum.tree.Unary` | دالة |
| `لوكوم_تري_وناري_وبيراتور` | `luqum.tree.UnaryOperator` | دالة |
| `لوكوم_تري_ونكنون_وبيراتيون` | `luqum.tree.UnknownOperation` | دالة |
| `لوكوم_تشيك_تشيك_نيستيد_فيلدس` | `luqum.check.CheckNestedFields` | دالة |
| `لوكوم_تشيك_تشيك_نيستيد_فيلدس_فيسيت_تيرم` | `luqum.check.CheckNestedFields.visit_term` | دالة |
| `لوكوم_تشيك_تشيك_نيستيد_فيلدس_فيسيت_سيرتش_فيلد` | `luqum.check.CheckNestedFields.visit_search_field` | دالة |
| `لوكوم_تشيك_تشيك_نيستيد_فيلدس_فيسيت_فراس` | `luqum.check.CheckNestedFields.visit_phrase` | دالة |
| `لوكوم_تشيك_كاميل_إلى_لوير` | `luqum.check.camel_to_lower` | دالة |
| `لوكوم_تشيك_لوسين_تشيك` | `luqum.check.LuceneCheck` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك` | `luqum.check.LuceneCheck.check` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_أساس_وبيراتيون` | `luqum.check.LuceneCheck.check_base_operation` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_بروكسيميتي` | `luqum.check.LuceneCheck.check_proximity` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_بروهيبيت` | `luqum.check.LuceneCheck.check_prohibit` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_بوست` | `luqum.check.LuceneCheck.check_boost` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_جمّع` | `luqum.check.LuceneCheck.check_group` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_زائد` | `luqum.check.LuceneCheck.check_plus` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_سيرتش_فيلد` | `luqum.check.LuceneCheck.check_search_field` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_فوزي` | `luqum.check.LuceneCheck.check_fuzzy` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_فيلد_جمّع` | `luqum.check.LuceneCheck.check_field_group` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_كلمة` | `luqum.check.LuceneCheck.check_word` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_مدى` | `luqum.check.LuceneCheck.check_range` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_تشيك_نوت` | `luqum.check.LuceneCheck.check_not` | دالة |
| `لوكوم_تشيك_لوسين_تشيك_يرورس` | `luqum.check.LuceneCheck.errors` | دالة |
| `لوكوم_ثريد_بارس` | `luqum.thread.parse` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_ترانسفورمير` | `luqum.deprecated_utils.LuceneTreeTransformer` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_ترانسفورمير_جينيريك_فيسيت` | `luqum.deprecated_utils.LuceneTreeTransformer.generic_visit` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_ترانسفورمير_ريبلاك_نود` | `luqum.deprecated_utils.LuceneTreeTransformer.replace_node` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_ترانسفورمير_فيسيت` | `luqum.deprecated_utils.LuceneTreeTransformer.visit` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_فيسيتور` | `luqum.deprecated_utils.LuceneTreeVisitor` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_فيسيتور_V_2` | `luqum.deprecated_utils.LuceneTreeVisitorV2` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_فيسيتور_V_2_جينيريك_فيسيت` | `luqum.deprecated_utils.LuceneTreeVisitorV2.generic_visit` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_فيسيتور_V_2_فيسيت` | `luqum.deprecated_utils.LuceneTreeVisitorV2.visit` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_فيسيتور_جينيريك_فيسيت` | `luqum.deprecated_utils.LuceneTreeVisitor.generic_visit` | دالة |
| `لوكوم_ديبريكاتيد_وتيلس_لوسين_تري_فيسيتور_فيسيت` | `luqum.deprecated_utils.LuceneTreeVisitor.visit` | دالة |
| `لوكوم_رأس_ذيل_توكين_قيمة` | `luqum.head_tail.TokenValue` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ليكسير` | `luqum.head_tail.HeadTailLexer` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ليكسير_هاندل` | `luqum.head_tail.HeadTailLexer.handle` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ليكسير_هاندل_توكين` | `luqum.head_tail.HeadTailLexer.handle_token` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير` | `luqum.head_tail.HeadTailManager` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_بارين` | `luqum.head_tail.HeadTailManager.paren` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_بوس` | `luqum.head_tail.HeadTailManager.pos` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_بوست_وناري` | `luqum.head_tail.HeadTailManager.post_unary` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_بيناري_وبيراتيون` | `luqum.head_tail.HeadTailManager.binary_operation` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_سيرتش_فيلد` | `luqum.head_tail.HeadTailManager.search_field` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_سيمبل_تيرم` | `luqum.head_tail.HeadTailManager.simple_term` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_مدى` | `luqum.head_tail.HeadTailManager.range` | دالة |
| `لوكوم_رأس_ذيل_رأس_ذيل_ماناجير_وناري` | `luqum.head_tail.HeadTailManager.unary` | دالة |
| `لوكوم_فيسيتور_تري_ترانسفورمير` | `luqum.visitor.TreeTransformer` | دالة |
| `لوكوم_فيسيتور_تري_ترانسفورمير_تشيلد_كونتيكست` | `luqum.visitor.TreeTransformer.child_context` | دالة |
| `لوكوم_فيسيتور_تري_ترانسفورمير_جينيريك_فيسيت` | `luqum.visitor.TreeTransformer.generic_visit` | دالة |
| `لوكوم_فيسيتور_تري_ترانسفورمير_فيسيت` | `luqum.visitor.TreeTransformer.visit` | دالة |
| `لوكوم_فيسيتور_تري_ترانسفورمير_كلون_تشيلدرين` | `luqum.visitor.TreeTransformer.clone_children` | دالة |
| `لوكوم_فيسيتور_تري_فيسيتور` | `luqum.visitor.TreeVisitor` | دالة |
| `لوكوم_فيسيتور_تري_فيسيتور_تشيلد_كونتيكست` | `luqum.visitor.TreeVisitor.child_context` | دالة |
| `لوكوم_فيسيتور_تري_فيسيتور_جينيريك_فيسيت` | `luqum.visitor.TreeVisitor.generic_visit` | دالة |
| `لوكوم_فيسيتور_تري_فيسيتور_فيسيت` | `luqum.visitor.TreeVisitor.visit` | دالة |
| `لوكوم_فيسيتور_تري_فيسيتور_فيسيت_تكرار` | `luqum.visitor.TreeVisitor.visit_iter` | دالة |
| `لوكوم_فيسيتور_كاميل_إلى_لوير` | `luqum.visitor.camel_to_lower` | دالة |
| `لوكوم_فيسيتور_مسار_تراكينج_ترانسفورمير` | `luqum.visitor.PathTrackingTransformer` | دالة |
| `لوكوم_فيسيتور_مسار_تراكينج_ترانسفورمير_كلون_تشيلدرين` | `luqum.visitor.PathTrackingTransformer.clone_children` | دالة |
| `لوكوم_فيسيتور_مسار_تراكينج_فيسيتور` | `luqum.visitor.PathTrackingVisitor` | دالة |
| `لوكوم_فيسيتور_مسار_تراكينج_فيسيتور_جينيريك_فيسيت` | `luqum.visitor.PathTrackingVisitor.generic_visit` | دالة |
| `لوكوم_فيسيتور_مسار_تراكينج_ميكسين` | `luqum.visitor.PathTrackingMixin` | دالة |
| `لوكوم_فيسيتور_مسار_تراكينج_ميكسين_تشيلد_كونتيكست` | `luqum.visitor.PathTrackingMixin.child_context` | دالة |
| `لوكوم_فيسيتور_مسار_تراكينج_ميكسين_فيسيت` | `luqum.visitor.PathTrackingMixin.visit` | دالة |
| `لوكوم_نامينج_HTML_ماركير` | `luqum.naming.HTMLMarker` | دالة |
| `لوكوم_نامينج_HTML_ماركير_كس_كلاس` | `luqum.naming.HTMLMarker.css_class` | دالة |
| `لوكوم_نامينج_HTML_ماركير_مارك_نود` | `luqum.naming.HTMLMarker.mark_node` | دالة |
| `لوكوم_نامينج_اوتو_اسم` | `luqum.naming.auto_name` | دالة |
| `لوكوم_نامينج_تري_اوتو_نامير` | `luqum.naming.TreeAutoNamer` | دالة |
| `لوكوم_نامينج_تري_اوتو_نامير_التالي_اسم` | `luqum.naming.TreeAutoNamer.next_name` | دالة |
| `لوكوم_نامينج_تري_اوتو_نامير_فيسيت` | `luqum.naming.TreeAutoNamer.visit` | دالة |
| `لوكوم_نامينج_تري_اوتو_نامير_فيسيت_أساس_وبيراتيون` | `luqum.naming.TreeAutoNamer.visit_base_operation` | دالة |
| `لوكوم_نامينج_جلب_اسم` | `luqum.naming.get_name` | دالة |
| `لوكوم_نامينج_ضبط_اسم` | `luqum.naming.set_name` | دالة |
| `لوكوم_نامينج_ماتشينج_بروباجاتور` | `luqum.naming.MatchingPropagator` | دالة |
| `لوكوم_نامينج_ماتشينج_فروم_ناميس` | `luqum.naming.matching_from_names` | دالة |
| `لوكوم_نامينج_يكسبريسيون_ماركير` | `luqum.naming.ExpressionMarker` | دالة |
| `لوكوم_نامينج_يكسبريسيون_ماركير_جينيريك_فيسيت` | `luqum.naming.ExpressionMarker.generic_visit` | دالة |
| `لوكوم_نامينج_يكسبريسيون_ماركير_مارك_نود` | `luqum.naming.ExpressionMarker.mark_node` | دالة |
| `لوكوم_نامينج_يليمينت_فروم_اسم` | `luqum.naming.element_from_name` | دالة |
| `لوكوم_نامينج_يليمينت_فروم_مسار` | `luqum.naming.element_from_path` | دالة |
| `لوكوم_وتيلس_افتح_مدى_ترانسفورمير` | `luqum.utils.OpenRangeTransformer` | دالة |
| `لوكوم_وتيلس_افتح_مدى_ترانسفورمير_فيسيت_إلى` | `luqum.utils.OpenRangeTransformer.visit_to` | دالة |
| `لوكوم_وتيلس_افتح_مدى_ترانسفورمير_فيسيت_اند_وبيراتيون` | `luqum.utils.OpenRangeTransformer.visit_and_operation` | دالة |
| `لوكوم_وتيلس_افتح_مدى_ترانسفورمير_فيسيت_فروم` | `luqum.utils.OpenRangeTransformer.visit_from` | دالة |
| `لوكوم_وتيلس_سطّح_نيستيد_فيلدس_سبيكس` | `luqum.utils.flatten_nested_fields_specs` | دالة |
| `لوكوم_وتيلس_نورماليز_نيستيد_فيلدس_سبيكس` | `luqum.utils.normalize_nested_fields_specs` | دالة |
| `لوكوم_وتيلس_نورماليز_وبجيكت_فيلدس_سبيكس` | `luqum.utils.normalize_object_fields_specs` | دالة |
| `لوكوم_وتيلس_ونكنون_وبيراتيون_ريسولفير` | `luqum.utils.UnknownOperationResolver` | دالة |
| `لوكوم_وتيلس_ونكنون_وبيراتيون_ريسولفير_فيسيت_اند_وبيراتيون` | `luqum.utils.UnknownOperationResolver.visit_and_operation` | دالة |
| `لوكوم_وتيلس_ونكنون_وبيراتيون_ريسولفير_فيسيت_ور_وبيراتيون` | `luqum.utils.UnknownOperationResolver.visit_or_operation` | دالة |
| `لوكوم_وتيلس_ونكنون_وبيراتيون_ريسولفير_فيسيت_ونكنون_وبيراتيون` | `luqum.utils.UnknownOperationResolver.visit_unknown_operation` | دالة |
| `لوكوم_يكسيبتيونس_بارس_خطأ` | `luqum.exceptions.ParseError` | دالة |
| `لوكوم_يكسيبتيونس_بارس_سينتاكس_خطأ` | `luqum.exceptions.ParseSyntaxError` | دالة |
| `لوكوم_يكسيبتيونس_نيستيد_سيرتش_فيلد_استثناء` | `luqum.exceptions.NestedSearchFieldException` | دالة |
| `لوكوم_يكسيبتيونس_وبجيكت_سيرتش_فيلد_استثناء` | `luqum.exceptions.ObjectSearchFieldException` | دالة |
| `لوكوم_يكسيبتيونس_ور_اند_اند_عند_سام_ليفيل` | `luqum.exceptions.OrAndAndOnSameLevel` | دالة |
| `لوكوم_يكسيبتيونس_يليجال_تشاراكتير_خطأ` | `luqum.exceptions.IllegalCharacterError` | دالة |
| `لوكوم_يكسيبتيونس_ينكونسيستينت_كويري_استثناء` | `luqum.exceptions.InconsistentQueryException` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_شاولد` | `luqum.elasticsearch.tree.EShould` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_فراس` | `luqum.elasticsearch.tree.EPhrase` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_كلمة` | `luqum.elasticsearch.tree.EWord` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_مدى` | `luqum.elasticsearch.tree.ERange` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_منطقي_وبيراتيون` | `luqum.elasticsearch.tree.EBoolOperation` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_موست` | `luqum.elasticsearch.tree.EMust` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_موست_نوت` | `luqum.elasticsearch.tree.EMustNot` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_نيستيد` | `luqum.elasticsearch.tree.ENested` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_E_وبيراتيون` | `luqum.elasticsearch.tree.EOperation` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_جسون_سيرياليزابل_ميكسين` | `luqum.elasticsearch.tree.JsonSerializableMixin` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_مجرد_E_عنصر` | `luqum.elasticsearch.tree.AbstractEItem` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_مجرد_E_موست_وبيراتيون` | `luqum.elasticsearch.tree.AbstractEMustOperation` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_مجرد_E_وبيراتيون` | `luqum.elasticsearch.tree.AbstractEOperation` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_يلاستيك_سيرتش_عنصر_فاكتوري` | `luqum.elasticsearch.tree.ElasticSearchItemFactory` | دالة |
| `لوكوم_يلاستيكسيرتش_تري_يلاستيك_سيرتش_عنصر_فاكتوري_بويلد` | `luqum.elasticsearch.tree.ElasticSearchItemFactory.build` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير` | `luqum.elasticsearch.schema.SchemaAnalyzer` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير_افتراضي_فيلد` | `luqum.elasticsearch.schema.SchemaAnalyzer.default_field` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير_تكرار_فيلدس` | `luqum.elasticsearch.schema.SchemaAnalyzer.iter_fields` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير_سوب_فيلدس` | `luqum.elasticsearch.schema.SchemaAnalyzer.sub_fields` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير_كويري_بويلدير_خيارات` | `luqum.elasticsearch.schema.SchemaAnalyzer.query_builder_options` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير_نوت_اناليزيد_فيلدس` | `luqum.elasticsearch.schema.SchemaAnalyzer.not_analyzed_fields` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير_نيستيد_فيلدس` | `luqum.elasticsearch.schema.SchemaAnalyzer.nested_fields` | دالة |
| `لوكوم_يلاستيكسيرتش_ستشيما_ستشيما_اناليزير_وبجيكت_فيلدس` | `luqum.elasticsearch.schema.SchemaAnalyzer.object_fields` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_جلب_اسم` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.get_name` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_جينيريك_فيسيت` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.generic_visit` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_سيمبليفي_يف_سام` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.simplify_if_same` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_اند_وبيراتيون` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_and_operation` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_بروكسيميتي` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_proximity` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_بروهيبيت` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_prohibit` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_بوست` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_boost` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_زائد` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_plus` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_سيرتش_فيلد` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_search_field` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_فراس` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_phrase` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_فوزي` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_fuzzy` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_كلمة` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_word` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_مدى` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_range` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_منطقي_وبيراتيون` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_bool_operation` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_نوت` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_not` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_ور_وبيراتيون` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_or_operation` | دالة |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_فيسيت_ونكنون_وبيراتيون` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.visit_unknown_operation` | دالة |
| `لوكوم_يلاستيكسيرتش_نيستيد_جلب_أول_اسم` | `luqum.elasticsearch.nested.get_first_name` | دالة |
| `لوكوم_يلاستيكسيرتش_نيستيد_يكستراكت_نيستيد_كويريس` | `luqum.elasticsearch.nested.extract_nested_queries` | دالة |
| `لوكوم_اوتو_رأس_ذيل_اوتو_رأس_ذيل_سباسير` | `luqum.auto_head_tail.AutoHeadTail.SPACER` | ثابت |
| `لوكوم_بارسير_BOOST_RE` | `luqum.parser.BOOST_RE` | ثابت |
| `لوكوم_بارسير_REGEX_RE` | `luqum.parser.REGEX_RE` | ثابت |
| `لوكوم_بارسير_TERM_RE` | `luqum.parser.TERM_RE` | ثابت |
| `لوكوم_بارسير_TIME_RE` | `luqum.parser.TIME_RE` | ثابت |
| `لوكوم_بارسير_ابروكس_RE` | `luqum.parser.APPROX_RE` | ثابت |
| `لوكوم_بارسير_فراس_RE` | `luqum.parser.PHRASE_RE` | ثابت |
| `لوكوم_رأس_ذيل_رأس_ذيل_ليكسير_LEXER_ATTR` | `luqum.head_tail.HeadTailLexer.LEXER_ATTR` | ثابت |
| `لوكوم_نامينج_NAME_ATTR` | `luqum.naming.NAME_ATTR` | ثابت |
| `لوكوم_نامينج_تري_اوتو_نامير_ليتيرس` | `luqum.naming.TreeAutoNamer.LETTERS` | ثابت |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_MUST` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.MUST` | ثابت |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_شاولد` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.SHOULD` | ثابت |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_كونتيكست_FIELD_بريفيكس` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.CONTEXT_FIELD_PREFIX` | ثابت |
| `لوكوم_يلاستيكسيرتش_فيسيتور_يلاستيكسيرتش_كويري_بويلدير_كونتيكست_اناليز_ماركير` | `luqum.elasticsearch.visitor.ElasticsearchQueryBuilder.CONTEXT_ANALYZE_MARKER` | ثابت |
